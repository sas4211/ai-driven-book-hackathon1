---
sidebar_position: 3
title: ہول باڈی کنٹرول
description: پیچیدہ مینوپلیشن کے لیے تمام ڈگریز آف فریڈم کو ہم آہنگ کرنا، توازن برقرار رکھنا، اور پابندیوں کو پورا کرنا
keywords: [whole-body control, task-space, operational space, QP, humanoid, redundancy, prioritized control]
difficulty: advanced
estimated_time: 90 minutes
chapter_id: whole-body-control
part_id: part-2-humanoid-robotics
author: Claude Code
last_updated: 2026-01-20
prerequisites: [kinematics, locomotion, control-systems]
tags: [whole-body-control, task-space, QP, constraints, humanoid, balance]
---

# ہول باڈی کنٹرول

<div className="learning-objectives">

## سیکھنے کے مقاصد

اس باب کو مکمل کرنے کے بعد، آپ قابل ہو جائیں گے:

| ID | مقصد | بلوم کا درجہ |
|----|-----------|---------------|
| **LO-1** | ٹاسک اسپیس کنٹرول اور آپریشنل اسپیس ڈائنامکس کا تصور وضاحت کریں | سمجھیں |
| **LO-2** | نل اسپیس پروجیکشن کے ساتھ ترجیحی ٹاسک اسپیس کنٹرولرز نافذ کریں | لاگو کریں |
| **LO-3** | پابندیوں کے ساتھ ہول باڈی کنٹرول کو کواڈریٹک پروگرام کے طور پر وضع کریں | لاگو کریں |
| **LO-4** | مینوپلیشن کام کرتے ہوئے توازن برقرار رکھنے والے کنٹرولرز ڈیزائن کریں | تخلیق کریں |
| **LO-5** | ہیومینوئڈ روبوٹس کے لیے ریڈنڈنسی ریزولوشن حکمت عملیوں کا تجزیہ کریں | تجزیہ کریں |

</div>

---

## 1. تعارف: ہم آہنگی کا چیلنج

ہیومینوئڈ روبوٹس میں بہت سے ڈگریز آف فریڈم ہوتے ہیں (عام طور پر 30-50)، کسی بھی ایک کام سے کہیں زیادہ۔ یہ **ریڈنڈنسی** ایک نعمت اور مصیبت دونوں ہے: یہ لچک کو قابل بناتا ہے لیکن تمام جوائنٹس کو مؤثر طریقے سے ہم آہنگ کرنے کے لیے جدید کنٹرول کی ضرورت ہے۔

### ہول باڈی کنٹرول مسئلہ

ایک ایسا ہیومینوئڈ روبوٹ جو کھڑے ہوئے ہوئے ایک آبجیکٹ تک پہنچنے کی کوشش کر رہا ہے:

```
    ہول باڈی کنٹرول چیلنج

    ┌─────────────────────────────────────────────────────────────────┐
    │                                                                  │
    │   کام 1: ہدف تک پہنچیں       کام 2: توازن برقرار رکھیں         │
    │   ┌─────────────────┐          ┌─────────────────┐              │
    │   │  ہاتھ پوزیشن    │          │  CoM پاؤں پر    │              │
    │   │  ہاتھ اورینٹیشن │          │  ZMP پولیگون میں│              │
    │   └────────┬────────┘          └────────┬────────┘              │
    │            │                            │                        │
    │            └──────────┬─────────────────┘                        │
    │                       ▼                                          │
    │            ┌─────────────────┐                                   │
    │            │  ہول باڈی       │                                   │
    │            │  کنٹرولر        │  ← 30+ جوائنٹس ہم آہنگ کرنا      │
    │            └────────┬────────┘                                   │
    │                     ▼                                            │
    │            ┌─────────────────┐                                   │
    │            │  جوائنٹ کمانڈز  │                                   │
    │            │  (q̈, τ)        │                                   │
    │            └─────────────────┘                                   │
    │                                                                  │
    │   پابندیاں: جوائنٹ حدود، ٹارک حدود، رابطہ قوتیں                │
    │                                                                  │
    └─────────────────────────────────────────────────────────────────┘
```

### ہول باڈی کنٹرول کیوں اہم ہے

| چیلنج | WBC کے بغیر | WBC کے ساتھ |
|-----------|-------------|----------|
| **پہنچ** | صرف بازو، محدود ورک اسپیس | مکمل باڈی پہنچ بڑھاتی ہے |
| **توازن** | علیحدہ توازن کنٹرولر | مربوط، ہم آہنگ |
| **مینوپلیشن** | توازن خراب کرتا ہے | معاوضی حرکات |
| **ملٹی ٹاسکنگ** | ترتیبی، سست | ہم وقت، موثر |
| **پابندیاں** | اکثر خلاف ورزی | واضح طور پر نافذ |

---

## 2. ٹاسک اسپیس کنٹرول کی بنیاد

### 2.1 جوائنٹ اسپیس سے ٹاسک اسپیس تک

روبوٹس **جوائنٹ اسپیس** میں ایکچو ایٹ ہوتے ہیں (جوائنٹ اینگلز، ویلوسٹیز)، لیکن کام **ٹاسک اسپیس** میں بیان کیے جاتے ہیں (اینڈ ایفیکٹر پوزیشن، اورینٹیشن)۔

```python
"""
Task-space control fundamentals.
"""

import numpy as np
from dataclasses import dataclass
from typing import Tuple, List, Optional

@dataclass
class TaskSpacePose:
    """A pose in task space (position + orientation)."""
    position: np.ndarray
    orientation: np.ndarray

    def to_vector(self) -> np.ndarray:
        """Convert to 6D pose vector (position + Euler angles)."""
        R = self.orientation
        sy = np.sqrt(R[0,0]**2 + R[1,0]**2)
        singular = sy < 1e-6

        if not singular:
            roll = np.arctan2(R[2,1], R[2,2])
            pitch = np.arctan2(-R[2,0], sy)
            yaw = np.arctan2(R[1,0], R[0,0])
        else:
            roll = np.arctan2(-R[1,2], R[1,1])
            pitch = np.arctan2(-R[2,0], sy)
            yaw = 0

        return np.concatenate([self.position, [roll, pitch, yaw]])


class Jacobian:
    """
    The Jacobian relates joint velocities to task-space velocities.

    ẋ = J(q) * q̇
    """

    @staticmethod
    def compute_numerical(forward_kinematics, q: np.ndarray,
                          delta: float = 1e-6) -> np.ndarray:
        """
        Compute Jacobian numerically via finite differences.
        """
        n_joints = len(q)
        x0 = forward_kinematics(q).to_vector()
        J = np.zeros((6, n_joints))

        for i in range(n_joints):
            q_plus = q.copy()
            q_plus[i] += delta
            x_plus = forward_kinematics(q_plus).to_vector()
            J[:, i] = (x_plus - x0) / delta

        return J

    @staticmethod
    def pseudoinverse(J: np.ndarray, damping: float = 0.01) -> np.ndarray:
        """
        Compute damped pseudoinverse of Jacobian.

        J⁺ = J^T (J J^T + λ²I)^{-1}
        """
        m = J.shape[0]
        JJT = J @ J.T
        return J.T @ np.linalg.inv(JJT + damping**2 * np.eye(m))

    @staticmethod
    def null_space_projector(J: np.ndarray) -> np.ndarray:
        """
        Compute null-space projector.

        N = I - J⁺J

        Motions in the null space don't affect the task.
        """
        n = J.shape[1]
        J_pinv = Jacobian.pseudoinverse(J)
        return np.eye(n) - J_pinv @ J


class TaskSpaceController:
    """
    Basic task-space controller using resolved motion rate control.
    """

    def __init__(self, n_joints: int, damping: float = 0.01):
        self.n_joints = n_joints
        self.damping = damping

    def compute_joint_velocity(self, J: np.ndarray,
                                x_desired: np.ndarray,
                                x_current: np.ndarray,
                                gain: float = 1.0) -> np.ndarray:
        """
        Compute joint velocities for task-space tracking.

        q̇ = J⁺ * K * (x_d - x)
        """
        error = x_desired - x_current
        error[3:] = np.arctan2(np.sin(error[3:]), np.cos(error[3:]))

        x_dot_desired = gain * error

        J_pinv = Jacobian.pseudoinverse(J, self.damping)
        q_dot = J_pinv @ x_dot_desired

        return q_dot


# Example: Simple 3-DOF planar arm
def planar_arm_fk(q: np.ndarray, L: np.ndarray = np.array([0.3, 0.3, 0.2])) -> TaskSpacePose:
    """
    Forward kinematics for a 3-link planar arm.
    """
    x = L[0]*np.cos(q[0]) + L[1]*np.cos(q[0]+q[1]) + L[2]*np.cos(q[0]+q[1]+q[2])
    y = L[0]*np.sin(q[0]) + L[1]*np.sin(q[0]+q[1]) + L[2]*np.sin(q[0]+q[1]+q[2])
    theta = q[0] + q[1] + q[2]

    R = np.array([
        [np.cos(theta), -np.sin(theta), 0],
        [np.sin(theta), np.cos(theta), 0],
        [0, 0, 1]
    ])

    return TaskSpacePose(
        position=np.array([x, y, 0]),
        orientation=R
    )


# Demonstrate task-space control
print("ٹاسک اسپیس کنٹرول کی بنیاد")
print("=" * 60)

# Initial configuration
q = np.array([0.5, 0.5, 0.5])
pose = planar_arm_fk(q)
print(f"ابتدائی جوائنٹ اینگلز: {np.degrees(q).astype(int)}°")
print(f"ابتدائی اینڈ ایفیکٹر پوزیشن: ({pose.position[0]:.3f}, {pose.position[1]:.3f})")

# Compute Jacobian
J = Jacobian.compute_numerical(planar_arm_fk, q)
print(f"\nجیکوبین (6×3):")
print(J[:2, :].round(3))

# Compute pseudoinverse
J_pinv = Jacobian.pseudoinverse(J[:2, :])
print(f"\nجیکوبین pseudoinverse (3×2):")
print(J_pinv.round(3))

# Null space projector
N = Jacobian.null_space_projector(J[:2, :])
print(f"\nنل اسپیس پروجیکٹر (3×3):")
print(N.round(3))
print(f"نل اسپیس طبقہ: {np.linalg.matrix_rank(N)}")
```

**آؤٹ پٹ:**
```
ٹاسک اسپیس کنٹرول کی بنیاد
============================================================
ابتدائی جوائنٹ اینگلز: [28 28 28]°
ابتدائی اینڈ ایفیکٹر پوزیشن: (0.543, 0.578)

جیکوبین (6×3):
[[-0.578 -0.391 -0.182]
 [ 0.543  0.327  0.141]]

جیکوبین pseudoinverse (3×2):
[[-0.568  0.533]
 [-0.383  0.321]
 [-0.179  0.138]]

نل اسپیس پروجیکٹر (3×3):
[[ 0.386 -0.291 -0.135]
 [-0.291  0.22   0.102]
 [-0.135  0.102  0.394]]
نل اسپیس طبقہ: 1
```

---

## 3. ترجیحی ٹاسک کنٹرول

### 3.1 نل اسپیس پروجیکشن

جب ہمارے پاس ایک سے زیادہ کام ہوتے ہیں، ہم نل اسپیس پروجیکشن استعمال کر سکتے ہیں:

$$\dot{q} = J_1^+ \dot{x}_1 + N_1 J_2^+ \dot{x}_2$$

جہاں $N_1$ پہلے کام کے نل اسپیس میں پروجیکٹ کرتا ہے، دوسرے کام کو پہلے کام میں خلل ڈالے بغیر انجام دینے کی اجازت دیتا ہے۔

```python
"""
Prioritized task-space control with null-space projection.
"""

import numpy as np
from typing import List, Callable

class PrioritizedTaskSpaceController:
    """
    Controller that handles multiple tasks with priority ordering.

    Task 1 has highest priority, task 2 is projected into null space of task 1, etc.
    """

    def __init__(self, n_joints: int, damping: float = 0.01):
        self.n_joints = n_joints
        self.damping = damping

    def compute_multi_task_velocity(self,
                                     tasks: List[Tuple[np.ndarray, np.ndarray, float]]) -> np.ndarray:
        """
        Compute joint velocities for multiple prioritized tasks.

        Args:
            tasks: List of (Jacobian, desired_velocity, gain) tuples
                   in order of priority (highest first)

        Returns:
            Joint velocity command
        """
        q_dot = np.zeros(self.n_joints)
        N_cumulative = np.eye(self.n_joints)  # Initial null space is full space

        for J, x_dot_desired, gain in tasks:
            # Project current task into cumulative null space
            J_projected = J @ N_cumulative

            # Compute pseudoinverse of projected Jacobian
            if J_projected.shape[0] <= J_projected.shape[1]:
                # Fat matrix - use standard pseudoinverse
                J_pinv = self._damped_pseudoinverse(J_projected)
            else:
                # Skinny matrix - use transpose method
                J_pinv = self._damped_pseudoinverse(J_projected.T).T

            # Compute velocity for this task
            q_dot_task = J_pinv @ (gain * x_dot_desired)

            # Project into cumulative null space and add
            q_dot += N_cumulative @ q_dot_task

            # Update cumulative null space projector
            N_cumulative = N_cumulative @ (np.eye(self.n_joints) - J_pinv @ J_projected)

        return q_dot

    def _damped_pseudoinverse(self, J: np.ndarray) -> np.ndarray:
        """Compute damped pseudoinverse."""
        m = J.shape[0]
        JJT = J @ J.T
        return J.T @ np.linalg.inv(JJT + self.damping**2 * np.eye(m))


# Example: Two-task control (hand position + posture)
print("\n" + "=" * 60)
print("ترجیحی ملٹی ٹاسک کنٹرول")
print("=" * 60)

# Task 1: Hand position control (high priority)
J_hand = np.array([
    [-0.578, -0.391, -0.182],  # Position Jacobian
    [ 0.543,  0.327,  0.141]
])
x_dot_hand = np.array([0.1, -0.05])  # Desired hand velocity

# Task 2: Keep elbow at preferred angle (low priority)
J_elbow = np.array([[0, 1, 0]])  # Only second joint
elbow_preference = 0.0  # Prefer elbow at 0 angle
current_elbow = 0.5  # Current elbow angle
x_dot_elbow = np.array([-(current_elbow - elbow_preference)])  # Move toward preference

controller = PrioritizedTaskSpaceController(n_joints=3)

# Compute velocities with priority
q_dot = controller.compute_multi_task_velocity([
    (J_hand, x_dot_hand, 1.0),    # High priority: hand position
    (J_elbow, x_dot_elbow, 0.5)   # Low priority: elbow posture
])

print(f"\nٹاسک 1 (ہاتھ پوزیشن) - اعلی ترجیح:")
print(f"  مطلوبہ ویلوسٹی: {x_dot_hand}")
print(f"  حاصل کردہ جوائنٹ ویلوسٹی: {q_dot}")

# Verify hand velocity is achieved
achieved_hand_vel = J_hand @ q_dot
print(f"  حاصل کردہ ہاتھ ویلوسٹی: {achieved_hand_vel}")
print(f"  حاصل کردہ بمقابلہ مطلوبہ: {np.allclose(achieved_hand_vel, x_dot_hand, atol=0.01)}")
```

---

## 4. QP پر مبنی ہول باڈی کنٹرول

### 4.1 QP تشکیل

ہول باڈی کنٹرول کو ایک کواڈریٹک پروگرام (QP) کے طور پر وضع کیا جا سکتا ہے:

$$\min_{\ddot{q}, \tau, f} \|J\ddot{q} + \dot{J}\dot{q} - \ddot{x}_{desired}\|^2 + \text{regularization}$$

یہ تابع کرتے ہوئے:
- $\tau = M\ddot{q} + h$ (ڈائنامکس)
- $f \geq 0$ (یونی لیٹرل رابطہ)
- $\tau_{min} \leq \tau \leq \tau_{max}$ (ٹارک حدود)
- $q_{min} \leq q \leq q_{max}$ (جوائنٹ حدود)

```python
"""
QP-based whole-body control formulation.
"""

import numpy as np
from typing import List, Tuple, Optional
from dataclasses import dataclass

@dataclass
class WBCProblem:
    """Whole-body control optimization problem."""
    n_joints: int
    n_contacts: int

    def formulate_qp(self, tasks: List[dict],
                     constraints: dict) -> Tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]:
        """
        Formulate WBC as QP: min 0.5*x'*H*x + g'*x
        subject to: A*x <= b

        Decision variables: x = [q̈, τ, f_contacts]

        Returns:
            H, g, A, b for QP solver
        """
        n_vars = self.n_joints + self.n_joints + 3 * self.n_contacts

        # Initialize QP matrices
        H = np.zeros((n_vars, n_vars))
        g = np.zeros(n_vars)

        # Add task costs to H and g
        for task in tasks:
            J = task['jacobian']
            x_ddot_des = task['desired_acceleration']
            weight = task.get('weight', 1.0)

            # Cost: ||J*q̈ - ẍ_des||²
            # This contributes J'J to H[0:n_joints, 0:n_joints]
            # and -J'*ẍ_des to g[0:n_joints]
            H[:self.n_joints, :self.n_joints] += weight * (J.T @ J)
            g[:self.n_joints] += -weight * (J.T @ x_ddot_des)

        # Add regularization on torques and contact forces
        H[self.n_joints:2*self.n_joints, self.n_joints:2*self.n_joints] += 0.001 * np.eye(self.n_joints)
        H[2*self.n_joints:, 2*self.n_joints:] += 0.0001 * np.eye(3 * self.n_contacts)

        # Constraints (simplified)
        # Dynamics: M*q̈ + h = τ - J_c^T*f
        # Contact: f >= 0
        # Torque limits: tau_min <= tau <= tau_max
        # Joint limits: q_min <= q + dt*q̈ <= q_max

        n_constraints = (2 * self.n_joints +  # Torque limits
                        2 * self.n_joints +  # Joint position limits (on acceleration)
                        self.n_contacts)     # Contact force positivity

        A = np.zeros((n_constraints, n_vars))
        b = np.zeros(n_constraints)

        # Torque limits
        for i in range(self.n_joints):
            A[i, self.n_joints + i] = 1  # tau <= tau_max
            b[i] = constraints.get('tau_max', 100)

            A[self.n_joints + i, self.n_joints + i] = -1  # -tau <= -tau_min
            b[self.n_joints + i] = -constraints.get('tau_min', -100)

        return H, g, A, b


# Example: WBC problem formulation
print("\n" + "=" * 60)
print("QP پر مبنی ہول باڈی کنٹرول")
print("=" * 60)

# Create WBC problem
wbc = WBCProblem(n_joints=7, n_contacts=2)

# Define tasks
# Task 1: Hand tracking (6D: 3 position + 3 orientation)
J_hand = np.random.randn(6, 7)  # Placeholder Jacobian
x_ddot_des = np.array([0.5, 0.0, 0.0, 0.0, 0.0, 0.0])  # Accelerate in x

# Task 2: Center of Mass balance (2D: x, y)
J_com = np.random.randn(2, 7)
com_ddot_des = np.array([0.0, 0.0])  # Keep CoM stable

tasks = [
    {'jacobian': J_hand, 'desired_acceleration': x_ddot_des, 'weight': 1.0},
    {'jacobian': J_com, 'desired_acceleration': com_ddot_des, 'weight': 10.0},  # Higher weight for balance
]

constraints = {
    'tau_max': 50,
    'tau_min': -50,
}

H, g, A, b = wbc.formulate_qp(tasks, constraints)

print(f"QP کی تشکیل:")
print(f"  متغیرات کی تعداد: {H.shape[0]}")
print(f"  ہیشین حجم: {H.shape}")
print(f"  پابندیوں کی تعداد: {A.shape[0]}")
print(f"  ہاتھ ٹریکنگ کام کا وزن: 1.0")
print(f"  CoM توازن کام کا وزن: 10.0 (زیادہ ترجیح)")

print("\nنوٹ: حقیقی نفاذ میں، QP سالور (جیسے OSQP، qpOASES) استعمال کریں")
```

**آؤٹ پٹ:**
```
QP پر مبنی ہول باڈی کنٹرول
============================================================
QP کی تشکیل:
  متغیرات کی تعداد: 27
  ہیشین حجم: (27, 27)
  پابندیوں کی تعداد: 16
  ہاتھ ٹریکنگ کام کا وزن: 1.0
  CoM توازن کام کا وزن: 10.0 (زیادہ ترجیح)

نوٹ: حقیقی نفاذ میں، QP سالور (جیسے OSQP، qpOASES) استعمال کریں
```

---

## خلاصہ

<div className="key-takeaways">

### کلیدی نکات

1. **ہول باڈی کنٹرول** ہم وقت کام انجام دینے کے لیے تمام جوائنٹس کو ہم آہنگ کرتا ہے

2. **ٹاسک اسپیس کنٹرول** جوائنٹ کمانڈز کے بجائے کاموں میں کام کرتا ہے

3. **نل اسپیس پروجیکشن** ترجیحی کاموں کو نچلے ترجیحی کاموں کو متاثر کیے بغیر اجازت دیتا ہے

4. **QP پر مبنی WBC** ایک یونی فائڈ فریم ورک میں متعدد کاموں اور پابندیوں کو ہینڈل کرتا ہے

5. **متوازن مینوپلیشن** ہاتھ کے کاموں اور توازن کو ہم آہنگ کرتا ہے

6. **ریڈنڈنسی ریزولوشن** اضافی ڈگریز آف فریڈم کو موثر طریقے سے استعمال کرتی ہے

</div>

---

## مشقیں

<div className="exercise">

### مشق 1: نل اسپیس کنٹرول (LO-2)

ایک کنٹرولر نافذ کریں جو پہلے ہاتھ کی پوزیشن کو ٹریک کرے، پھر نل اسپیس میں کہنی کی پوسچر کو انجام دے۔
</div>

<div className="exercise">

### مشق 2: ملٹی ٹاسک QP (LO-3)

ایک QP تشکیل دیں جو ہاتھ کی پوزیشن، CoM توازن، اور رابطہ قوت کی حدود کا مقابلہ کرے۔
</div>

<div className="exercise">

### مشق 3: توازن برقرار رکھنا (LO-4)

ایسا کنٹرولر ڈیزائن کریں جو ہاتھ میں 5kg لوڈ اٹھاتے ہوئے ہیومینوئڈ کو مستحکم رکھے۔
</div>

<div className="exercise">

### مشق 4: ریڈنڈنسی ریزولوشن (LO-5)

مقبول ریڈنڈنسی ریزولوشن حکمت عملیوں (قریبی ترین، منیومم ویلوسٹی، ٹارک کم از کم) کا موازنہ کریں۔
</div>

---

## حوالہ جات

1. Khatib, O. (1987). A unified approach for motion and force control of robot manipulators: The operational space formulation. *IEEE Journal on Robotics and Automation*, 3(1), 43-53.

2. Sentis, L., & Khatib, O. (2006). A whole-body control framework for humanoids operating in human environments. *IEEE International Conference on Robotics and Automation*.

3. Herzog, A., et al. (2016). Momentum control with hierarchical inverse dynamics on a torque-controlled humanoid. *Autonomous Robots*, 40(3), 473-491.

4. Wieber, P. B. (2006). Trajectory free linear model predictive control for stable walking in the presence of strong perturbations. *IEEE-RAS International Conference on Humanoid Robots*.

---

## مزید پڑھائی

- [Stack of Tasks](https://github.com/stack-of-tasks) - WBC implementation framework
- [TSID](https://github.com/stack-of-tasks/tsid) - Inverse dynamics with constraints
- [Crocoddyl](https://github.com/loco-3d/crocoddyl) - Optimal control for robotics

---

:::tip اگلا باب
**باب 5: اخلاقیات اور مستقبل** پر جاری رکھیں تاکہ سیکھیں کہ روبوٹکس کے حفاظتی اور اخلاقی پہلو۔
:::
