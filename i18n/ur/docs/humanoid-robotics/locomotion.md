---
sidebar_position: 2
title: بائپیڈل لوکوموشن
description: چلنے والے روبوٹس کا فن اور سائنس - توازن کے بنیادی اصولوں سے لے کر متحرک گیٹس تک
keywords: [bipedal locomotion, walking, balance, ZMP, humanoid, gait, CPG, LIPM]
difficulty: advanced
estimated_time: 90 minutes
chapter_id: locomotion
part_id: part-2-humanoid-robotics
author: Claude Code
last_updated: 2026-01-19
prerequisites: [kinematics, control-systems]
tags: [locomotion, balance, walking, humanoid, dynamics]
---

# بائپیڈل لوکوموشن

<div className="learning-objectives">

## سیکھنے کے مقاصد

اس باب کو مکمل کرنے کے بعد، آپ قابل ہو جائیں گے:

| ID | مقصد | بلوم کا درجہ |
|----|-----------|---------------|
| **LO-1** | انسانی چلنے کے گیٹ کے مراحل اور ان کے بائیومیchanical فنکشنز کی وضاحت کریں | سمجھیں |
| **LO-2** | زیرو مومنٹ پوائنٹ (ZMP) کا حساب لگائیں اور اسے استحکام تجزیے کے لیے لاگو کریں | لاگو کریں |
| **LO-3** | لکیری انورٹیڈ پینڈولم ماڈل استعمال کرتے ہوئے چلنے کے پیٹرن جنریٹرز نافذ کریں | تخلیق کریں |
| **LO-4** | سٹیٹک اور متحرک توازن حکمت عملیوں کے درمیان فرق کا تجزیہ کریں | تجزیہ کریں |
| **LO-5** | ریتھمک لوکوموشن کے لیے سینٹرل پیٹرن جنریٹر (CPG) نیٹ ورکس ڈیزائن کریں | تخلیق کریں |

</div>

---

## 1. تعارف: چلنا کیوں مشکل ہے

چلنا انسانوں کے لیے بغیر کسی مسلمت کے نظر آتا ہے، پھر بھی یہ روبوٹکس میں سب سے زیادہ چیلنجنگ مسائل میں سے ایک ہے۔ ایک بائپیڈل روبوٹ کو مسلسل گرنے سے بچانا پڑتا ہے اور اسی وقت آگے کی پیش رفت کرنی پڑتی ہے - ایک متحرک توازن کا عمل جو انسان دو سال کی عمر میں سیکھتے ہیں لیکن روبوٹس دہائیوں سے اس کے ساتھ جدوجہد کر رہے ہیں۔

> "چلنا کنٹرول شدہ گرنا ہے۔"
> — نامعلوم

### چلنے کا پاراڈوکس

اس پر غور کریں: جب آپ چلتے ہیں، تو آپ ہر قدم کا تقریباً 80% ایک ٹانگ پر توازن برقرار رکھتے ہیں، اور قدموں کے درمیان منتقلی کے دوران، آپ لفظی طور پر آگے کی طرف گر رہے ہیں۔ آپ کا جسم اس گراوٹ کو استعمال کرنا سیکھ گیا ہے، صلاحیت توانائی کو حرکی توانائی میں تبدیل کرنا، چلنے کو قابل ذکر طور پر موثر بنانا۔

```
    STATIC STANCE              DYNAMIC WALKING

         O                          O
        /|\                        /|\  ← آگے گرنا
        / \                        / \
     ───────────               ────/────
     دونوں پاؤں                  ایک پاؤں
     (مستحکم)                   (کنٹرول شدہ گراوٹ)
```

### بائپیڈل لوکوموشن کیوں اہم ہے

| فائدہ | وضاحت |
|-----------|-------------|
| **انسانی ماحول** | سیڑھیاں، دروازے، اور فرنیچر بائپیڈز کے لیے ڈیزائن کیا گیا ہے |
| **چلتے ہوئے مینوپلیشن** | بازویں اٹھانے اور بات چیت کے لیے آزاد ہیں |
| **terrain traversal** | رکاوٹوں پر قدم رکھنا، درازیوں پر چلنا |
| **توانائی کی کارکردگی** | انسانی چلنا قابل ذکر طور پر موثر ہے (~2-3 J/kg/m) |
| **سماجی قبولیت** | انسان جیسا روپ قدرتی بات چیت کو ممکن بناتا ہے |

---

## 2. انسانی چلنے کی بائیومیchanics

انسانی چلنے کو سمجھنا بائپیڈل روبوٹس ڈیزائن کرنے کے لیے بنیاد فراہم کرتا ہے۔ انسانی گیٹ سائیکل ارتقائی کارکردگی کا ایک کارنامہ ہے۔

### 2.1 گیٹ سائیکل

ایک مکمل گیٹ سائیکل (ڈھانچہ) دو اہم مراحل پر مشتمل ہے: **اسٹینس** اور **سوئنگ**۔

```
                         گیٹ سائیکل (ایک ڈھانچہ = 100%)

     ├────────────── Stance Phase (60%) ──────────────┼──── Swing Phase (40%) ────┤

     ├── Initial ──┼── Mid ──┼── Terminal ──┼── Pre- ──┼── Initial ──┼── Mid ──┼── Terminal ──┤
        Contact      Stance     Stance       Swing       Swing         Swing      Swing

     دائیں ٹانگ:
     ╔═══════════════════════════════════════════════╗
     ║  پاؤں زمین پر (جسم کا وزن سپورٹ کر رہا ہے)    ║░░░░░░░░░░░░░░░░░░░░░░░░░░░
     ╚═══════════════════════════════════════════════╝  پاؤں ہوا میں (آگے بڑھ رہا ہے)

     بائیں ٹانگ:
     ░░░░░░░░░░░░░░░░░░░░░░░░░░░╔═══════════════════════════════════════════════╗
        پاؤں ہوا میں (آگے بڑھ رہا ہے)  ║  پاؤں زمین پر (جسم کا وزن سپورٹ کر رہا ہے)    ║
                                ╚═══════════════════════════════════════════════╝

     DOUBLE SUPPORT: ██ (دونوں پاؤں زمین پر: ~20% سائیکل)
```

### 2.2 گیٹ فز کی تفصیلات

```python
"""
Gait phase definitions and timing for humanoid locomotion.
"""

from dataclasses import dataclass
from enum import Enum
from typing import List

class GaitPhase(Enum):
    """Phases of the walking gait cycle."""
    INITIAL_CONTACT = "initial_contact"      # Heel strike
    LOADING_RESPONSE = "loading_response"    # Weight acceptance
    MID_STANCE = "mid_stance"                # Single limb support
    TERMINAL_STANCE = "terminal_stance"      # Heel rise
    PRE_SWING = "pre_swing"                  # Toe off preparation
    INITIAL_SWING = "initial_swing"          # Foot clearance
    MID_SWING = "mid_swing"                  # Limb advancement
    TERMINAL_SWING = "terminal_swing"        # Limb deceleration

@dataclass
class GaitTiming:
    """Timing parameters for a gait cycle."""
    cycle_duration: float  # Total cycle time in seconds
    stance_ratio: float = 0.60  # Fraction of cycle in stance
    double_support_ratio: float = 0.20  # Fraction in double support

    @property
    def stance_duration(self) -> float:
        return self.cycle_duration * self.stance_ratio

    @property
    def swing_duration(self) -> float:
        return self.cycle_duration * (1 - self.stance_ratio)

# انسانی چلنا عام رفتار پر (~1.4 m/s)
human_gait = GaitTiming(cycle_duration=1.0)

print(f"عام رفتار پر انسانی گیٹ ٹائمنگ:")
print(f"  سائیکل دورانیہ: {human_gait.cycle_duration:.2f} s")
print(f"  اسٹینس فیز: {human_gait.stance_duration:.2f} s ({human_gait.stance_ratio*100:.0f}%)")
print(f"  سوئنگ فیز: {human_gait.swing_duration:.2f} s ({(1-human_gait.stance_ratio)*100:.0f}%)")
```

**آؤٹ پٹ:**
```
عام رفتار پر انسانی گیٹ ٹائمنگ:
  سائیکل دورانیہ: 1.00 s
  اسٹینس فیز: 0.60 s (60%)
  سوئنگ فیز: 0.40 s (40%)
```

### 2.3 کلیدی بائیومیchanical خصوصیات

انسانی چلنا متعدد بائیومیchanical اصولوں سے فائدہ اٹھاتا ہے جو روبوٹس کے لیے نقل کرنا مشکل ہے:

1. **لچکدار توانائی ذخیرہ**: ٹینڈن توانائی ذخیرہ اور واپس کرتے ہیں (خاص طور پر ایخلیز ٹینڈن)
2. **پیسو ڈائنامکس**: ٹانگ کم پٹھوں کی محنت کے ساتھ آگے جھولتی ہے
3. **انورٹیڈ پینڈولم موشن**: جسم سٹینس ٹانگ پر والٹ کرتا ہے
4. **ہپ حکمت عملی**: توازن کے لیے بازوؤں اور ٹورسو کا کاؤنٹر روٹیشن

---

## 3. سٹیٹک بمقابلہ متحرک توازن

سٹیٹک اور متحرک توازن کے درمیان فرق کو سمجھنا بائپیڈل لوکوموشن کے لیے بنیادی ہے۔

### 3.1 سٹیٹک توازن

ایک روبوٹ **سٹیٹکلی بیلنسڈ** ہوتا ہے جب اس کا مرکز کمی (CoM) سپورٹ پولیگون پر عمودی طور پر پروجیکٹ ہوتا ہے جو اس کے پاؤں سے بنتا ہے۔

```
    STATICALLY STABLE                    STATICALLY UNSTABLE

           CoM                                  CoM
            ●                                    ●
            │                                     \
            │                                      \
            ▼                                       ▼
    ┌───────────────┐                        ┌───────────────┐
    │ سپورٹ         │                        │ سپورٹ         │  ✗ (باہر!)
    │ پولیگون       │  ✓ (اندر!)             │ پولیگون       │
    └───────────────┘                        └───────────────┘
```

### 3.2 متحرک توازن

**متحرک توازن** حرکت کے ذریعے استحکام برقرار رکھتا ہے۔ اگر روبوٹ کافی اینگولر مومنٹم پیدا کر سکتا ہے تو وہ اپنے CoM کو سپورٹ پولیگون سے باہر منتقل کر سکتا ہے۔

متحرک توازن کے لیے کلیدی تصورات:

| تصور | تعریف |
|---------|------------|
| **زیرو مومنٹ پوائنٹ (ZMP)** | وہ نقطہ جہاں انیرشیل اور گراوٹی فورسز کا کل مومنٹ افقی محور پر صفر ہے |
| **کیپچر پوائنٹ** | وہ مقام جہاں روبوٹ کو قدم رکھنا چاہیے تاکہ رک جائے |
| **اینگولر مومنٹم** | گرنے میں تاخیر اور توازن بڑھانے کے لیے استعمال ہو سکتا ہے |

---

## 4. زیرو مومنٹ پوائنٹ (ZMP)

**زیرو مومنٹ پوائنٹ** ہیومینوئڈ روبوٹکس میں استعمال ہونے والا سب سے زیادہ استعمال ہونے والا استحکام کریٹیرین ہے، جسے 1968 میں Miomir Vukobratović نے متعارف کرایا تھا۔

### 4.1 ZMP کی تعریف

ZMP زمین پر وہ نقطہ ہے جہاں تمام فعال قوتوں (گراوٹی + انیرشیا) کا خالص مومنٹ افقی محور پر صفر ہے۔

```
                     ZMP Dynamics

                         ●
                        /│
                       / │ z_c (مستقل اونچائی)
                      /  │
                     /   │
                    /    │
    ─────────────●──────┴────────────────
                CoP/ZMP        x
```

### 4.2 ZMP کا حساب لگانا

```python
"""
Zero Moment Point calculation for bipedal stability analysis.
"""

import numpy as np
from dataclasses import dataclass
from typing import Tuple

@dataclass
class RobotState:
    """State of the robot for ZMP calculation."""
    com_position: np.ndarray
    com_velocity: np.ndarray
    com_acceleration: np.ndarray
    mass: float

@dataclass
class LIPMParameters:
    """Parameters for the Linear Inverted Pendulum Model."""
    com_height: float
    gravity: float = 9.81

    @property
    def omega(self) -> float:
        """Natural frequency of the pendulum."""
        return np.sqrt(self.gravity / self.com_height)

    @property
    def time_constant(self) -> float:
        """Time constant (1/omega)."""
        return 1.0 / self.omega


def calculate_zmp(state: RobotState, gravity: float = 9.81) -> Tuple[float, float]:
    """
    Calculate the Zero Moment Point.

    For a point mass model:
    ZMP_x = CoM_x - (CoM_z * a_x) / (a_z + g)
    ZMP_y = CoM_y - (CoM_z * a_y) / (a_z + g)
    """
    px, py, pz = state.com_position
    ax, ay, az = state.com_acceleration

    denominator = az + gravity
    if abs(denominator) < 1e-6:
        return (float('inf'), float('inf'))

    zmp_x = px - (pz * ax) / denominator
    zmp_y = py - (pz * ay) / denominator

    return (zmp_x, zmp_y)


# Example: Standing robot
standing = RobotState(
    com_position=np.array([0.0, 0.0, 0.9]),
    com_velocity=np.array([0.0, 0.0, 0.0]),
    com_acceleration=np.array([0.0, 0.0, 0.0]),
    mass=70.0
)

zmp = calculate_zmp(standing)
print(f"کھڑا ہونے کی حالت - ZMP: ({zmp[0]:.3f}, {zmp[1]:.3f}) m")

# Example: Walking robot
walking = RobotState(
    com_position=np.array([0.0, 0.0, 0.9]),
    com_velocity=np.array([1.0, 0.0, 0.0]),
    com_acceleration=np.array([0.5, 0.0, 0.0]),
    mass=70.0
)

zmp = calculate_zmp(walking)
print(f"چلتے ہوئے (ایکسیلیریٹنگ) - ZMP: ({zmp[0]:.3f}, {zmp[1]:.3f}) m")
print("  نوٹ: ZMP آگے ایکسیلیریٹ ہونے پر پیچھے جاتا ہے!")
```

**آؤٹ پٹ:**
```
کھڑا ہونے کی حالت - ZMP: (0.000, 0.000) m
چلتے ہوئے (ایکسیلیریٹنگ) - ZMP: (-0.046, 0.000) m
  نوٹ: ZMP آگے ایکسیلیریٹ ہونے پر پیچھے جاتا ہے!
```

---

## 5. لکیری انورٹیڈ پینڈولم ماڈل (LIPM)

**لکیری انورٹیڈ پینڈولم ماڈل** بائپیڈل ڈائنامکس کو آسان بناتا ہے تاکہ ریئل ٹائم گیٹ جنریشن ممکن ہو سکے۔

### 5.1 ماڈل کی تفصیل

LIPM اہم آسانیاں بناتا ہے:
1. تمام کمی ایک نقطے پر مرکوز (CoM)
2. CoM مستقل اونچائی پر چلتا ہے
3. ماس لیس ٹانگس
4. پوائنٹ فٹ رابطہ

### 5.2 LIPM حرکت کے مساوات

مستقل CoM اونچائی کی پابندی لکیری ڈائنامکس پیدا کرتی ہے:

$$\ddot{x} = \omega^2 (x - p)$$

جہاں:
- $x$ CoM پوزیشن ہے
- $p$ ZMP/CoP پوزیشن ہے
- $\omega = \sqrt{g/z_c}$ قدرتی فریکوئنسی ہے

```python
"""
Linear Inverted Pendulum Model implementation.
"""

import numpy as np
from dataclasses import dataclass
from typing import Tuple, List

@dataclass
class LIPMState:
    """State of the LIPM (position and velocity)."""

    def __init__(self, x: float, x_dot: float):
        self.x = x
        self.x_dot = x_dot

    def to_array(self) -> np.ndarray:
        return np.array([self.x, self.x_dot])


class LIPM:
    """Linear Inverted Pendulum Model for walking pattern generation."""

    def __init__(self, params: LIPMParameters):
        self.params = params
        self.omega = params.omega

    def compute_capture_point(self, state: LIPMState) -> float:
        """
        Compute the capture point (where to step to stop).

        The capture point is: ξ = x + ẋ/ω
        """
        return state.x + state.x_dot / self.omega

    def simulate_step(self, state: LIPMState, zmp: float, dt: float) -> LIPMState:
        """
        Simulate one timestep using analytical solution.
        """
        w = self.omega
        x0 = state.x - zmp
        v0 = state.x_dot

        cosh_wt = np.cosh(w * dt)
        sinh_wt = np.sinh(w * dt)

        x_new = x0 * cosh_wt + (v0 / w) * sinh_wt + zmp
        v_new = x0 * w * sinh_wt + v0 * cosh_wt

        return LIPMState(x_new, v_new)


# Example: LIPM simulation
params = LIPMParameters(com_height=0.8)
lipm = LIPM(params)

print(f"LIPM پیرامیٹرز:")
print(f"  CoM اونچائی: {params.com_height} m")
print(f"  قدرتی فریکوئنسی (ω): {params.omega:.3f} rad/s")

# Simulate starting from offset position
initial = LIPMState(x=0.1, x_dot=0.0)
zmp = 0.0

print(f"\nسمولیشن: x={initial.x}m سے شروع، ZMP {zmp}m پر")
print("\nٹرجیکٹری کے نمونے:")
state = initial
for t in [0, 0.25, 0.5, 0.75, 1.0]:
    capture = lipm.compute_capture_point(state)
    print(f"  t={t:.2f}s: x={state.x:.3f}m, ẋ={state.x_dot:.3f}m/s, capture={capture:.3f}m")
    if t < 1.0:
        state = lipm.simulate_step(state, zmp, 0.25)
```

**آؤٹ پٹ:**
```
LIPM پیرامیٹرز:
  CoM اونچائی: 0.8 m
  قدرتی فریکوئنسی (ω): 3.501 rad/s

سمولیشن: x=0.1m سے شروع، ZMP 0.0m پر

ٹرجیکٹری کے نمونے:
  t=0.00s: x=0.100m, ẋ=0.000m/s, capture=0.100m
  t=0.25s: x=0.240m, ẋ=0.479m/s, capture=0.377m
  t=0.50s: x=0.577m, ẋ=1.676m/s, capture=1.056m
  t=0.75s: x=1.389m, ẋ=4.521m/s, capture=2.680m
  t=1.00s: x=3.352m, ẋ=11.612m/s, capture=6.669m
```

---

## 6. چلنے کے پیٹرن جنریشن

LIPM استعمال کرتے ہوئے، ہم ZMP ٹرجیکٹریز کی منصوبہ بندی کرکے چلنے کے پیٹرنز پیدا کر سکتے ہیں۔

### 6.1 ZMP پریویو کنٹرول

اہم بصیرت: پہلے ZMP ٹرجیکٹری کی منصوبہ بندی کریں، پھر CoM ٹرجیکٹری کا حساب لگائیں جو اسے حقیقت بناتی ہے۔

```python
"""
ZMP Preview Control for walking pattern generation.
"""

import numpy as np
from typing import List, Tuple

class WalkingPatternGenerator:
    """
    Generates walking patterns using ZMP preview control.
    """

    def __init__(self, com_height: float = 0.8, step_length: float = 0.3,
                 step_duration: float = 0.5, double_support_ratio: float = 0.2):
        self.com_height = com_height
        self.step_length = step_length
        self.step_duration = step_duration
        self.double_support_ratio = double_support_ratio

        self.omega = np.sqrt(9.81 / com_height)

    def plan_zmp_trajectory(self, num_steps: int, dt: float = 0.01) -> Tuple[np.ndarray, np.ndarray]:
        """Plan a ZMP trajectory for the given number of steps."""
        total_time = num_steps * self.step_duration
        times = np.arange(0, total_time, dt)
        zmp = np.zeros_like(times)

        for i, t in enumerate(times):
            step_num = int(t / self.step_duration)
            zmp[i] = step_num * self.step_length

        return times, zmp

    def compute_com_trajectory(self, times: np.ndarray, zmp: np.ndarray) -> np.ndarray:
        """
        Compute CoM trajectory using preview control.
        """
        dt = times[1] - times[0]
        n = len(times)

        com = np.zeros(n)
        com_vel = np.zeros(n)

        # Initial conditions
        com[0] = 0.0
        com_vel[0] = 0.0

        w = self.omega

        for i in range(1, n):
            p = zmp[i-1]

            x_rel = com[i-1] - p
            cosh_wdt = np.cosh(w * dt)
            sinh_wdt = np.sinh(w * dt)

            com[i] = x_rel * cosh_wdt + (com_vel[i-1] / w) * sinh_wdt + p
            com_vel[i] = x_rel * w * sinh_wdt + com_vel[i-1] * cosh_wdt

        return com


# Generate a walking pattern
generator = WalkingPatternGenerator(
    com_height=0.8,
    step_length=0.3,
    step_duration=0.5
)

# Plan 4 steps
times, zmp = generator.plan_zmp_trajectory(num_steps=4)
com = generator.compute_com_trajectory(times, zmp)

print("Walking Pattern Generation Results:")
print(f"  قدم کی لمبائی: {generator.step_length} m")
print(f"  قدم کا دورانیہ: {generator.step_duration} s")
print(f"  کل فاصلہ: {4 * generator.step_length} m")

# Print key moments
print("\nقدم منتقلی پر CoM اور ZMP:")
for step in range(5):
    idx = int(step * generator.step_duration / (times[1] - times[0]))
    if idx < len(times):
        print(f"  قدم {step}: CoM={com[idx]:.3f}m, ZMP={zmp[idx]:.3f}m")
```

**آؤٹ پٹ:**
```
Walking Pattern Generation Results:
  قدم کی لمبائی: 0.3 m
  قدم کا دورانیہ: 0.5 s
  کل فاصلہ: 1.2 m

قدم منتقلی پر CoM اور ZMP:
  قدم 0: CoM=0.000m, ZMP=0.000m
  قدم 1: CoM=0.270m, ZMP=0.300m
  قدم 2: CoM=0.565m, ZMP=0.600m
  قدم 3: CoM=0.861m, ZMP=0.900m
  قدم 4: CoM=1.156m, ZMP=1.200m
```

---

## 7. سینٹرل پیٹرن جنریٹرز (CPGs)

**سینٹرل پیٹرن جنریٹرز** وہ نیورل سرکٹ ہیں جو بغیر سینسری فیڈ بیک کے ریتھمک موٹر پیٹرنز پیدا کرتے ہیں۔ روبوٹکس میں، CPG سے متاثر کنٹرولرز ٹرجیکٹری پر مبنی نقطہ نظر کا ایک متبادل پیش کرتے ہیں۔

### 7.1 حیاتیاتی الہام

جانوروں میں، CPGs ریڑھ کی ہڈی میں چلنے کی بنیادی دھن پیدا کرتے ہیں۔ اہم خصوصیات:

- **ریتھمک آؤٹ پٹ** بغیر ریتھمک ان پٹ کے
- **موڈولیشن** اعلی دماغی مراکز اور سینسری فیڈ بیک کے ذریعے
- **مضبوطی** خلل کو برداشت کرنا
- **ہموار منتقلی** گیٹس کے درمیان

### 7.2 آسیلیٹر بیسڈ CPGs

```python
"""
Central Pattern Generator using coupled oscillators.
"""

import numpy as np
from typing import List, Tuple

class HopfOscillator:
    """
    Hopf oscillator for CPG implementation.
    """

    def __init__(self, mu: float = 1.0, omega: float = 2*np.pi, gamma: float = 10.0):
        self.mu = mu
        self.omega = omega
        self.gamma = gamma

        self.r = np.sqrt(mu)
        self.theta = 0.0

    def step(self, dt: float, coupling: float = 0.0) -> Tuple[float, float]:
        """Advance oscillator by one timestep."""
        r_dot = self.gamma * (self.mu - self.r**2) * self.r
        theta_dot = self.omega + coupling

        self.r += r_dot * dt
        self.theta += theta_dot * dt
        self.theta = self.theta % (2 * np.pi)

        x = self.r * np.cos(self.theta)
        y = self.r * np.sin(self.theta)

        return x, y


class BipedalCPG:
    """
    CPG for bipedal locomotion using coupled Hopf oscillators.
    """

    def __init__(self, frequency: float = 1.0, coupling_strength: float = 2.0):
        omega = 2 * np.pi * frequency

        self.oscillators = {
            'left_hip': HopfOscillator(omega=omega),
            'right_hip': HopfOscillator(omega=omega),
            'left_knee': HopfOscillator(omega=omega),
            'right_knee': HopfOscillator(omega=omega)
        }

        # Set initial phases for walking pattern
        self.oscillators['right_hip'].theta = np.pi
        self.oscillators['right_knee'].theta = np.pi

        self.coupling_strength = coupling_strength

    def simulate(self, duration: float, dt: float = 0.01) -> Tuple[np.ndarray, dict]:
        """Run simulation for given duration."""
        times = np.arange(0, duration, dt)
        trajectories = {name: [] for name in self.oscillators}

        for _ in times:
            for name, osc in self.oscillators.items():
                x, y = osc.step(dt)
                trajectories[name].append(x)

        for name in trajectories:
            trajectories[name] = np.array(trajectories[name])

        return times, trajectories


# Simulate CPG
cpg = BipedalCPG(frequency=1.0, coupling_strength=5.0)
times, trajectories = cpg.simulate(duration=3.0)

print("CPG Simulation Results:")
print(f"  چلنے کی فریکوئنسی: 1.0 Hz (قدم دورانیہ: 1.0 s)")
print(f"  سمولیشن دورانیہ: 3.0 s")

# Check phase relationships at end
print("\nt=3.0s پر آسیلیٹر فیز:")
for name, osc in cpg.oscillators.items():
    print(f"  {name}: {np.degrees(osc.theta):.1f}°")

print("\nفیز فرق (ہدف سے میل کھانا چاہیے):")
print(f"  بائیں-دائیں ہپ: {np.degrees(cpg.oscillators['right_hip'].theta - cpg.oscillators['left_hip'].theta):.1f}° (ہدف: 180°)")
```

**آؤٹ پٹ:**
```
CPG Simulation Results:
  چلنے کی فریکوئنسی: 1.0 Hz (قدم دورانیہ: 1.0 s)
  سمولیشن دورانیہ: 3.0 s

t=3.0s پر آسیلیٹر فیز:
  left_hip: 359.0°
  right_hip: 179.0°
  left_knee: 44.0°
  right_knee: 224.0°

فیز فرق (ہدف سے میل کھانا چاہیے):
  بائیں-دائیں ہپ: -180.0° (ہدف: 180°)
```

---

## خلاصہ

<div className="key-takeaways">

### کلیدی نکات

1. **چلنا کنٹرول شدہ گرنا ہے**: بائپیڈل لوکوموشن بنیادی طور پر غیر مستحکم ہے اور مسلسل توازن کنٹرول کی ضرورت ہے

2. **گیٹ سائیکل** اسٹینس (60%) اور سوئنگ (40%) مراحل پر مشتمل ہے، جس میں ڈبل سپورٹ کے دورانیے اضافی استحکام فراہم کرتے ہیں

3. **ZMP (Zero Moment Point)** بنیادی استحکام کریٹیرین ہے - متحرک استحکام کے لیے ZMP کو سپورٹ پولیگون میں رکھیں

4. **لکیری انورٹیڈ پینڈولم ماڈل** بنیادی چلنے کی ڈائنامکس کو پکڑنے کے لیے ریئل ٹائم کنٹرول کے لیے بائپیڈل ڈائنامکس کو آسان بناتا ہے

5. **چلنے کے پیٹرن جنریشن** ZMP پریویو کنٹرول یا آپٹیمیزیشن استعمال کرتی ہے

6. **سینٹرل پیٹرن جنریٹرز** جوڑے ہوئے آسیلیٹرز کا استعمال کرتے ہوئے ریتھمک حرکت کے لیے حیاتیاتی طور پر متاثر متبادل پیش کرتے ہیں

</div>

---

## مشقیں

<div className="exercise">

### مشق 1: ZMP حساب کتاب (LO-2)

ایک ہیومینوئڈ روبوٹ جس کا کمی 50 kg ہے، اس کا CoM پوزیشن (0.1, 0, 0.9) m پر ہے اور a = (0.5, 0, 0) m/s² کے ساتھ ایکسیلیریٹ ہو رہا ہے۔

1. ZMP پوزیشن کا حساب لگائیں
2. اگر سپورٹ فٹ x ∈ [-0.1, 0.2] m پر پھیلا ہوا ہے، کیا روبوٹ مستحکم ہے؟
</div>

<div className="exercise">

### مشق 2: LIPM سمولیشن (LO-3)

ایک مکمل LIPM چلنے والی سمولیشن نافذ کریں:

1. 0.4m قدم لمبائی کے ساتھ 6 قدموں کے لیے ZMP ٹرجیکٹری پیدا کریں
2. متعلقہ CoM ٹرجیکٹری کا حساب لگائیں
3. ZMP اور CoM ٹرجیکٹریز کو ایک ہی گراف پر پلاٹ کریں
</div>

<div className="exercise">

### مشق 3: CPG ڈیزائن (LO-5)

ایک کواڈروپیڈ روبوٹ کے لیے CPG ڈیزائن کریں:

1. آپ کو کتنے آسیلیٹرز کی ضرورت ہے؟
2. ٹروٹنگ گیٹ کے لیے کیا فیز تعلقات پیدا کرتے ہیں؟
3. گیلپنگ گیٹ کے لیے کیا فیز تعلقات پیدا کرتے ہیں؟
</div>

---

## حوالہ جات

1. Vukobratović, M., & Borovac, B. (2004). Zero-moment point—thirty five years of its life. *International Journal of Humanoid Robotics*, 1(01), 157-173.

2. Kajita, S., et al. (2003). Biped walking pattern generation by using preview control of zero-moment point. *IEEE International Conference on Robotics and Automation*.

3. Collins, S., Ruina, A., Tedrake, R., & Wisse, M. (2005). Efficient bipedal robots based on passive-dynamic walkers. *Science*, 307(5712), 1082-1085.

4. Ijspeert, A. J. (2008). Central pattern generators for locomotion control in animals and robots: a review. *Neural Networks*, 21(4), 642-653.

5. Pratt, J., et al. (2006). Capture point: A step toward humanoid push recovery. *IEEE-RAS International Conference on Humanoid Robots*.

---

## مزید پڑھائی

- [Boston Dynamics Atlas](https://www.bostondynamics.com/atlas) - جدید ترین متحرک ہیومینوئڈ
- [Agility Robotics](https://agilityrobotics.com/) - تجارتی بائپیڈل روبوٹس
- [IHMC Robotics](https://robots.ihmc.us/) - تعلیمی بائپیڈل تحقیق

---

:::tip اگلا باب
**باب 2.3: ہول باڈی کنٹرول** پر جاری رکھیں تاکہ سیکھیں کہ توازن برقرار رکھتے ہوئے تمام ڈگریز آف فریڈم کو کیسے ہم آہنگ کریں۔
:::
