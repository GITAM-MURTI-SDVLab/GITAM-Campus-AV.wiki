# Sensor Suite and Rig Configurations

All recordings in **`GITAM-Campus-AV`** were captured on the **GITAM University Bengaluru (MURTI-SDV Lab)** autonomous electric campus shuttle (Maini platform), running onboard sensor recording on an **NVIDIA Jetson Xavier NX** (6-core Carmel CPU, 384-core Volta GPU, 8 GB LPDDR4x RAM, Ubuntu 20.04 aarch64).

![GITAM Autonomous Campus Buggy](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/buggy_overview.jpg)

---

## Two Hardware Rig Generations (Session-Bound)

### Rig v1 — Session `2025_09_14` (`campus_raw`, Unlabeled Multi-Sensor)
- **Alternate Camera Mount:** Intel RealSense D435i mounted at a different vehicle location (not stacked on top of the roof Velodyne), offering an alternate campus viewpoint.
- **3D Roof LiDAR:** Velodyne VLP-16 (16-channel, ~10 Hz).
- **Front Bumper LiDARs:** Dual SICK laser scanners (`/frontLeft/cloud`, `/frontRight/cloud`, 15 Hz, 811 pts/scan).
- **Base Chassis IMU:** `/imu/data` (100 Hz, frame `imu_link`).
- **Vehicle CAN Kinematics:** `/vehicle_speed` (~9.7 Hz, m/s) and `/currentSteerAngle` (20 Hz, deg).
- **GNSS / TF:** Not recorded in this session (no `/gnss/*` or `/tf` topics).

### Rig v2 — Session `2026_01_14` (`odometry` & `calibration`, RTK-GNSS Ground Truth)
Primary rig for **Visual Odometry, Camera SLAM, LiDAR SLAM, and multi-sensor odometry benchmarking**:

| Roof Crossbar Overview | RealSense D435i atop Velodyne VLP-16 | Top View with CUAV C-RTK 2HP |
| :---: | :---: | :---: |
| ![Roof Crossbar](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/rig_v2_roof_crossbar.jpg) | ![RealSense + Velodyne](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/rig_v2_realsense_velodyne.jpg) | ![Top RTK](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/rig_v2_top_rtk.jpg) |

- **Co-Located Roof Mount:** Intel RealSense D435i sits directly atop the Velodyne VLP-16 on an aluminum roof crossbar.
- **Dual-Antenna RTK-GNSS:** CUAV C-RTK 2HP receiver mounted directly behind the RealSense on the Velodyne mount, with dual helical antennas at opposite ends of the crossbar (`antenna_offset = [0.0, -0.775, 0.0]` m). Provides centimeter-level global position (`/gnss/fix`), direct dual-antenna heading (`/gnss/heading`), local ENU odometry (`/gnss/odometry/base_link`), and `/tf`.

---

## Complete Verified Topic & Sensor Table

| Modality | ROS 2 Topic | Message Type | Verified Rate | Resolution / Fields | Frame ID | Sessions |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: |
| RGB Image | `/camera/color/image_raw` | `sensor_msgs/msg/Image` | **15.0 Hz** | `640×480` (`rgb8`) | `camera_color_optical_frame` | All |
| Aligned Depth | `/camera/aligned_depth_to_color/image_raw` | `sensor_msgs/msg/Image` | **15.0 Hz** | `640×480` (`16UC1`, mm) | `camera_color_optical_frame` | All |
| Raw Depth | `/camera/depth/image_rect_raw` | `sensor_msgs/msg/Image` | **15.0 Hz** | `640×480` (`16UC1`, mm) | `camera_depth_optical_frame` | All |
| Camera Info | `/camera/{color,depth,aligned_depth_to_color}/camera_info` | `sensor_msgs/msg/CameraInfo` | **15.0 Hz** | `plumb_bob`, `D=[0,0,0,0,0]` | Optical frames | All |
| Camera Accel | `/camera/accel/sample` | `sensor_msgs/msg/Imu` | ~101.3 Hz | 3-axis linear accel | `camera_accel_optical_frame` | All |
| Camera Gyro | `/camera/gyro/sample` | `sensor_msgs/msg/Imu` | ~200.2 Hz | 3-axis angular vel | `camera_gyro_optical_frame` | All |
| 3D LiDAR | `/velodyne_points` | `sensor_msgs/msg/PointCloud2` | ~9.9 Hz | ~21k–28k pts (`x,y,z,i,ring`) | `velodyne` | All |
| RTK-GNSS Fix | `/gnss/fix` | `sensor_msgs/msg/NavSatFix` | 10.0 Hz | Lat/Lon/Alt + 3×3 cov | `gnss_antenna` | `2026_01_14` |
| RTK Heading | `/gnss/heading` | `geometry_msgs/msg/QuaternionStamped` | 10.0 Hz | Dual-antenna attitude | `gnss_antenna` | `2026_01_14` |
| GNSS Odometry | `/gnss/odometry/base_link` | `nav_msgs/msg/Odometry` | 10.0 Hz | Local ENU pose | `gnss_origin → gnss_base_link` | `2026_01_14` |
| Dynamic / Static TF | `/tf`, `/tf_static` | `tf2_msgs/msg/TFMessage` | 20 Hz / latched | GNSS + D435i internal | `gnss_origin`, `camera_link` | `2026_01_14` |
| Base IMU | `/imu/data` | `sensor_msgs/msg/Imu` | 100.0 Hz | Orientation + gyro + accel | `imu_link` | `2025_09_14` |
| Front SICK LiDARs | `/frontLeft/cloud`, `/frontRight/cloud` | `sensor_msgs/msg/PointCloud2` | 15.0 Hz | 811 pts (`x,y,z,i`) | `front_{left,right}_cloud` | `2025_09_14` |
| Vehicle CAN | `/vehicle_speed`, `/currentSteerAngle` | `std_msgs/msg/Float64` | ~9.7 / 20.0 Hz | Speed (m/s) & Steer (deg) | — | `2025_09_14` |
