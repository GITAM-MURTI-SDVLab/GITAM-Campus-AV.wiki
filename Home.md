# GITAM-Campus-AV Wiki

Welcome to the official documentation wiki for **`GITAM-Campus-AV`** — a multi-sensor autonomous ground vehicle dataset collected at **GITAM University, Bengaluru (MURTI-SDV Lab)**.

![GITAM Autonomous Campus Buggy](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/buggy_overview.jpg)

---

## Quick Links
- **GitHub Repository (Code, C11 API, Python SDK, ROS 2):** https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV
- **Hugging Face Dataset (`48.11 GB`, Public):** https://huggingface.co/datasets/SDVLab/GITAM-Campus-AV
- **Code License:** MIT · **Dataset License:** CC-BY-4.0

---

## Dataset At a Glance (5 Verified Drives · 22,836 Frames)

Recordings are organized by **session date** (`2025_09_14/` and `2026_01_14/`), binding each session cleanly to its physical sensor rig, and tagged by **category** (`odometry`, `calibration`, `campus_raw`) for selective downloading and querying.

| Session | Drive ID | Category | Paper ID | Duration | Frames (15 Hz) | Ground Truth | Packed Size (`extracted.tar` + `ros2_mcap`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026_01_14` | `2026_01_14_drive_0001_sb_circles` | `odometry` | `Seq-G00` (Easy) | 230.0 s | 3,447 | RTK-GNSS (452.7 m, σ≈1.4 cm) | 7.46 GB |
| `2026_01_14` | `2026_01_14_drive_0002_main_gate_loop` | `odometry` | `Seq-G01` (Hard) | 381.6 s | 5,719 | RTK-GNSS (819.3 m, σ≈1.1 cm) | 11.88 GB |
| `2026_01_14` | `2026_01_14_drive_0003_port_calib` | `calibration` | — | 89.5 s | 1,341 | RTK-GNSS (42.3 m straight) | 2.95 GB |
| `2025_09_14` | `2025_09_14_drive_0001_campus_short` | `campus_raw` | — | 42.1 s | 631 | Unlabeled (CAN + SICK + Base IMU) | 1.31 GB |
| `2025_09_14` | `2025_09_14_drive_0002_campus_long` | `campus_raw` | — | 780.5 s | 11,698 | Unlabeled (CAN + SICK + Base IMU) | 24.51 GB |

![Verified RTK-GNSS Trajectories](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/gt_trajectories_2026_01_14.png)

---

## Multi-Sensor ROS 2 Bag Playback Preview

Synchronized RGB camera, depth map, and Velodyne VLP-16 3D LiDAR point-cloud playback recorded on the GITAM University campus:

[![RViz Multi-Sensor Capture: Camera, Depth & Velodyne VLP-16](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/assets/portfolio/rviz_multisensor_preview.webp)](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/releases/download/portfolio-media/ros_bag_gitam_full_1x.mp4)

- **Watch Full 1× HD Playback (105 s):** [ros_bag_gitam_full_1x.mp4](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/releases/download/portfolio-media/ros_bag_gitam_full_1x.mp4)
- **Fast 2× Preview Clip (53 s):** [ros_bag_gitam_timelapse.mp4](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/assets/portfolio/ros_bag_gitam_timelapse.mp4)

---

## Explore This Wiki
1. [[Quickstart and Download|Quickstart-and-Download]] — Download selectively from Hugging Face, run the Python SDK, or play ROS 2 MCAP bags.
2. [[Sensor Suite and Rig Configurations|Sensor-Suite-and-Rig-Configurations]] — Maini vehicle platform, Rig v1 vs. Rig v2 hardware photos, and verified topic rates.
3. [[Calibration and Transforms|Calibration-and-Transforms]] — Camera intrinsics, LiDAR ground-plane/motion calibration, dual-antenna GNSS origins, and open-calibration notes.
4. [[Data Formats and Coordinate Frames|Data-Formats-and-Coordinate-Frames]] — Extracted folder schema (`poses_se3.txt`, `poses_enu.txt`, `.bin` point clouds), ROS 2 MCAP layout, and trajectory alignment modes.
5. [[C11 Explorer and REST API|C11-Explorer-and-REST-API]] — Zero-ROS C11 CLI, HTTP JSON REST API, and built-in browser viewer (`gitam-campus-api`).
6. [[Dataset QA and Benchmarks|Dataset-QA-and-Benchmarks]] — Full timestamp/drop QA verification, RTK-GNSS accuracy stats, and reference VO benchmark results.
7. [[Contributing New Sessions|Contributing-New-Sessions]] — How GITAM University cohorts can add future sessions and task categories.
