# Data Formats and Coordinate Frames

Every drive in **`GITAM-Campus-AV`** is distributed in **two synchronized formats** under its session date (`2025_09_14/` or `2026_01_14/`):

## 1. Standard Extracted Folder (`extracted.tar` → `extracted/`)

```text
<drive_id>/extracted/
├── metadata.json                # Drive metadata, category tag, rig version, sensor counts
├── calib.txt                    # Standard 3x4 projection matrices (P0..P3) and 3x4 extrinsic matrix (Tr)
├── calib.yaml                   # Full intrinsics, distortion, and calibration references
├── times.txt                    # Relative camera timestamps in seconds from frame 0
├── timestamps_ns.csv            # Exact ROS epoch nanosecond timestamps per camera frame
├── image_rgb/                   # 000000.png ... (640x480 8-bit RGB PNG, 15 Hz)
├── image_depth/                 # 000000.png ... (640x480 16-bit PNG aligned depth in mm)
├── image_depth_raw/             # 000000.png ... (640x480 16-bit PNG native D435i depth in mm)
├── velodyne/                    # 000000.bin ... (float32 [x, y, z, intensity]) + timestamps_ns.csv
├── imu_camera/                  # accel.csv (101 Hz) & gyro.csv (200 Hz)
├── ground_truth/                # [2026_01_14 drives only]
│   ├── gnss_fix.csv             # Raw lat, lon, alt, status, diagonal covariance (10 Hz)
│   ├── gnss_heading.csv         # Dual-antenna quaternion & yaw_rad (10 Hz)
│   ├── gnss_odom_local.csv      # Local ENU pose & velocity (10 Hz)
│   ├── poses_se3.txt            # 12 floats/line: row-major 3x4 optical SE(3) pose synced to image_rgb
│   └── poses_enu.txt            # 8 floats/line: timestamp_s x y z qx qy qz qw (local ENU)
├── sick_lidar/                  # [2025_09_14 drives only] front_left/*.bin, front_right/*.bin + timestamps
├── imu_base/                    # [2025_09_14 drives only] imu_data.csv (100 Hz)
└── vehicle_can/                 # [2025_09_14 drives only] speed.csv (9.7 Hz), steer_angle.csv (20 Hz)
```

### Reading Binary Point Clouds (`*.bin`)
Each `.bin` file is a packed little-endian `float32` array of `[x, y, z, intensity]` (16 bytes/point):
```python
import numpy as np
pts = np.fromfile("velodyne/000000.bin", dtype=np.float32).reshape(-1, 4)
```

---

## 2. ROS 2 MCAP Bags (`ros2_mcap/`)
Each drive includes `metadata.yaml` + `ros2_mcap_0.mcap` compressed losslessly with `zstd` for native ROS 2 Jazzy playback (`ros2 bag play`).

---

## 3. Coordinate Frames & Trajectory Alignment Modes

| Frame / File | Convention | Axes |
| :--- | :--- | :--- |
| `camera_color_optical_frame` | Standard Optical | `+X` right, `+Y` down, `+Z` forward |
| `velodyne` | ROS REP-103 | `+X` forward, `+Y` left, `+Z` up |
| `gnss_origin` | Local ENU | `+X` East, `+Y` North, `+Z` Up |
| `poses_se3.txt` | Optical SE(3) (`3×4` row-major) | Origin at frame 0 (`+X` right, `+Y` down, `+Z` forward) |
| `poses_enu.txt` | Local ENU Quaternion | `timestamp_s x y z qx qy qz qw` |

### Supported Alignment Modes (`gitam_campus.alignment`)
1. **`start_point` (Rigid Origin-Only, Scale = 1.0):** Aligns strictly at frame 0 to remove initial heading offset without distorting metric scale or cumulative drift.
2. **`se3` (6-DoF Umeyama, Scale = 1.0):** Optimal global rigid $(\mathbf{R}, \mathbf{t})$ for metric odometry (LiDAR SLAM, RGB-D, VIO).
3. **`sim3` (7-DoF Umeyama, Scale Estimated):** Optimal global $(\mathbf{R}, \mathbf{t}, s)$ for monocular VO evaluation.
