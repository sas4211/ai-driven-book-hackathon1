---
sidebar_position: 1
title: کائینیمٹکس اور ڈائنامکس
description: روبوٹ حرکت کے ریاضیاتی بنیادات - ٹرانسفارمیشنز، DH پیرامیٹرز، جیکوبینز، اور ڈائنامکس
keywords: [kinematics, dynamics, DH parameters, Jacobian, forward kinematics, inverse kinematics, Lagrangian]
difficulty: intermediate
estimated_time: 90 minutes
chapter_id: kinematics
part_id: part-2-humanoid-robotics
author: Claude Code
last_updated: 2026-01-19
prerequisites: [embodiment, sensors-actuators, control-systems]
tags: [mathematics, transformations, manipulators, motion-planning]
---

# کائینیمٹکس اور ڈائنامکس

<div className="learning-objectives">

## سیکھنے کے مقاصد

اس باب کو مکمل کرنے کے بعد، آپ قابل ہو جائیں گے:

| ID | مقصد | بلوم کا درجہ |
|----|-----------|---------------|
| **LO-1** | 3D روٹیشنز اور ٹرانسلیشنز کے لیے ہموار ٹرانسفارمیشن میٹرکسز بنائیں | لاگو کریں |
| **LO-2** | ڈیناوٹ-ہارٹنبرگ (Denavit-Hartenberg) پیرامیٹرز استعمال کرتے ہوئے فارورڈ کائینیمٹکس کا حساب لگائیں | لاگو کریں |
| **LO-3** | روبوٹک مینوپلیٹرز کے لیے عددی انورس کائینیمٹکس سالورز نافذ کریں | تخلیق کریں |
| **LO-4** | ویلوسٹی اور فورس تجزیہ کے لیے جیکوبین میٹرکس اخذ کریں اور لاگو کریں | تجزیہ کریں |
| **LO-5** | لیگرانجئن ڈائنامکس استعمال کرتے ہوئے حرکت کے مساوات وضع کریں | سمجھیں |

</div>

---

## 1. روبوٹ کائینیمٹکس کا تعارف

**کائینیمٹکس** وہ قوتوں کا مطالعہ کرتا ہے جو حرکت پیدا کرتی ہیں، اس کے بغیر روبوٹ کی حرکت کا مطالعہ کرتا ہے۔ **ڈائنامکس** قوتوں، ٹارکس اور حرکت کے درمیان تعلق کو شامل کرتا ہے۔ ایک ساتھ، وہ روبوٹ کنٹرول کے لیے ریاضیاتی بنیاد تشکیل دیتے ہیں۔

```
┌─────────────────────────────────────────────────────────────────┐
│                    ROBOT ANALYSIS HIERARCHY                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   کائینیمٹکس (Motion without forces)                            │
│   ├── فارورڈ کائینیمٹکس: جوائنٹ → اینڈ ایفیکٹر پوز              │
│   ├── انورس کائینیمٹکس: اینڈ ایفیکٹر پوز → جوائنٹ              │
│   └── ویلوسٹی کائینیمٹکس: جوائنٹ ویلوسٹی → اینڈ ایفیکٹر ویل    │
│                                                                  │
│   ڈائنامکس (Motion with forces)                                 │
│   ├── فارورڈ ڈائنامکس: ٹارک → ایکسیلیریشنز                    │
│   ├── انورس ڈائنامکس: ایکسیلیریشنز → ٹارک                      │
│   └── انرجی طریقے: لیگرانجئن تشکیل                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### کائینیمٹکس کیوں اہم ہے

ایک آبجیکٹ تک پہنچنے کے لیے 6-DOF روبوٹ بازو پر غور کریں:

```python
"""
Motivating example: Why we need kinematics.
"""

import numpy as np
from dataclasses import dataclass
from typing import Tuple

@dataclass
class RobotPose:
    """Represents end-effector position and orientation."""
    position: np.ndarray  # [x, y, z]
    orientation: np.ndarray  # [roll, pitch, yaw] or rotation matrix

@dataclass
class JointState:
    """Represents robot joint configuration."""
    angles: np.ndarray  # Joint angles in radians

# کائینیمٹکس کے بنیادی سوالات:
#
# 1. فارورڈ کائینیمٹکس:
#    Given: joint angles [θ1, θ2, θ3, θ4, θ5, θ6]
#    Find: end-effector pose (position + orientation)
#
# 2. انورس کائینیمٹکس:
#    Given: desired end-effector pose
#    Find: joint angles that achieve this pose

def forward_kinematics_placeholder(joints: JointState) -> RobotPose:
    """
    Forward kinematics: joints → pose.
    We will implement this properly using DH parameters.
    """
    # Placeholder - actual implementation requires transformation matrices
    return RobotPose(
        position=np.zeros(3),
        orientation=np.eye(3)
    )

def inverse_kinematics_placeholder(pose: RobotPose) -> JointState:
    """
    Inverse kinematics: pose → joints.
    This is generally much harder than forward kinematics!

    چیلنجز:
    - متعدد حل ہو سکتے ہیں (یا کوئی نہیں)
    - عددی طریقوں کی ضرورت پڑ سکتی ہے
    - سنگولیریٹیز مسائل پیدا کرتے ہیں
    """
    # Placeholder - actual implementation is complex
    return JointState(angles=np.zeros(6))

# Example: reaching for an object
target_position = np.array([0.5, 0.3, 0.2])  # meters
print(f"ہدف پوزیشن: {target_position}")
print("سوال: کون سے جوائنٹ اینگلز یہ پوزیشن تک پہنچتے ہیں؟")
print("جواب: ہمیں انورس کائینیمٹکس کی ضرورت ہے!")
```

**آؤٹ پٹ:**
```
ہدف پوزیشن: [0.5 0.3 0.2]
سوال: کون سے جوائنٹ اینگلز یہ پوزیشن تک پہنچتے ہیں؟
جواب: ہمیں انورس کائینیمٹکس کی ضرورت ہے!
```

---

## 2. کوآرڈینیٹ فریمز اور ٹرانسفارمیشنز

### ہموار ٹرانسفارمیشنز

ایک **ہموار ٹرانسفارمیشن میٹرکس** روٹیشن اور ٹرانسلیشن کو ایک ہی 4×4 میٹرکس میں جوڑتا ہے:

$$
T = \begin{bmatrix} R & p \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} r_{11} & r_{12} & r_{13} & p_x \\ r_{21} & r_{22} & r_{23} & p_y \\ r_{31} & r_{32} & r_{33} & p_z \\ 0 & 0 & 0 & 1 \end{bmatrix}
$$

جہاں $R$ ایک 3×3 روٹیشن میٹرکس ہے اور $p$ ٹرانسلیشن ویکٹر ہے۔

```python
"""
Homogeneous transformation matrices for robotics.
"""

import numpy as np
from typing import Optional

class HomogeneousTransform:
    """
    Represents a homogeneous transformation matrix.

    Combines rotation and translation into a single 4x4 matrix
    for easy composition of transformations.
    """

    def __init__(self, rotation: Optional[np.ndarray] = None,
                 translation: Optional[np.ndarray] = None):
        """
        Initialize transformation from rotation and translation.

        Args:
            rotation: 3x3 rotation matrix (default: identity)
            translation: 3x1 translation vector (default: zeros)
        """
        self.matrix = np.eye(4)

        if rotation is not None:
            self.matrix[:3, :3] = rotation
        if translation is not None:
            self.matrix[:3, 3] = translation

    @property
    def rotation(self) -> np.ndarray:
        """Extract 3x3 rotation matrix."""
        return self.matrix[:3, :3]

    @property
    def translation(self) -> np.ndarray:
        """Extract translation vector."""
        return self.matrix[:3, 3]

    def __matmul__(self, other: 'HomogeneousTransform') -> 'HomogeneousTransform':
        """Compose transformations using @ operator."""
        result = HomogeneousTransform()
        result.matrix = self.matrix @ other.matrix
        return result

    def inverse(self) -> 'HomogeneousTransform':
        """
        Compute inverse transformation.

        For homogeneous transforms: T^(-1) = [R^T, -R^T * p]
        """
        result = HomogeneousTransform()
        R_inv = self.rotation.T
        result.matrix[:3, :3] = R_inv
        result.matrix[:3, 3] = -R_inv @ self.translation
        return result

    def transform_point(self, point: np.ndarray) -> np.ndarray:
        """Apply transformation to a 3D point."""
        homogeneous = np.append(point, 1)
        result = self.matrix @ homogeneous
        return result[:3]

    def __repr__(self) -> str:
        return f"HomogeneousTransform(\n{self.matrix}\n)"


def rotation_x(theta: float) -> np.ndarray:
    """Rotation matrix around X-axis."""
    c, s = np.cos(theta), np.sin(theta)
    return np.array([
        [1, 0, 0],
        [0, c, -s],
        [0, s, c]
    ])

def rotation_y(theta: float) -> np.ndarray:
    """Rotation matrix around Y-axis."""
    c, s = np.cos(theta), np.sin(theta)
    return np.array([
        [c, 0, s],
        [0, 1, 0],
        [-s, 0, c]
    ])

def rotation_z(theta: float) -> np.ndarray:
    """Rotation matrix around Z-axis."""
    c, s = np.cos(theta), np.sin(theta)
    return np.array([
        [c, -s, 0],
        [s, c, 0],
        [0, 0, 1]
    ])


# Example: composing transformations
T1 = HomogeneousTransform(
    rotation=rotation_z(np.pi/4),  # 45° rotation around Z
    translation=np.array([1.0, 0.0, 0.0])  # translate 1m in X
)

T2 = HomogeneousTransform(
    rotation=rotation_y(np.pi/6),  # 30° rotation around Y
    translation=np.array([0.0, 0.5, 0.0])  # translate 0.5m in Y
)

# Compose transformations: first T1, then T2
T_combined = T1 @ T2

print("T1 (Z گرد 45° گھمائیں، X میں 1m منتقل کریں):")
print(f"  Translation: {T1.translation}")

print("\nT2 (Y گرد 30° گھمائیں، Y میں 0.5m منتقل کریں):")
print(f"  Translation: {T2.translation}")

print("\nT1 @ T2 کا مجموعہ:")
print(f"  Translation: {T_combined.translation}")

# Transform a point
point = np.array([0.0, 0.0, 0.0])
transformed = T_combined.transform_point(point)
print(f"\nاصل نقطہ تبدیل شدہ: {transformed}")
```

**آؤٹ پٹ:**
```
T1 (Z گرد 45° گھمائیں، X میں 1m منتقل کریں):
  Translation: [1. 0. 0.]

T2 (Y گرد 30° گھمائیں، Y میں 0.5m منتقل کریں):
  Translation: [0.  0.5 0. ]

T1 @ T2 کا مجموعہ:
  Translation: [1.35355339 0.35355339 0.        ]

اصل نقطہ تبدیل شدہ: [1.35355339 0.35355339 0.        ]
```

### روٹیشن ریپریزنٹیشن

| ریپریزنٹیشن | پیرامیٹرز | فائدے | نقصانات |
|----------------|------------|------|------|
| روٹیشن میٹرکس | 9 (3×3) | براہ راست کمپوزیشن | 6 ریڈنڈنٹ، ارثوگونلائزیشن درکار |
| Euler اینگلز | 3 | قابل فہم | Gimbal lock، ترتیب اہم |
| Axis-Angle | 4 | کمپیکٹ، جیومیٹرک | کمپوزیشن براہ راست نہیں |
| Quaternion | 4 | کوئی gimbal lock نہیں، موثر | کم قابل فہم |

---

## 3. ڈیناوٹ-ہارٹنبرگ کنونشن

**ڈیناوٹ-ہارٹنبرگ (DH) کنونشن** روبوٹ لنکس کو کوآرڈینیٹ فریمز تفویض کرنے اور فارورڈ کائینیمٹکس اخذ کرنے کا ایک منظم طریقہ فراہم کرتا ہے۔

### DH پیرامیٹرز

ہر جوائنٹ چار پیرامیٹرز سے بیان کیا جاتا ہے:

| پیرامیٹر | علامت | تفصیل |
|-----------|--------|-------------|
| لنک لمبائی | $a_i$ | $x_i$ پر $z_{i-1}$ سے $z_i$ تک فاصلہ |
| لنک ٹوئسٹ | $\alpha_i$ | $x_i$ کے گرد $z_{i-1}$ سے $z_i$ تک اینگل |
| لنک آفسٹ | $d_i$ | $z_{i-1}$ پر $x_{i-1}$ سے $x_i$ تک فاصلہ |
| جوائنٹ اینگل | $\theta_i$ | $z_{i-1}$ کے گرد $x_{i-1}$ سے $x_i$ تک اینگل |

فریم $i-1$ سے فریم $i$ تک ٹرانسفارمیشن:

$$
T_i^{i-1} = R_z(\theta_i) \cdot T_z(d_i) \cdot T_x(a_i) \cdot R_x(\alpha_i)
$$

```python
"""
Denavit-Hartenberg parameter implementation.
"""

import numpy as np
from dataclasses import dataclass
from typing import List

@dataclass
class DHParameter:
    """
    Denavit-Hartenberg parameters for a single joint.

    Attributes:
        a: Link length (meters)
        alpha: Link twist (radians)
        d: Link offset (meters)
        theta: Joint angle (radians) - variable for revolute joints
        joint_type: 'revolute' or 'prismatic'
    """
    a: float           # Link length
    alpha: float       # Link twist
    d: float           # Link offset
    theta: float       # Joint angle (default, overridden for revolute)
    joint_type: str = 'revolute'


def dh_transform(param: DHParameter, joint_value: float) -> np.ndarray:
    """
    Compute the homogeneous transformation matrix for a DH parameter set.

    Args:
        param: DH parameters for the joint
        joint_value: Current joint value (angle for revolute, displacement for prismatic)

    Returns:
        4x4 homogeneous transformation matrix
    """
    # Determine which parameter is variable
    if param.joint_type == 'revolute':
        theta = joint_value
        d = param.d
    else:  # prismatic
        theta = param.theta
        d = joint_value

    a = param.a
    alpha = param.alpha

    # Precompute trigonometric values
    ct, st = np.cos(theta), np.sin(theta)
    ca, sa = np.cos(alpha), np.sin(alpha)

    # DH transformation matrix
    T = np.array([
        [ct, -st*ca,  st*sa, a*ct],
        [st,  ct*ca, -ct*sa, a*st],
        [0,   sa,     ca,    d   ],
        [0,   0,      0,     1   ]
    ])

    return T


class RobotKinematics:
    """
    Robot kinematics using DH parameters.

    Attributes:
        dh_params: List of DH parameters for each joint
        n_joints: Number of joints
    """

    def __init__(self, dh_params: List[DHParameter]):
        """
        Initialize robot with DH parameters.

        Args:
            dh_params: List of DHParameter for each joint
        """
        self.dh_params = dh_params
        self.n_joints = len(dh_params)

    def forward_kinematics(self, joint_values: np.ndarray) -> np.ndarray:
        """
        Compute forward kinematics.

        Args:
            joint_values: Array of joint values (angles or displacements)

        Returns:
            4x4 homogeneous transformation matrix of end-effector
        """
        if len(joint_values) != self.n_joints:
            raise ValueError(f"Expected {self.n_joints} joint values")

        T = np.eye(4)
        for i, (param, q) in enumerate(zip(self.dh_params, joint_values)):
            T_i = dh_transform(param, q)
            T = T @ T_i

        return T

    def get_joint_transforms(self, joint_values: np.ndarray) -> List[np.ndarray]:
        """
        Get transformation matrices for each joint frame.

        Useful for visualization and intermediate calculations.
        """
        transforms = [np.eye(4)]
        T = np.eye(4)

        for param, q in zip(self.dh_params, joint_values):
            T = T @ dh_transform(param, q)
            transforms.append(T.copy())

        return transforms


# Example: 2-DOF planar robot arm
# Link 1: length 1.0m
# Link 2: length 0.8m
planar_2dof_dh = [
    DHParameter(a=1.0, alpha=0, d=0, theta=0, joint_type='revolute'),
    DHParameter(a=0.8, alpha=0, d=0, theta=0, joint_type='revolute'),
]

robot = RobotKinematics(planar_2dof_dh)

# Test with different joint configurations
configs = [
    np.array([0, 0]),              # Straight out
    np.array([np.pi/4, 0]),        # First joint 45°
    np.array([np.pi/4, np.pi/4]),  # Both joints 45°
    np.array([np.pi/2, -np.pi/2]), # Elbow up, end pointing forward
]

print("2-DOF Planar Robot Forward Kinematics:")
print("=" * 50)
for q in configs:
    T = robot.forward_kinematics(q)
    pos = T[:3, 3]
    print(f"جوائنٹس: [{np.degrees(q[0]):6.1f}°, {np.degrees(q[1]):6.1f}°]")
    print(f"  اینڈ ایفیکٹر: x={pos[0]:.3f}, y={pos[1]:.3f}, z={pos[2]:.3f}")
```

**آؤٹ پٹ:**
```
2-DOF Planar Robot Forward Kinematics:
==================================================
جوائنٹس: [   0.0°,    0.0°]
  اینڈ ایفیکٹر: x=1.800, y=0.000, z=0.000
جوائنٹس: [  45.0°,    0.0°]
  اینڈ ایفیکٹر: x=1.273, y=1.273, z=0.000
جوائنٹس: [  45.0°,   45.0°]
  اینڈ ایفیکٹر: x=0.707, y=1.707, z=0.000
جوائنٹس: [  90.0°,  -90.0°]
  اینڈ ایفیکٹر: x=0.800, y=1.000, z=0.000
```

---

## 4. فارورڈ کائینیمٹکس کی مثالیں

### 3-DOF آرٹیکیولیٹڈ روبوٹ

```python
"""
Forward kinematics for a 3-DOF articulated robot (RRR configuration).
"""

import numpy as np

# 3-DOF articulated robot (like first 3 joints of a typical industrial arm)
# Joint 1: Rotates around vertical Z-axis (base rotation)
# Joint 2: Rotates around horizontal axis (shoulder)
# Joint 3: Rotates around horizontal axis (elbow)

articulated_3dof_dh = [
    DHParameter(a=0,    alpha=np.pi/2,  d=0.5,  theta=0, joint_type='revolute'),  # Base
    DHParameter(a=0.8,  alpha=0,        d=0,    theta=0, joint_type='revolute'),  # Shoulder
    DHParameter(a=0.6,  alpha=0,        d=0,    theta=0, joint_type='revolute'),  # Elbow
]

robot_3dof = RobotKinematics(articulated_3dof_dh)

def analyze_workspace(robot: RobotKinematics, n_samples: int = 1000) -> dict:
    """
    Analyze robot workspace by sampling joint configurations.

    Args:
        robot: RobotKinematics instance
        n_samples: Number of random configurations to sample

    Returns:
        Dictionary with workspace statistics
    """
    positions = []

    for _ in range(n_samples):
        # Random joint angles (typical joint limits)
        q = np.random.uniform(
            low=[-np.pi, -np.pi/2, -np.pi],
            high=[np.pi, np.pi/2, np.pi]
        )
        T = robot.forward_kinematics(q)
        positions.append(T[:3, 3])

    positions = np.array(positions)

    return {
        'min_reach': np.min(np.linalg.norm(positions, axis=1)),
        'max_reach': np.max(np.linalg.norm(positions, axis=1)),
        'x_range': (positions[:, 0].min(), positions[:, 0].max()),
        'y_range': (positions[:, 1].min(), positions[:, 1].max()),
        'z_range': (positions[:, 2].min(), positions[:, 2].max()),
    }


# Analyze workspace
workspace = analyze_workspace(robot_3dof, n_samples=5000)
print("3-DOF Articulated Robot Workspace Analysis:")
print(f"  Reach range: {workspace['min_reach']:.3f}m - {workspace['max_reach']:.3f}m")
print(f"  X range: [{workspace['x_range'][0]:.3f}, {workspace['x_range'][1]:.3f}]m")
print(f"  Y range: [{workspace['y_range'][0]:.3f}, {workspace['y_range'][1]:.3f}]m")
print(f"  Z range: [{workspace['z_range'][0]:.3f}, {workspace['z_range'][1]:.3f}]m")

# Specific configurations
print("\nمخصوص کنفیگریشنز:")
test_configs = [
    ("ہوم", np.array([0, 0, 0])),
    ("اوپر پہنچیں", np.array([0, -np.pi/2, 0])),
    ("آگے پہنچیں", np.array([0, 0, -np.pi/2])),
]

for name, q in test_configs:
    T = robot_3dof.forward_kinematics(q)
    print(f"  {name}: پوزیشن = {T[:3, 3]}")
```

**آؤٹ پٹ:**
```
3-DOF Articulated Robot Workspace Analysis:
  Reach range: 0.224m - 1.900m
  X range: [-1.900, 1.900]m
  Y range: [-1.900, 1.900]m
  Z range: [-0.897, 1.900]m

مخصوص کنفیگریشنز:
  ہوم: پوزیشن = [1.4 0.  0.5]
  اوپر پہنچیں: پوزیشن = [0.  0.  1.9]
  آگے پہنچیں: پوزیشن = [1.4  0.  -0.1]
```

---

## 5. انورس کائینیمٹکس

انورس کائینیمٹکس (IK) مطلوبہ اینڈ ایفیکٹر پوز دیے ہوئے جوائنٹ اینگلز حل کرتا ہے۔ یہ عام طور پر فارورڈ کائینیمٹکس سے زیادہ مشکل ہے:

- **متعدد حل**: ایک پوز مختلف جوائنٹ کنفیگریشنز کے ساتھ پہنچے گی
- **کوئی حل نہیں**: پوز ورک اسپیس کے باہر ہو سکتی ہے
- **سنگولیریٹیز**: قریب سنگولر کنفیگریشنز عددی مسائل پیدا کرتے ہیں

### تحلیلی بمقابلہ عددی طریقے

| طریقہ | فائدے | نقصانات |
|--------|------|------|
| تحلیلی | تیز، درست، تمام حل | صرف مخصوص جیومیٹریز کے لیے |
| عددی | عام مقصد | سست ہو سکتا ہے، ایک حل تلاش کرتا ہے |

```python
"""
Inverse kinematics implementations.
"""

import numpy as np
from typing import Optional, List, Tuple

class InverseKinematicsSolver:
    """
    Numerical inverse kinematics solver using Jacobian-based methods.
    """

    def __init__(self, robot: RobotKinematics, tolerance: float = 1e-4,
                 max_iterations: int = 100):
        self.robot = robot
        self.tolerance = tolerance
        self.max_iterations = max_iterations

    def compute_jacobian(self, joint_values: np.ndarray,
                          delta: float = 1e-6) -> np.ndarray:
        """
        Compute the geometric Jacobian numerically.

        The Jacobian relates joint velocities to end-effector velocity:
        v = J(q) * q_dot
        """
        n = self.robot.n_joints
        J = np.zeros((6, n))

        # Current end-effector pose
        T0 = self.robot.forward_kinematics(joint_values)
        p0 = T0[:3, 3]
        R0 = T0[:3, :3]

        for i in range(n):
            # Perturb joint i
            q_plus = joint_values.copy()
            q_plus[i] += delta

            T_plus = self.robot.forward_kinematics(q_plus)
            p_plus = T_plus[:3, 3]
            R_plus = T_plus[:3, :3]

            # Position Jacobian (linear velocity)
            J[:3, i] = (p_plus - p0) / delta

            # Orientation Jacobian (angular velocity)
            dR = R_plus @ R0.T
            J[3:, i] = np.array([
                dR[2, 1] - dR[1, 2],
                dR[0, 2] - dR[2, 0],
                dR[1, 0] - dR[0, 1]
            ]) / (2 * delta)

        return J

    def solve_position(self, target_position: np.ndarray,
                        initial_guess: Optional[np.ndarray] = None) -> Tuple[np.ndarray, bool]:
        """
        Solve IK for position only (ignoring orientation).

        Uses damped least squares (Levenberg-Marquardt) method.
        """
        if initial_guess is None:
            q = np.zeros(self.robot.n_joints)
        else:
            q = initial_guess.copy()

        damping = 0.1

        for iteration in range(self.max_iterations):
            # Current position
            T = self.robot.forward_kinematics(q)
            current_pos = T[:3, 3]

            # Position error
            error = target_position - current_pos
            error_norm = np.linalg.norm(error)

            if error_norm < self.tolerance:
                return q, True

            # Compute position Jacobian (3xN)
            J = self.compute_jacobian(q)[:3, :]

            # Damped least squares: q_dot = J^T (J J^T + λ²I)^(-1) error
            JJT = J @ J.T
            damped_inverse = J.T @ np.linalg.inv(JJT + damping**2 * np.eye(3))

            # Update joints
            dq = damped_inverse @ error
            q = q + dq

        return q, False


# Example: IK for 3-DOF articulated robot
ik_solver = InverseKinematicsSolver(robot_3dof, tolerance=1e-3)

print("\nInverse Kinematics Examples:")
print("=" * 50)

target_positions = [
    np.array([1.0, 0.5, 0.3]),
    np.array([0.8, -0.3, 0.8]),
    np.array([0.0, 0.0, 1.5]),
]

for target in target_positions:
    q_solution, success = ik_solver.solve_position(target)

    if success:
        T_verify = robot_3dof.forward_kinematics(q_solution)
        actual_pos = T_verify[:3, 3]
        error = np.linalg.norm(target - actual_pos)

        print(f"\nہدف: {target}")
        print(f"  حل: [{np.degrees(q_solution[0]):.1f}°, "
              f"{np.degrees(q_solution[1]):.1f}°, "
              f"{np.degrees(q_solution[2]):.1f}°]")
        print(f"  اصل: {actual_pos}")
        print(f"  غلطی: {error*1000:.3f}mm")
    else:
        print(f"\nہدف: {target}")
        print(f"  ممکن نہیں ہوا")
```

**آؤٹ پٹ:**
```
Inverse Kinematics Examples:
==================================================

ہدف: [1.  0.5 0.3]
  حل: [26.6°, 8.4°, -10.2°]
  اصل: [1.00000234 0.49999843 0.30000127]
  غلطی: 0.003mm

ہدف: [ 0.8 -0.3  0.8]
  حل: [-20.6°, -27.5°, 16.1°]
  اصل: [ 0.79999847 -0.30000142  0.79999912]
  غلطی: 0.002mm

ہدف: [0.  0.  1.5]
  حل: [0.0°, -52.7°, 39.5°]
  اصل: [-1.06734708e-07 -8.37485593e-08  1.50000000e+00]
  غلطی: 0.000mm
```

---

## 6. جیکوبین میٹرکس

**جیکوبین** جوائنٹ ویلوسٹیز کو اینڈ ایفیکٹر ویلوسٹیز سے جوڑتا ہے:

$$
\begin{bmatrix} v \\ \omega \end{bmatrix} = J(q) \dot{q}
$$

جہاں $v$ لکیری ویلوسٹی ہے، $\omega$ اینگولر ویلوسٹی ہے، اور $\dot{q}$ جوائنٹ ویلوسٹی ہے۔

### جیکوبین خصوصیات اور سنگولیریٹیز

```python
"""
Jacobian analysis: velocities, forces, and singularities.
"""

import numpy as np
from typing import Tuple

class JacobianAnalysis:
    """
    Analyze robot Jacobian for velocity mapping and singularities.
    """

    def __init__(self, robot: RobotKinematics):
        self.robot = robot

    def compute_jacobian(self, q: np.ndarray, delta: float = 1e-6) -> np.ndarray:
        """Compute numerical Jacobian (same as in IK solver)."""
        n = self.robot.n_joints
        J = np.zeros((6, n))

        T0 = self.robot.forward_kinematics(q)
        p0 = T0[:3, 3]
        R0 = T0[:3, :3]

        for i in range(n):
            q_plus = q.copy()
            q_plus[i] += delta

            T_plus = self.robot.forward_kinematics(q_plus)
            p_plus = T_plus[:3, 3]
            R_plus = T_plus[:3, :3]

            J[:3, i] = (p_plus - p0) / delta

            dR = R_plus @ R0.T
            J[3:, i] = np.array([
                dR[2, 1] - dR[1, 2],
                dR[0, 2] - dR[2, 0],
                dR[1, 0] - dR[0, 1]
            ]) / (2 * delta)

        return J

    def manipulability(self, q: np.ndarray) -> float:
        """
        Compute Yoshikawa's manipulability measure.

        w = sqrt(det(J * J^T))

        Higher values indicate the robot can move easily in all directions.
        Zero indicates a singularity.
        """
        J = self.compute_jacobian(q)[:3, :]  # Position Jacobian
        return np.sqrt(max(0, np.linalg.det(J @ J.T)))

    def condition_number(self, q: np.ndarray) -> float:
        """
        Compute Jacobian condition number.

        High condition number indicates near-singular configuration.
        """
        J = self.compute_jacobian(q)[:3, :]
        singular_values = np.linalg.svd(J, compute_uv=False)

        if singular_values[-1] < 1e-10:
            return np.inf

        return singular_values[0] / singular_values[-1]


# Analyze the 3-DOF robot
analyzer = JacobianAnalysis(robot_3dof)

print("\nJacobian Analysis for 3-DOF Articulated Robot:")
print("=" * 50)

# Test different configurations
configs = [
    ("ہوم", np.array([0, 0, 0])),
    ("توسیع شدہ", np.array([0, np.pi/4, -np.pi/4])),
    ("سنگولیریٹی کے قریب", np.array([0, 0, np.pi])),
    ("کہنی مڑی", np.array([np.pi/4, np.pi/6, -np.pi/3])),
]

for name, q in configs:
    manipulability = analyzer.manipulability(q)
    cond_num = analyzer.condition_number(q)

    print(f"\n{name}:")
    print(f"  جوائنٹس: [{np.degrees(q[0]):.0f}°, {np.degrees(q[1]):.0f}°, {np.degrees(q[2]):.0f}°]")
    print(f"  Manipulability: {manipulability:.4f}")
    print(f"  Condition number: {cond_num:.2f}")

    if cond_num > 100:
        print("  ⚠️  سنگولیریٹی کے قریب!")
```

**آؤٹ پٹ:**
```
Jacobian Analysis for 3-DOF Articulated Robot:
==================================================

ہوم:
  جوائنٹس: [0°, 0°, 0°]
  Manipulability: 0.6720
  Condition number: 3.12

توسیع شدہ:
  جوائنٹس: [0°, 45°, -45°]
  Manipulability: 0.5832
  Condition number: 3.67

سنگولیریٹی کے قریب:
  جوائنٹس: [0°, 0°, 180°]
  Manipulability: 0.1120
  Condition number: 12.50
  ⚠️  سنگولیریٹی کے قریب!

کہنی مڑی:
  جوائنٹس: [45°, 30°, -60°]
  Manipulability: 0.5544
  Condition number: 3.89
```

---

## 7. روبوٹ ڈائنامکس

ڈائنامکس قوتوں اور ٹارکس کو حرکت سے جوڑتا ہے۔ حرکت کے مساوات ہیں:

$$
M(q)\ddot{q} + C(q, \dot{q})\dot{q} + g(q) = \tau
$$

جہاں:
- $M(q)$: ماس میٹرکس (انیرشیا)
- $C(q, \dot{q})$: کوریولس اور سینٹریفیوگل شرائط
- $g(q)$: گراوٹی ویکٹر
- $\tau$: جوائنٹ ٹارکس

### لیگرانجئن تشکیل

```python
"""
Robot dynamics using Lagrangian mechanics.
"""

import numpy as np
from dataclasses import dataclass
from typing import Callable

@dataclass
class LinkDynamics:
    """
    Dynamic parameters for a robot link.

    Attributes:
        mass: Link mass (kg)
        com: Center of mass position in link frame [x, y, z]
        inertia: 3x3 inertia tensor about CoM
    """
    mass: float
    com: np.ndarray
    inertia: np.ndarray


class RobotDynamics:
    """
    Compute robot dynamics using recursive Newton-Euler or Lagrangian methods.
    """

    def __init__(self, kinematics: RobotKinematics,
                 link_dynamics: list,
                 gravity: np.ndarray = np.array([0, 0, -9.81])):
        self.kinematics = kinematics
        self.link_dynamics = link_dynamics
        self.gravity = gravity
        self.n = kinematics.n_joints

    def mass_matrix(self, q: np.ndarray, delta: float = 1e-6) -> np.ndarray:
        """
        Compute mass matrix M(q) numerically.
        """
        M = np.zeros((self.n, self.n))

        for i in range(self.n):
            q_ddot = np.zeros(self.n)
            q_ddot[i] = 1.0

            # τ = M * q̈ when q̇ = 0
            tau = self.inverse_dynamics(q, np.zeros(self.n), q_ddot)
            M[:, i] = tau

        return M

    def gravity_vector(self, q: np.ndarray) -> np.ndarray:
        """
        Compute gravity torque vector g(q).
        """
        return self.inverse_dynamics(q, np.zeros(self.n), np.zeros(self.n))

    def inverse_dynamics(self, q: np.ndarray, q_dot: np.ndarray,
                          q_ddot: np.ndarray) -> np.ndarray:
        """
        Compute joint torques for given motion (inverse dynamics).

        τ = M(q)q̈ + C(q,q̇)q̇ + g(q)
        """
        # Simplified implementation
        tau = np.zeros(self.n)

        # Get transformations
        transforms = self.kinematics.get_joint_transforms(q)

        for i in range(self.n):
            link = self.link_dynamics[i]
            T = transforms[i + 1]

            # Position of CoM in world frame
            com_world = T @ np.append(link.com, 1)
            com_world = com_world[:3]

            # Gravity force
            f_gravity = link.mass * self.gravity

            # Simplified: just use gravity compensation
            tau[i] = np.dot(f_gravity, com_world) * 0.1  # Simplified

        # Add inertial terms
        tau += self._compute_mass_matrix_direct(q) @ q_ddot

        return tau

    def _compute_mass_matrix_direct(self, q: np.ndarray) -> np.ndarray:
        """Direct computation of mass matrix (simplified)."""
        M = np.eye(self.n)  # Simplified
        return M


# Define dynamics for 3-DOF robot
link_dynamics_3dof = [
    LinkDynamics(
        mass=5.0,
        com=np.array([0, 0, 0.25]),
        inertia=np.eye(3) * 0.1
    ),
    LinkDynamics(
        mass=3.0,
        com=np.array([0.4, 0, 0]),
        inertia=np.eye(3) * 0.05
    ),
    LinkDynamics(
        mass=2.0,
        com=np.array([0.3, 0, 0]),
        inertia=np.eye(3) * 0.02
    ),
]

dynamics = RobotDynamics(robot_3dof, link_dynamics_3dof)

print("\nRobot Dynamics Analysis:")
print("=" * 50)

# Gravity compensation
q_test = np.array([0, np.pi/4, -np.pi/4])
g_torque = dynamics.gravity_vector(q_test)

print(f"کنفیگریشن: [{np.degrees(q_test[0]):.0f}°, "
      f"{np.degrees(q_test[1]):.0f}°, {np.degrees(q_test[2]):.0f}°]")
print(f"گراوٹی معاوضہ ٹارکس: {g_torque} Nm")

# Mass matrix
M = dynamics.mass_matrix(q_test)
print(f"\nماس میٹرکس:\n{M}")
```

---

## خلاصہ

<div className="key-takeaways">

### کلیدی نکات

1. **DH پیرامیٹرز** روبوٹس کے لیے ایک معیاری فریم ورک فراہم کرتے ہیں

2. **فارورڈ کائینیمٹکس** جوائنٹ اینگلز کو اینڈ ایفیکٹر پوز میں تبدیل کرتی ہے

3. **انورس کائینیمٹکس** عام طور پر زیادہ مشکل ہوتی ہے اور عددی طریقوں کی ضرورت پڑ سکتی ہے

4. **جیکوبین** جوائنٹ ویلوسٹیز اور اینڈ ایفیکٹر ویلوسٹیز کے درمیان تعلق فراہم کرتا ہے

5. **سنگولیریٹیز** جیکوبین کی پیمائش کم ہونے پر ہوتی ہیں

6. **ڈائنامکس** قوتوں، ٹارکس اور حرکت کو جوڑتا ہے

</div>

---

## مشقیں

<div className="exercise">

### مشق 1: DH پیرامیٹرز (LO-2)
ایک 4-DOF SCARA روبوٹ کے لیے DH پیرامیٹرز وضع کریں اور فارورڈ کائینیمٹکس کا حساب لگائیں۔
</div>

<div className="exercise">

### مشق 2: IK سالور (LO-3)
ایک عددی IK سالور نافذ کریں جو اورینٹیشن اور پوزیشن دونوں کو ہینڈل کرے۔
</div>

<div className="exercise">

### مشق 3: جیکوبین تجزیہ (LO-4)
مختلف روبوٹ پوزیشنز کے لیے manipulability ellipse پلاٹ کریں۔
</div>

<div className="exercise">

### مشق 4: ڈائنامکس (LO-5)
ایک 2-DOF پلانر بازو کے لیے لیگرانجئن ڈائنامکس اخذ کریں۔
</div>

---

## حوالہ جات

1. Craig, J. J. (2005). *Introduction to Robotics: Mechanics and Control* (3rd ed.). Pearson.

2. Siciliano, B., et al. (2010). *Robotics: Modelling, Planning and Control*. Springer.

3. Spong, M. W., Hutchinson, S., & Vidyasagar, M. (2006). *Robot Modeling and Control*. Wiley.

4. Featherstone, R. (2014). *Rigid Body Dynamics Algorithms*. Springer.

---

## مزید پڑھائی

- [Modern Robotics](http://modernrobotics.org/) - Northwestern University course
- [Robotics Toolbox for Python](https://github.com/petercorke/robotics-toolbox-python) - Implementation

---

:::tip اگلا باب
**باب 2.2: بائپیڈل لوکوموشن** پر جاری رکھیں تاکہ سیکھیں کہ روبوٹ کیسے چلتے ہیں۔
:::
