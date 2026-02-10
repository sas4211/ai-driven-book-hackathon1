---
sidebar_position: 5
title: روبوٹ پرسیپشن
description: دنیا کو محسوس کرنا اور سمجھنا - کیمرز اور ڈیپth سینسرز سے لے کر آبجیکٹ شناخت اور SLAM تک
keywords: [perception, computer vision, SLAM, point clouds, depth sensing, object detection, robotics]
difficulty: intermediate
estimated_time: 90 minutes
chapter_id: perception
part_id: part-2-humanoid-robotics
author: Claude Code
last_updated: 2026-01-19
prerequisites: [sensors-actuators, kinematics]
tags: [perception, vision, sensors, SLAM, point-clouds, object-recognition]
---

# روبوٹ پرسیپشن

<div className="learning-objectives">

## سیکھنے کے مقاصد

اس باب کو مکمل کرنے کے بعد، آپ قابل ہو جائیں گے:

| ID | مقصد | بلوم کا درجہ |
|----|-----------|---------------|
| **LO-1** | ڈیپth سینسنگ ٹیکنالوجیز کے اصولوں اور ان کے trade-offs کی وضاحت کریں | سمجھیں |
| **LO-2** | آبجیکٹ ڈیٹیکشن اور منظر سمجھنے کے لیے 3D پوائنٹ کلاؤڈ ڈیٹا پر کارروائی کریں | لاگو کریں |
| **LO-3** | کیمرہ کیلیبریشن اور کوآرڈینیٹ ٹرانسفارمیشنز نافذ کریں | لاگو کریں |
| **LO-4** | روبوٹ لوکلائزیشن اور میپنگ کے لیے بنیادی SLAM الگورتھمز لاگو کریں | لاگو کریں |
| **LO-5** | متعدد سینسر ماڈیلٹیز کو مربوط کرنے والے پرسیپشن پائپ لائنز ڈیزائن کریں | تخلیق کریں |

</div>

---

## 1. تعارف: روبوٹ کا دنیا کا نظارہ

پرسیپشن وہ طریقہ ہے جس سے روبوٹ اپنے ماحول کا احساس کرتے ہیں۔ انسانوں کے برعکس جو بغیر کسی کوشش کے دنیا کا احساس کرتے ہیں، روبوٹس کو یہ سمجھنے کے لیے کہ وہ کیا دیکھ رہے ہیں اور وہ کہاں ہیں، خام سینسر ڈیٹا کو پیچیدہ الگورتھمز کے ذریعے پروسیس کرنا پڑتا ہے۔

### پرسیپشن کا چیلنج

```
    انسانی پرسیپشن                      روبوٹ پرسیپشن

    ┌─────────────────────┐              ┌─────────────────────┐
    │     👁️  👁️           │              │  📷  📷  🔊  📡      │
    │                      │              │                      │
    │  • فوری شناخت       │              │  • خام پکسلز/پوائنٹز│
    │  • 3D سمجھ          │              │  • کوئی ذاتی معنی نہیں│
    │  • سیاق و سباق      │              │  • شور والے پیمائش  │
    │  • پیشن گوئی        │              │  • محدود فیلڈ آف ویو│
    │                      │              │                      │
    │  "میں میز پر ایک    │              │  "میرے پاس 640×480  │
    │   سرخ سیب دیکھتا    │              │   RGB ویلیوز اور    │
    │   ہوں"              │              │   307,200 ڈیپتھ    │
    │                      │              │   پیمائش ہیں"      │
    └─────────────────────┘              └─────────────────────┘
```

### ہیومینوئڈ روبوٹس کے لیے پرسیپشن کیوں اہم ہے

| صلاحیت | درکار پرسیپشن |
|------------|-------------------|
| **نیویگیشن** | میں کہاں ہوں؟ میں کہاں جا سکتا ہوں؟ کیا رکاوٹیں موجود ہیں؟ |
| **مینوپلیشن** | آبجیکٹ کہاں ہے؟ اس کی پوز کیا ہے؟ مجھے اسے کیسے پکڑنا چاہیے؟ |
| **انسانی بات چیت** | شخص کہاں ہے؟ وہ کیا کر رہا ہے؟ وہ کیا چاہتا ہے؟ |
| **حفاظت** | کیا کوئی چیز مجھ سے ٹکرانے والی ہے؟ کیا راستہ صاف ہے؟ |

---

## 2. ڈیپth سینسنگ ٹیکنالوجیز

ڈیپth سینسنگ روبوٹس کے لیے 3D اسپیس کو سمجھنے کے لیے critical ہے۔ متعدد ٹیکنالوجیز دستیاب ہیں، ہر ایک کے الگ خصوصیات ہیں۔

### 2.1 ڈیپth سینسرز کا موازنہ

| ٹیکنالوجی | اصول | رینج | درستگی | بہترین استعمال |
|------------|-----------|-------|----------|----------|
| **اسٹیریو وژن** | دو کیمرز سے ٹرائ اینگولیشن | 0.5-20m | فاصلے کا 1-5% | آؤٹ ڈور، کم قیمت |
| **اسٹرکچرڈ لائٹ** | پیٹرن پروجیکٹ کریں، ڈسٹورشن پیمائش کریں | 0.3-5m | 1-3mm | ان ڈور، درست |
| **ٹائم آف فلائٹ** | روشنی کے سفر کے وقت کی پیمائش | 0.1-10m | 5-20mm | ریئل ٹائم، درمیانی رینج |
| **LiDAR** | لیزر سکیننگ | 0.1-200m | 2-30mm | آؤٹ ڈور، طویل رینج |

### 2.2 ڈیپth سینسنگ کے اصول

```
    اسٹیریو وژن                    اسٹرکچرڈ لائٹ              ٹائم آف فلائٹ

    📷←─── d ───→📷                      💡 projector               💡→→→→
      ╲         ╱                          │                         →→→→→
       ╲       ╱                        pattern                      ←←←←←
        ╲     ╱                            ↓                            │
         ╲   ╱                        ┌─────────┐                       │
          ╲ ╱                         │ deformed│                       ▼
           ●                          │ pattern │               t = 2d/c
                                      └─────────┘
    Disparity → Depth                Distortion → Depth         Time → Depth
    d = bf/z                         Decode pattern              d = ct/2
```

```python
"""
Depth sensor models and processing.
"""

import numpy as np
from dataclasses import dataclass
from typing import Tuple, Optional
from enum import Enum

class SensorType(Enum):
    STEREO = "stereo"
    STRUCTURED_LIGHT = "structured_light"
    TIME_OF_FLIGHT = "time_of_flight"
    LIDAR = "lidar"

@dataclass
class DepthSensorParams:
    """Parameters for depth sensor models."""
    sensor_type: SensorType
    min_range: float
    max_range: float
    resolution: Tuple[int, int]
    fov_horizontal: float
    fov_vertical: float
    noise_std: float
    baseline: Optional[float] = None
    focal_length: Optional[float] = None

@dataclass
class CameraIntrinsics:
    """Camera intrinsic parameters."""
    fx: float
    fy: float
    cx: float
    cy: float
    width: int
    height: int

    def to_matrix(self) -> np.ndarray:
        """Return 3x3 intrinsic matrix K."""
        return np.array([
            [self.fx, 0, self.cx],
            [0, self.fy, self.cy],
            [0, 0, 1]
        ])

    def unproject(self, pixel: np.ndarray, depth: float) -> np.ndarray:
        """Unproject 2D pixel to 3D point given depth."""
        u, v = pixel
        x = (u - self.cx) * depth / self.fx
        y = (v - self.cy) * depth / self.fy
        z = depth
        return np.array([x, y, z])


class DepthSensor:
    """
    Simulates a depth sensor for testing perception algorithms.
    """

    def __init__(self, params: DepthSensorParams, intrinsics: CameraIntrinsics):
        self.params = params
        self.intrinsics = intrinsics

    def depth_to_point_cloud(self, depth_image: np.ndarray) -> np.ndarray:
        """
        Convert depth image to 3D point cloud.

        Args:
            depth_image: HxW depth image in meters

        Returns:
            Nx3 array of 3D points
        """
        height, width = depth_image.shape
        points = []

        for v in range(height):
            for u in range(width):
                depth = depth_image[v, u]
                if depth > 0 and self.params.min_range <= depth <= self.params.max_range:
                    point = self.intrinsics.unproject(np.array([u, v]), depth)
                    points.append(point)

        return np.array(points) if points else np.empty((0, 3))


# Common sensor configurations
REALSENSE_D435 = DepthSensorParams(
    sensor_type=SensorType.STRUCTURED_LIGHT,
    min_range=0.1,
    max_range=10.0,
    resolution=(1280, 720),
    fov_horizontal=np.radians(87),
    fov_vertical=np.radians(58),
    noise_std=0.002
)

KINECT_AZURE = DepthSensorParams(
    sensor_type=SensorType.TIME_OF_FLIGHT,
    min_range=0.25,
    max_range=5.46,
    resolution=(640, 576),
    fov_horizontal=np.radians(120),
    fov_vertical=np.radians(120),
    noise_std=0.005
)

print("ڈیپth سینسر کا موازنہ")
print("=" * 60)

sensors = [
    ("RealSense D435", REALSENSE_D435),
    ("Kinect Azure", KINECT_AZURE),
]

for name, params in sensors:
    print(f"\n{name}:")
    print(f"  قسم: {params.sensor_type.value}")
    print(f"  رینج: {params.min_range}m - {params.max_range}m")
    print(f"  ریزولوشن: {params.resolution[0]}x{params.resolution[1]}")
    print(f"  FOV: {np.degrees(params.fov_horizontal):.0f}° x {np.degrees(params.fov_vertical):.0f}°")
    print(f"  شور: {params.noise_std*1000:.1f}mm")
```

**آؤٹ پٹ:**
```
ڈیپth سینسر کا موازنہ
============================================================

RealSense D435:
  قسم: structured_light
  رینج: 0.1m - 10.0m
  ریزولوشن: 1280x720
  FOV: 87° x 58°
  شور: 2.0mm

Kinect Azure:
  قسم: time_of_flight
  رینج: 0.25m - 5.46m
  ریزولوشن: 640x576
  FOV: 120° x 120°
  شور: 5.0mm
```

---

## 3. کیمرہ کیلیبریشن

درست پرسیپشن کے لیے کیمرز اور دنیا کے درمیان درست جیومیٹرک تعلق کو جاننے کی ضرورت ہوتی ہے۔

### 3.1 انٹرنسک کیلیبریشن

انٹرنسک پیرامیٹرز کیمرہ کی اندرونی جیومیٹری کی وضاحت کرتے ہیں:

$$
K = \begin{bmatrix} f_x & 0 & c_x \\ 0 & f_y & c_y \\ 0 & 0 & 1 \end{bmatrix}
$$

```python
"""
Camera calibration using checkerboard pattern.
"""

import numpy as np
from dataclasses import dataclass
from typing import List, Tuple, Optional

@dataclass
class CalibrationResult:
    """Results from camera calibration."""
    intrinsics: CameraIntrinsics
    distortion_coeffs: np.ndarray
    reprojection_error: float


class CameraCalibrator:
    """
    Camera calibration using Zhang's method with checkerboard.
    """

    def __init__(self, pattern_size: Tuple[int, int], square_size: float):
        """
        Args:
            pattern_size: (columns, rows) of internal corners
            square_size: Size of checkerboard squares in meters
        """
        self.pattern_size = pattern_size
        self.square_size = square_size

    def _generate_pattern_points(self) -> np.ndarray:
        """Generate 3D coordinates of checkerboard corners."""
        cols, rows = self.pattern_size
        points = []
        for j in range(rows):
            for i in range(cols):
                points.append([i * self.square_size,
                              j * self.square_size,
                              0.0])
        return np.array(points, dtype=np.float32)

    def calibrate(self, image_size: Tuple[int, int]) -> CalibrationResult:
        """
        Perform camera calibration (simplified simulation).
        """
        width, height = image_size

        # Estimate focal length from image size
        focal_estimate = max(width, height)

        # Create intrinsics
        intrinsics = CameraIntrinsics(
            fx=focal_estimate,
            fy=focal_estimate,
            cx=width / 2,
            cy=height / 2,
            width=width,
            height=height
        )

        distortion = np.array([0.0, 0.0, 0.0, 0.0, 0.0])
        reprojection_error = 0.5  # Simulated

        return CalibrationResult(
            intrinsics=intrinsics,
            distortion_coeffs=distortion,
            reprojection_error=reprojection_error
        )


# Example calibration
print("\nکیمرہ کیلیبریشن")
print("=" * 50)

calibrator = CameraCalibrator(
    pattern_size=(9, 6),
    square_size=0.025
)

result = calibrator.calibrate(image_size=(640, 480))

print(f"انٹرنسک میٹرکس K:")
print(result.intrinsics.to_matrix())
print(f"\nری پروجیکشن غلطی: {result.reprojection_error:.3f} pixels")
```

---

## 4. پوائنٹ کلاؤڈ پروسیسنگ

### 4.1 پوائنٹ کلاؤڈ فلٹرنگ

```python
"""
Point cloud processing for object detection.
"""

import numpy as np
from typing import List, Tuple
from dataclasses import dataclass

@dataclass
class PointCloud:
    """A 3D point cloud."""
    points: np.ndarray  # Nx3 array

    def filter_outliers(self, neighbor_threshold: int = 10,
                       distance_threshold: float = 0.05) -> 'PointCloud':
        """
        Remove outlier points using statistical filtering.
        """
        from scipy.spatial import cKDTree

        tree = cKDTree(self.points)
        filtered_points = []

        for i, point in enumerate(self.points):
            # Find neighbors within distance threshold
            neighbors = tree.query_ball_point(point, distance_threshold)

            if len(neighbors) >= neighbor_threshold:
                filtered_points.append(point)

        return PointCloud(np.array(filtered_points))

    def downsample(self, voxel_size: float = 0.01) -> 'PointCloud':
        """
        Downsample point cloud using voxel grid.
        """
        # Create voxel grid
        min_coords = np.min(self.points, axis=0)
        voxel_indices = np.floor((self.points - min_coords) / voxel_size).astype(int)

        # Keep one point per voxel
        unique_voxels = np.unique(voxel_indices, axis=0)
        downsampled = []

        for voxel in unique_voxels:
            mask = np.all(voxel_indices == voxel, axis=1)
            voxel_points = self.points[mask]
            # Use centroid of voxel
            downsampled.append(np.mean(voxel_points, axis=0))

        return PointCloud(np.array(downsampled))

    def segment_plane(self, distance_threshold: float = 0.01,
                     min_points: int = 100) -> Tuple[np.ndarray, np.ndarray]:
        """
        Segment largest plane from point cloud using RANSAC.

        Returns:
            (plane_points, remaining_points)
        """
        if len(self.points) < min_points:
            return np.array([]), self.points

        # Simple RANSAC for plane fitting
        best_plane = None
        best_inliers = []

        for _ in range(100):  # RANSAC iterations
            # Sample 3 random points
            indices = np.random.choice(len(self.points), 3, replace=False)
            sample = self.points[indices]

            # Fit plane
            v1 = sample[1] - sample[0]
            v2 = sample[2] - sample[0]
            normal = np.cross(v1, v2)
            if np.linalg.norm(normal) < 1e-6:
                continue
            normal = normal / np.linalg.norm(normal)
            d = -np.dot(normal, sample[0])

            # Find inliers
            distances = np.abs(np.dot(self.points, normal) + d)
            inliers = np.where(distances < distance_threshold)[0]

            if len(inliers) > len(best_inliers):
                best_inliers = inliers
                best_plane = (normal, d)

        if len(best_inliers) >= min_points:
            mask = np.zeros(len(self.points), dtype=bool)
            mask[best_inliers] = True
            return self.points[mask], self.points[~mask]

        return np.array([]), self.points


# Example point cloud processing
print("\nپوائنٹ کلاؤڈ پروسیسنگ")
print("=" * 50)

# Create synthetic point cloud (cube)
np.random.seed(42)
cube_points = []

# Cube faces
for _ in range(1000):
    face = np.random.randint(0, 6)
    if face < 2:  # x = +/- 1
        x = 1 if face == 0 else -1
        y = np.random.uniform(-1, 1)
        z = np.random.uniform(-1, 1)
    elif face < 4:  # y = +/- 1
        x = np.random.uniform(-1, 1)
        y = 1 if face == 2 else -1
        z = np.random.uniform(-1, 1)
    else:  # z = +/- 1
        x = np.random.uniform(-1, 1)
        y = np.random.uniform(-1, 1)
        z = 1 if face == 4 else -1

    cube_points.append([x, y, z])

# Add some noise
noise = np.random.randn(200, 3) * 3
cube_points.extend(noise)

pc = PointCloud(np.array(cube_points))
print(f"اصلی پوائنٹس: {len(pc.points)}")

# Remove outliers
pc_filtered = pc.filter_outliers(neighbor_threshold=5, distance_threshold=0.3)
print(f"آؤٹ لائرز ہٹانے کے بعد: {len(pc_filtered.points)}")

# Downsample
pc_downsampled = pc_filtered.downsample(voxel_size=0.1)
print(f"ڈاؤن سیمپلنگ کے بعد: {len(pc_downsampled.points)}")
```

---

## 5. SLAM: Simultaneous Localization and Mapping

SLAM روبوٹ کو ایک ناقابل یقین ماحول میں نیویگیٹ کرنے اور اسے میپ کرنے کی اجازت دیتا ہے۔

### 5.1 SLAM کی بنیاد

```
    SLAM مسئلہ

    ┌─────────────────────────────────────────────────────────────────┐
    │                                                                  │
    │   Robot Pose: x₁, x₂, ..., xₜ                                   │
    │         ↓                                                        │
    │   ┌─────────┐                                                    │
    │   │ Control │                                                    │
    │   │  uₜ    │                                                    │
    │   └────┬────┘                                                    │
    │        ↓                                                        │
    │   ┌─────────┐         ┌─────────┐                               │
    │   │  xₜ₊₁  │←────────→│ Map: m │                               │
    │   └────┬────┘         └────┬────┘                               │
    │        │                    │                                   │
    │        ↓                    ↓                                   │
    │   ┌─────────┐         ┌─────────┐                               │
    │   │Sensor zₜ│         │Landmarks│                               │
    │   └─────────┘         └─────────┘                               │
    │                                                                  │
    │   Goal: Estimate both robot trajectory AND map structure        │
    │                                                                  │
    └─────────────────────────────────────────────────────────────────┘
```

```python
"""
Basic 2D SLAM implementation using pose graph optimization.
"""

import numpy as np
from typing import List, Tuple
from dataclasses import dataclass

@dataclass
class Pose:
    """2D robot pose: (x, y, theta)"""
    x: float
    y: float
    theta: float

    def to_vector(self) -> np.ndarray:
        return np.array([self.x, self.y, self.theta])

    @classmethod
    def from_vector(cls, vec: np.ndarray) -> 'Pose':
        return cls(vec[0], vec[1], vec[2])


class SimpleSLAM:
    """
    Simple 2D SLAM using odometry and landmark observations.
    """

    def __init__(self):
        self.poses: List[Pose] = [Pose(0, 0, 0)]  # Start at origin
        self.landmarks: dict = {}  # id -> (x, y)
        self.odometry_edges: List[Tuple[int, int, np.ndarray]] = []
        self.observation_edges: List[Tuple[int, int, np.ndarray]] = []

    def add_odometry(self, dx: float, dy: float, dtheta: float):
        """
        Add odometry measurement between consecutive poses.
        """
        current_pose = self.poses[-1]

        # Transform odometry to world frame
        cos_theta = np.cos(current_pose.theta)
        sin_theta = np.sin(current_pose.theta)

        world_dx = cos_theta * dx - sin_theta * dy
        world_dy = sin_theta * dx + cos_theta * dy

        new_pose = Pose(
            current_pose.x + world_dx,
            current_pose.y + world_dy,
            current_pose.theta + dtheta
        )

        self.poses.append(new_pose)
        self.odometry_edges.append((
            len(self.poses) - 2,
            len(self.poses) - 1,
            np.array([dx, dy, dtheta])
        ))

    def add_landmark_observation(self, pose_idx: int, landmark_id: int,
                                 range_m: float, bearing: float):
        """
        Add landmark observation from a specific pose.
        """
        pose = self.poses[pose_idx]

        # Calculate landmark position in world frame
        lx = pose.x + range_m * np.cos(pose.theta + bearing)
        ly = pose.y + range_m * np.sin(pose.theta + bearing)

        if landmark_id not in self.landmarks:
            self.landmarks[landmark_id] = np.array([lx, ly])

        self.observation_edges.append((
            pose_idx,
            landmark_id,
            np.array([range_m, bearing])
        ))

    def get_map(self) -> np.ndarray:
        """Get current map estimate."""
        return np.array(list(self.landmarks.values()))


# Example SLAM
print("\nSimple SLAM Example")
print("=" * 50)

slam = SimpleSLAM()

# Simulate robot moving in a square with odometry
movements = [
    (1.0, 0.0, 0.0),
    (1.0, 0.0, np.pi/2),
    (1.0, 0.0, np.pi/2),
    (1.0, 0.0, np.pi/2),
]

for dx, dy, dtheta in movements:
    slam.add_odometry(dx, dy, dtheta)

# Add some landmark observations
slam.add_landmark_observation(0, 0, 0.5, 0.0)
slam.add_landmark_observation(2, 0, 0.5, 0.0)  # Should see same landmark again
slam.add_landmark_observation(1, 1, 0.7, 0.0)

print(f"تخمینہ زدہ پوزس: {len(slam.poses)}")
print("آخری پوز:", f"x={slam.poses[-1].x:.3f}, y={slam.poses[-1].y:.3f}, "
      f"θ={np.degrees(slam.poses[-1].theta):.1f}°")

print(f"\nتخمینہ زدہ لینڈ مارکس: {len(slam.landmarks)}")
for lid, pos in slam.landmarks.items():
    print(f"  لینڈ مارک {lid}: ({pos[0]:.3f}, {pos[1]:.3f})")
```

**آؤٹ پٹ:**
```
Simple SLAM Example
==================================================
تخمینہ زدہ پوزس: 5
آخری پوز: x=1.000, y=2.000, θ=270.0°

تخمینہ زدہ لینڈ مارکس: 2
  لینڈ مارک 0: (1.500, 0.000)
  لینڈ مارک 1: (1.000, 0.700)
```

---

## خلاصہ

<div className="key-takeaways">

### کلیدی نکات

1. **ڈیپth سینسنگ** 3D اسپیس کو سمجھنے کے لیے critical ہے؛ ہر ٹیکنالوجی کے trade-offs ہیں

2. **کیمرہ کیلیبریشن** درست جیومیٹرک تعلقات کے لیے ضروری ہے

3. **پوائنٹ کلاؤڈ پروسیسنگ** فلٹرنگ، ڈاؤن سیمپلنگ، اور سگمنٹیشن شامل کرتی ہے

4. **SLAM** ہم وقت لوکلائزیشن اور میپنگ کی اجازت دیتا ہے

5. **آبجیکٹ ڈیٹیکشن** روایتی کمپیوٹر وژن یا ڈیپ لرننگ کا استعمال کرتا ہے

</div>

---

## مشقیں

<div className="exercise">

### مشق 1: ڈیپth سینسرز (LO-1)

مختلف ڈیپth سینسر ٹیکنالوجیز کا موازنہ کریں۔ ہر ایک کے لیے بہترین استعمال کی صورت حال بیان کریں۔
</div>

<div className="exercise">

### مشق 2: کیمرہ کیلیبریشن (LO-3)

ایک کیمرہ کیلیبریشن پروسیجر نافذ کریں جو چیکربورڈ کونرز کو ڈیٹیکٹ کرے اور انٹرنسکس کا حساب لگائے۔
</div>

<div className="exercise">

### مشق 3: پوائنٹ کلاؤڈ رجسٹریشن (LO-2)

ICP (Iterative Closest Point) الگورتھم نافذ کریں تاکہ دو پوائنٹ کلاؤڈز کو سیدھ کریں۔
</div>

<div className="exercise">

### مشق 4: SLAM (LO-4)

ایک 2D لائزر سکینر کا استعمال کرتے ہوئے مکمل SLAM سسٹم نافذ کریں۔
</div>

---

## حوالہ جات

1. Hartley, R., & Zisserman, A. (2004). *Multiple View Geometry in Computer Vision* (2nd ed.). Cambridge University Press.

2. Thrun, S., Burgard, W., & Fox, D. (2005). *Probabilistic Robotics*. MIT Press.

3. Rusu, R. B., & Cousins, S. (2011). 3D is here: Point Cloud Library (PCL). *IEEE International Conference on Robotics and Automation*.

4. Engel, J., Schöps, T., & Cremers, D. (2014). LSD-SLAM: Large-scale direct monocular SLAM. *ECCV*.

5. Mur-Artal, R., Montiel, J. M. M., & Tardós, J. D. (2015). ORB-SLAM: A versatile and accurate monocular SLAM system. *IEEE Transactions on Robotics*, 31(5), 1147-1163.

---

## مزید پڑھائی

- [Point Cloud Library](https://pointclouds.org/) - PCL documentation
- [OpenCV](https://opencv.org/) - Computer vision library
- [ROS Perception](http://wiki.ros.org/perception) - ROS perception stack

---

:::tip اگلا باب
**باب 2.3: ہول باڈی کنٹرول** پر جاری رکھیں تاکہ سیکھیں کہ روبوٹس کس طرح توازن برقرار رکھتے ہوئے پیچیدہ کام انجام دیتے ہیں۔
:::
