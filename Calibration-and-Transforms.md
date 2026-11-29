# Calibration and Transforms

## Calibration Transparency Notice
`GITAM-Campus-AV` is an ongoing university research dataset. **Camera intrinsics**, **RealSense internal `/tf_static`**, **GNSS dual-antenna lever-arm offsets**, and **LiDAR ground-plane/motion orientation** are verified and published under `calibration/`. **Full 6-DoF target-based cross-sensor extrinsics (`velodyne ↔ camera_link ↔ gnss_base_link`) remain intentionally open** so researchers can either evaluate single-sensor odometry/SLAM directly or perform their own custom calibration using the dedicated calibration drive (`2026_01_14_drive_0003_port_calib`).

---

## 1. Camera Intrinsics (Verified Across All 5 Drives)
- **Color (`640×480`, `plumb_bob`, `D = [0, 0, 0, 0, 0]`):** `fx = 606.2240`, `fy = 605.9651`, `cx = 313.1816`, `cy = 253.4065`
- **Raw Depth (`640×480`, `plumb_bob`, `D = [0, 0, 0, 0, 0]`):** `fx = 384.8531`, `fy = 384.8531`, `cx = 318.1461`, `cy = 238.6005`
- **Depth scale:** `0.001` meters per uint16 unit (millimeters).

See: [`calibration/2026_01_14/camera_intrinsics.yaml`](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/blob/main/calibration/2026_01_14/camera_intrinsics.yaml)

---

## 2. Rig v2 (`2026_01_14`) — Ground-Plane & Motion LiDAR Calibration
Derived from `2026_01_14_drive_0003_port_calib` (89.5 s, 42.3 m straight motion on flat campus road):
1. **2D Ground-Plane Fit (Roll & Pitch):** Planar fit to the flat road directly ahead of the buggy recovers sensor tilt.
2. **Straight-Motion Alignment (Yaw):** Comparing sequential scans during straight forward translation recovers the LiDAR-to-vehicle heading offset.

| LiDAR Ground-Plane Pitch/Roll Fit | Straight-Motion Yaw Alignment |
| :---: | :---: |
| ![LiDAR Ground Pitch Calibration](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/calib_lidar_ground_pitch.jpg) | ![Vehicle Direction Error Yaw](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/calib_lidar_yaw_motion.jpg) |

**Measured Orientation Offsets** ([`lidar_ground_motion_calib.yaml`](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/blob/main/calibration/2026_01_14/lidar_ground_motion_calib.yaml)):
- **Roll:** `-1.0674°` (`-0.01863 rad`)
- **Pitch:** `-14.2954°` (`-0.24950 rad`)
- **Yaw:** `-156.1835°` (`-2.72592 rad`)

### Dual-Antenna GNSS Origin YAMLs
Per-drive stationary origin files are stored in `calibration/2026_01_14/gnss_origins/` (`antenna_offset = [0.0, -0.775, 0.0]` m, initial geodetic `antenna_origin` & `baselink_origin`, initial quaternion & yaw averaged over 101 samples).

### Internal RealSense `/tf_static`
All 9 internal RealSense frames (`camera_link → camera_{depth,color,aligned_depth_to_color,gyro,accel}_optical_frame`) are saved in [`realsense_tf_static.yaml`](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/blob/main/calibration/2026_01_14/realsense_tf_static.yaml) and inside the ROS 2 MCAP bags.

---

## 3. Rig v1 (`2025_09_14`) — Approximate Legacy Reference
Legacy vehicle configuration transforms (`base_link → velodyne z = 1.97 m` and an earlier LiDAR-IMU extrinsic estimate) are archived separately in [`approximate_legacy_reference.yaml`](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/blob/main/calibration/2025_09_14/approximate_legacy_reference.yaml) and explicitly flagged as **unverified/approximate** — recalibration is recommended before tightly coupled fusion.
