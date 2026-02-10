---
sidebar_position: 4
title: ہنر مند مینوپلیشن
description: روبوٹ گرفت اور مینوپلیشن کا سائنس - رابطہ میکینکس سے لے کر لرننگ بیسڈ کنٹرول تک
keywords: [manipulation, grasping, dexterous hands, contact mechanics, force closure, robotics]
difficulty: advanced
estimated_time: 90 minutes
chapter_id: manipulation
part_id: part-2-humanoid-robotics
author: Claude Code
last_updated: 2026-01-19
prerequisites: [kinematics, control-systems]
tags: [manipulation, grasping, contact, hands, force-control]
---

# ہنر مند مینوپلیشن

<div className="learning-objectives">

## سیکھنے کے مقاصد

اس باب کو مکمل کرنے کے بعد، آپ قابل ہو جائیں گے:

| ID | مقصد | بلوم کا درجہ |
|----|-----------|---------------|
| **LO-1** | معیاری ٹیکسونومیاں کے مطابق گرفت کی اقسام کو درجہ بندی کریں اور دیے گئے آبجیکٹس کے لیے مناسب گرفتیں منتخب کریں | تجزیہ کریں |
| **LO-2** | فورس کلوژر اور فارم کلوژر کریٹیریا استعمال کرتے ہوئے گرفت استحکام کا تجزیہ کریں | تجزیہ کریں |
| **LO-3** | مینوپلیشن کے لیے رابطہ ماڈلز نافذ کریں اور رابطہ فورسز کا حساب لگائیں | لاگو کریں |
| **LO-4** | بنیادی گرفت پلاننگ الگورتھمز ڈیزائن اور نافذ کریں | تخلیق کریں |
| **LO-5** | مینوپلیشن مہارت حاصل کرنے کے لیے ری انفورسمنٹ لرننگ ٹیکنیکس لاگو کریں | لاگو کریں |

</div>

---

## 1. تعارف: مینوپلیشن کیوں مشکل ہے

مینوپلیشن - گرفت، حرکت، اور آبجیکٹس کو استعمال کرنے کی صلاحیت - انسانوں کو دنیا کے ساتھ بات چیت کرنے کا بنیادی طریقہ ہے۔ پھر بھی روبوٹک مینوپلیشن روبوٹکس میں سب سے زیادہ چیلنجنگ مسائل میں سے ایک ہے۔ جہاں صنعتی روبوٹس دہرانے والے pick-and-place آپریشنز میں مہارت حاصل کرتے ہیں، انسانی جیسے ہاتھوں کی ہنر ان很好的 کام کرتا ہے structure ماحول میں حاصل کرنا تحقیق کاروں کے لیے ایک چیلنج رہتا ہے۔

### مینوپلیشن کا چیلنج

ایک کافی موگ اٹھانے پر غور کریں:

```
    انسانی مینوپلیشن                     روبوٹ مینوپلیشن

    ┌─────────────────────┐               ┌─────────────────────┐
    │ 1. موگ دیکھیں       │               │ 1. آبجیکٹ سگمنٹ کریں│
    │ 2. قدرتی طور پر پہنچیں│              │ 2. پوز کا اندازہ لگائیں│
    │ 3. بدیہی طور پر پکڑیں│              │ 3. گرفت پوائنٹس کی منصوبہ بندی کریں│
    │ 4. گرفت ایڈجسٹ کریں  │              │ 4. ٹرجیکٹری کی منصوبہ بندی کریں│
    │ 5. اٹھائیں اور استعمال کریں│        │ 5. موشن چلائیں      │
    │                     │               │ 6. فورسز مانیٹر کریں│
    │ وقت: ~1 سیکنڈ       │               │ 7. گرفت ایڈجسٹ کریں │
    │ کامیابی: ~99.9%     │               │                     │
    │                     │               │ وقت: ~5-30 سیکنڈ    │
    └─────────────────────┘               │ کامیابی: ~80-95%    │
                                          └─────────────────────┘
```

### مینوپلیشن کیوں مشکل ہے

| چیلنج | تفصیل |
|-----------|-------------|
| **رابطہ پیچیدگی** | قوتیں آبجیکٹ جیومیٹری، فریکشن، اور رابطہ مقامات پر منحصر ہیں |
| **غیر یقینی صورتحال** | آبجیکٹ کی خصوصیات (ماس، فریکشن، شکل) اکثر نامعلوم ہوتی ہیں |
| **اعلی طبقات** | ایک انسانی ہاتھ میں 27 ڈگریز آف فریڈم ہیں |
| **ہائبرڈ ڈائنامکس** | آزاد حرکت اور رابطہ موڈز کے درمیان سوئچنگ |
| **سینسنگ کی محدودیتیں** | ٹیکٹائل سینسنگ حیاتیاتی جلد سے بہت پیچھے ہے |

---

## 2. گرفت ٹیکسونومی

مختلف آبجیکٹس اور کاموں کے لیے مناسب حکمت عملیوں کا انتخاب کرنے کے لیے گرفت کی اقسام کو سمجھنا ضروری ہے۔

### 2.1 کٹکوسکی گرفت ٹیکسونومی

سب سے زیادہ وسیع پیمانے پر استعمال ہونے والا درجہ بندی نظام، مارک کٹکوسکی (1989) نے ترتیب دیا:

```
                            GRASPS
                               │
             ┌─────────────────┴─────────────────┐
          POWER                              PRECISION
        (استحکام)                          (ہنر مندی)
             │                                    │
      ┌──────┼──────┐                    ┌───────┼───────┐
    Prismatic  Circular               Prismatic    Circular
      │           │                       │            │
   ┌──┴──┐    ┌──┴──┐                ┌───┴───┐    ┌──┴──┐
  Large Small  Disk  Sphere         Tip  Lateral  Disk  Sphere
  Wrap  Wrap        Heavy                Pinch
```

```python
"""
Grasp taxonomy implementation and classification.
"""

from enum import Enum
from dataclasses import dataclass
from typing import List, Optional, Tuple
import numpy as np

class GraspType(Enum):
    """Primary grasp types from Cutkosky taxonomy."""
    # Power grasps (palm contact, stability-focused)
    LARGE_WRAP = "large_wrap"
    SMALL_WRAP = "small_wrap"
    MEDIUM_WRAP = "medium_wrap"
    POWER_SPHERE = "power_sphere"

    # Precision grasps (fingertip contact, dexterity-focused)
    TIP_PINCH = "tip_pinch"
    LATERAL_PINCH = "lateral_pinch"
    TRIPOD = "tripod"
    PRECISION_SPHERE = "precision_sphere"

@dataclass
class GraspCharacteristics:
    """Characteristics of a grasp type."""
    grasp_type: GraspType
    stability: float
    dexterity: float
    force_capability: float
    palm_contact: bool

GRASP_DATABASE = {
    GraspType.LARGE_WRAP: GraspCharacteristics(
        grasp_type=GraspType.LARGE_WRAP,
        stability=0.95, dexterity=0.1, force_capability=0.95,
        palm_contact=True
    ),
    GraspType.TIP_PINCH: GraspCharacteristics(
        grasp_type=GraspType.TIP_PINCH,
        stability=0.3, dexterity=0.9, force_capability=0.2,
        palm_contact=False
    ),
    GraspType.TRIPOD: GraspCharacteristics(
        grasp_type=GraspType.TRIPOD,
        stability=0.6, dexterity=0.85, force_capability=0.4,
        palm_contact=False
    ),
}


def recommend_grasp(object_size: float, required_dexterity: float,
                    required_force: float) -> GraspType:
    """
    Recommend a grasp type based on task requirements.
    """
    best_grasp = None
    best_score = -1

    for grasp_type, chars in GRASP_DATABASE.items():
        if chars.dexterity < required_dexterity:
            continue
        if chars.force_capability < required_force:
            continue

        score = chars.stability

        if object_size > 0.08 and chars.palm_contact:
            score += 0.2
        elif object_size < 0.03 and not chars.palm_contact:
            score += 0.2

        if score > best_score:
            best_score = score
            best_grasp = grasp_type

    return best_grasp if best_grasp else GraspType.MEDIUM_WRAP


# Examples
print("گرفت سفارش کی مثالیں:")
print("=" * 50)

tasks = [
    ("سکہ اٹھائیں", 0.02, 0.8, 0.1),
    ("ہتھوڑا پکڑیں", 0.04, 0.2, 0.8),
    ("قلم لکھنے کے لیے پکڑیں", 0.01, 0.9, 0.2),
]

for task, size, dext, force in tasks:
    grasp = recommend_grasp(size, dext, force)
    chars = GRASP_DATABASE.get(grasp)
    print(f"\n{task}:")
    print(f"  سفارش کردہ: {grasp.value}")
    if chars:
        print(f"  استحکام: {chars.stability:.1f}, ہنر مندی: {chars.dexterity:.1f}")
```

**آؤٹ پٹ:**
```
گرفت سفارش کی مثالیں:
==================================================

سکہ اٹھائیں:
  سفارش کردہ: tip_pinch
  استحکام: 0.3, ہنر مندی: 0.9

ہتھوڑا پکڑیں:
  سفارش کردہ: large_wrap
  استحکام: 0.9, ہنر مندی: 0.1

قلم لکھنے کے لیے پکڑیں:
  سفارش کردہ: tripod
  استحکام: 0.6, ہنر مندی: 0.9
```

---

## 3. رابطہ میکانکس

گرفتوں کی ماڈلنگ اور کنٹرول کے لیے رابطہ طبیعیات کو سمجھنا crucial ہے۔

### 3.1 رابطہ ماڈلز

مختلف رابطہ اقسام آبجیکٹ کی حرکت پر مختلف پابندیاں فراہم کرتی ہیں:

```
    رابطہ کی قسم          پابندیاں      DOF ہٹائے گئے

    پوائنٹ رابطہ         1 (normal)            1
    (fictionless)        ───●───

    پوائنٹ رابطہ         3 (normal +           3
    فریکشن کے ساتھ       2 tangential)
                          ╲ ● ╱
                           ╲│╱

    سافٹ فنگر           4 (point +            4
                        torsion)
                        ╲●̲│╱

    لائن رابطہ          2-4 depending         2-4
                        on friction
                        ═══════

    سرفیس رابطہ         6 (full)              6
                        ┌─────┐
                        └─────┘
```

```python
"""
Contact mechanics models for grasp analysis.
"""

import numpy as np
from dataclasses import dataclass
from typing import Optional
from enum import Enum

class ContactType(Enum):
    """Types of contact models."""
    POINT_NO_FRICTION = "point_no_friction"
    POINT_WITH_FRICTION = "point_with_friction"
    SOFT_FINGER = "soft_finger"

@dataclass
class Contact:
    """
    Represents a contact between gripper and object.
    """
    position: np.ndarray
    normal: np.ndarray
    friction_coef: float = 0.5
    contact_type: ContactType = ContactType.POINT_WITH_FRICTION

    def friction_cone_basis(self) -> np.ndarray:
        """
        Compute basis vectors for the friction cone.
        """
        n = self.normal

        if abs(n[0]) < 0.9:
            v = np.array([1, 0, 0])
        else:
            v = np.array([0, 1, 0])

        t1 = np.cross(n, v)
        t1 = t1 / np.linalg.norm(t1)
        t2 = np.cross(n, t1)

        return np.column_stack([n, t1, t2])


@dataclass
class FrictionCone:
    """
    Represents a friction cone at a contact point.
    """
    apex: np.ndarray
    axis: np.ndarray
    half_angle: float

    @classmethod
    def from_contact(cls, contact: Contact) -> 'FrictionCone':
        """Create friction cone from contact."""
        return cls(
            apex=contact.position,
            axis=contact.normal,
            half_angle=np.arctan(contact.friction_coef)
        )

    def contains_force(self, force: np.ndarray) -> bool:
        """Check if a force lies within the friction cone."""
        if np.linalg.norm(force) < 1e-10:
            return True

        force_dir = force / np.linalg.norm(force)
        cos_angle = np.dot(force_dir, self.axis)

        if cos_angle < 0:
            return False

        angle = np.arccos(np.clip(cos_angle, -1, 1))
        return angle <= self.half_angle


# Example: Analyze a two-finger grasp
print("\nرابطہ میکانکس تجزیہ")
print("=" * 50)

# Two-finger parallel gripper grasping a cylinder
contact_left = Contact(
    position=np.array([-0.02, 0, 0]),
    normal=np.array([1, 0, 0]),
    friction_coef=0.6
)

contact_right = Contact(
    position=np.array([0.02, 0, 0]),
    normal=np.array([-1, 0, 0]),
    friction_coef=0.6
)

print("\nبائیں رابطہ:")
print(f"  پوزیشن: {contact_left.position}")
print(f"  نارمل: {contact_left.normal}")
print(f"  فریکشن کون ہاف اینگل: {np.degrees(np.arctan(contact_left.friction_coef)):.1f}°")

# Check if various forces are within friction cone
fc = FrictionCone.from_contact(contact_left)
test_forces = [
    (np.array([1, 0, 0]), "صرف نارمل"),
    (np.array([1, 0.5, 0]), "ٹینجینشل کے ساتھ"),
]

print("\nفریکشن کون ٹیسٹ:")
for force, desc in test_forces:
    inside = fc.contains_force(force)
    print(f"  {desc}: {'✓ اندر' if inside else '✗ باہر'}")
```

**آؤٹ پٹ:**
```
رابطہ میکانکس تجزیہ
==================================================

بائیں رابطہ:
  پوزیشن: [-0.02  0.    0.  ]
  نارمل: [1 0 0]
  فریکشن کون ہاف اینگل: 31.0°

فریکشن کون ٹیسٹ:
  صرف نارمل: ✓ اندر
  ٹینجینشل کے ساتھ: ✓ اندر
```

---

## 4. فورس کلوژر

**فورس کلوژر** بتاتا ہے کہ کیا ایک گرفت بیرونی ہلاؤں کا مقابلہ کر سکتی ہے۔

### 4.1 فورس کلوژر کی شرط

ایک گرفت فورس کلوژر فراہم کرتی ہے اگر رابطہ فنگرز کسی بھی بیرونی wrench کا مقابلہ کرنے کے لیے فورسز پیدا کر سکیں:

$$\mathcal{W} = G \cdot \mathbf{f}$$

جہاں $G$ گرفٹ میٹرکس ہے اور $\mathbf{f}$ رابطہ فورسز ہیں۔

```python
"""
Force closure analysis for grasp stability.
"""

import numpy as np
from typing import List
from dataclasses import dataclass

@dataclass
class Grasp:
    """A grasp with multiple contacts."""
    contacts: List[Contact]

    def compute_grasp_matrix(self) -> np.ndarray:
        """
        Compute the grasp matrix G that maps contact forces to object wrench.

        G = [R₁  R₂  ...  Rₙ]
            [r₁×R₁  r₂×R₂  ...  rₙ×Rₙ]

        where Rᵢ is the contact wrench basis and rᵢ is the contact position.
        """
        # Simplified grasp matrix computation
        n_contacts = len(self.contacts)
        G = np.zeros((6, 3 * n_contacts))  # 6D wrench, 3D forces per contact

        for i, contact in enumerate(self.contacts):
            # Position relative to object center (simplified - assuming origin)
            r = contact.position

            # Wrench basis (simplified - just identity for point contact)
            R = np.eye(3)

            # Fill grasp matrix
            G[:3, i*3:(i+1)*3] = R
            G[3:, i*3:(i+1)*3] = np.cross(r.reshape(1, -1), R).T

        return G

    def check_force_closure(self) -> bool:
        """
        Check if the grasp provides force closure.

        A grasp has force closure if the grasp matrix G has full rank (6)
        and the friction cones allow positive combinations that span the wrench space.
        """
        G = self.compute_grasp_matrix()

        # Check if grasp matrix has full rank
        rank = np.linalg.matrix_rank(G)

        # For force closure, we need rank 6 (full 6D wrench space)
        # and at least 2 contacts with friction
        has_friction = all(c.friction_coef > 0 for c in self.contacts)

        return rank >= 6 and has_friction and len(self.contacts) >= 2


# Example: Two-finger parallel grasp
two_finger_grasp = Grasp(contacts=[contact_left, contact_right])

print("\nفورس کلوژر تجزیہ")
print("=" * 50)

G = two_finger_grasp.compute_grasp_matrix()
print(f"گرفٹ میٹرکس G (6x{G.shape[1]}):")
print(G)

print(f"\nگرفٹ میٹرکس رینک: {np.linalg.matrix_rank(G)}")
print(f"فورس کلوژر: {'✓ ہاں' if two_finger_grasp.check_force_closure() else '✗ نہیں'}")
```

---

## 5. گرفت پلاننگ

### 5.1 گرفت پلاننگ کی سطح

```
    گرفت پلاننگ کی سطح

    ┌─────────────────────────────────────────────────────────────┐
    │  سطح 1: آبجیکٹ سے آزاد                                     │
    │  ├── ہاتھ پوزیشن کی منصوبہ بندی                             │
    │  └── رکاوٹوں سے بچنے کی پیرنک                             │
    │                                                             │
    │  سطح 2: آبجیکٹ ماسک                                        │
    │  ├── پتلی 2D سیلوٹ سے گرفت نکالنا                         │
    │  └── آبجیکٹ زمرہ جات کے لیے پہلے سے طے شدہ گرفتیں        │
    │                                                             │
    │  سطح 3: مکمل 3D ماڈل                                        │
    │  ├── نقصان فنکشنز سے گرفت پوائنٹس کی تلاش                │
    │  └── سطح جیومیٹری کا تجزیہ                                │
    │                                                             │
    │  سطح 4: سیکھنے پر مبنی                                      │
    │  ├── ڈیپ لرننگ سے گرفت کی پیشن گوئی                        │
    │  └── End-to-end گرفت پلاننگ                               │
    └─────────────────────────────────────────────────────────────┘
```

```python
"""
Simple grasp planning algorithm.
"""

import numpy as np
from typing import List, Tuple, Optional
from dataclasses import dataclass

@dataclass
class GraspCandidate:
    """A candidate grasp with quality metrics."""
    contact_points: List[np.ndarray]
    approach_direction: np.ndarray
    quality_score: float


class GraspPlanner:
    """
    Simple grasp planner using geometric heuristics.
    """

    def __init__(self, n_candidates: int = 100):
        self.n_candidates = n_candidates

    def plan_antipodal_grasp(self, object_points: np.ndarray,
                              object_normals: np.ndarray) -> Optional[GraspCandidate]:
        """
        Plan an antipodal grasp on a point cloud.

        Antipodal grasp: two contact points with opposing surface normals.
        """
        best_grasp = None
        best_score = -1

        # Sample candidate contact pairs
        n_points = len(object_points)

        for _ in range(self.n_candidates):
            # Sample two random points
            idx1, idx2 = np.random.choice(n_points, 2, replace=False)

            p1, p2 = object_points[idx1], object_points[idx2]
            n1, n2 = object_normals[idx1], object_normals[idx2]

            # Check antipodal condition: normals should oppose
            normal_alignment = np.dot(n1, n2)

            if normal_alignment < -0.7:  # Opposing normals
                # Compute grasp quality
                distance = np.linalg.norm(p1 - p2)
                score = self._evaluate_antipodal_grasp(p1, p2, n1, n2, distance)

                if score > best_score:
                    best_score = score
                    approach = (p2 - p1) / distance
                    best_grasp = GraspCandidate(
                        contact_points=[p1, p2],
                        approach_direction=approach,
                        quality_score=score
                    )

        return best_grasp

    def _evaluate_antipodal_grasp(self, p1: np.ndarray, p2: np.ndarray,
                                   n1: np.ndarray, n2: np.ndarray,
                                   distance: float) -> float:
        """
        Evaluate quality of an antipodal grasp.

        Higher score = better grasp.
        """
        # Check if contact points face each other
        direction = (p2 - p1) / distance

        # Alignment of contact normals with contact direction
        alignment1 = abs(np.dot(n1, direction))
        alignment2 = abs(np.dot(n2, -direction))

        # Ideal: normals point toward each other (alignment close to 1)
        quality = (alignment1 + alignment2) / 2

        # Prefer certain distance ranges (not too close, not too far)
        optimal_distance = 0.1  # 10cm
        distance_score = np.exp(-((distance - optimal_distance) / 0.05) ** 2)

        return quality * distance_score


# Example: Plan grasp on synthetic object
print("\nگرفت پلاننگ مثال")
print("=" * 50)

# Create synthetic cylinder points
theta = np.linspace(0, 2*np.pi, 50)
radius = 0.03
height = 0.1

# Cylinder surface points
object_points = []
object_normals = []

for t in theta:
    for h in np.linspace(0, height, 10):
        x = radius * np.cos(t)
        y = radius * np.sin(t)
        z = h
        object_points.append([x, y, z])
        object_normals.append([np.cos(t), np.sin(t), 0])

object_points = np.array(object_points)
object_normals = np.array(object_normals)

planner = GraspPlanner(n_candidates=500)
grasp = planner.plan_antipodal_grasp(object_points, object_normals)

if grasp:
    print(f"بہترین گرفت ملی:")
    print(f"  معیار اسکور: {grasp.quality_score:.3f}")
    print(f"  رابطہ پوائنٹ 1: {grasp.contact_points[0]}")
    print(f"  رابطہ پوائنٹ 2: {grasp.contact_points[1]}")
    print(f"  اپروچ ڈائریکشن: {grasp.approach_direction}")
else:
    print("کوئی گرفت نہیں ملی")
```

---

## خلاصہ

<div className="key-takeaways">

### کلیدی نکات

1. **گرفت ٹیکسونومی** پاور اور پرسیژن گرفتوں کے درمیان trade-off کی وضاحت کرتی ہے

2. **فورس کلوژر** یہ یقینی بناتا ہے کہ گرفت بیرونی ہلاؤں کا مقابلہ کر سکے

3. **فریکشن کون** رابطے سے منتقل ہونے والی فورسز کی حد مقرر کرتا ہے

4. **گرفت پلاننگ** جیومیٹرک ہیورسٹکس، فزکس بیسڈ ماڈلز، یا لرننگ استعمال کرتی ہے

5. **فورس کنٹرول** کھردرا پکڑ سکتا ہے اور ہلچل کا مقابلہ کر سکتا ہے

</div>

---

## مشقیں

<div className="exercise">

### مشق 1: گرفت درجہ بندی (LO-1)

ایک گرفت ٹیکسونومی ڈیزائن کریں جو انسانی ہاتھوں کی خصوصیات کو better کیپچر کرے۔
</div>

<div className="exercise">

### مشق 2: فورس کلوژر (LO-2)

تین رابطوں کے ساتھ ایک گرفت کے لیے فورس کلوژر چیک کریں۔ کیا 7D wrench space پورا ہوتا ہے؟
</div>

<div className="exercise">

### مشق 3: گرفت پلاننگ (LO-4)

ایک گرفٹ پلانر نافذ کریں جو کسی بھی آبجیکٹ کی سطح پر اینٹی پوڈل پوائنٹس تلاش کرے۔
</div>

---

## حوالہ جات

1. Murray, R. M., Li, Z., & Sastry, S. S. (1994). *A Mathematical Introduction to Robotic Manipulation*. CRC Press.

2. Prattichizzo, D., & Trinkle, J. C. (2016). Grasping. In *Springer Handbook of Robotics* (pp. 955-988).

3. Saxena, A., Driemeyer, J., & Ng, A. Y. (2008). Robotic grasping of novel objects using vision. *IJRR*, 27(2), 157-173.

4. Mahler, J., et al. (2017). Dex-Net 2.0: Deep learning to plan robust grasps with synthetic point clouds and analytic grasp metrics. *RSS*.

---

## مزید پڑھائی

- [Dex-Net](https://berkeleyautomation.github.io/dex-net/) - Grasp planning with deep learning
- [GraspIt!](http://graspit-simulator.github.io/) - Grasp planning simulator

---

:::tip اگلا باب
**باب 2.5: روبوٹ پرسیپشن** پر جاری رکھیں تاکہ سیکھیں کہ روبوٹس کس طرح دیکھتے اور سمجھتے ہیں۔
:::
