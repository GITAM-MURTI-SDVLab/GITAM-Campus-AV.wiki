# Dataset QA and Reference Benchmarks

## 1. Automated Integrity Audit (All 5 Unique Drives)

| Drive ID | Session | Category | Duration (s) | Total Raw Msgs | Non-Monotonic TS | Dropped Cam / LiDAR / GNSS | Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2025_09_14_drive_0001_campus_short` | `2025_09_14` | `campus_raw` | 42.122 | 24,237 | **0** | **0 / 0 / N/A** | PASS |
| `2025_09_14_drive_0002_campus_long` | `2025_09_14` | `campus_raw` | 780.515 | 449,554 | **0** | **0 / 0 / N/A** | PASS |
| `2026_01_14_drive_0001_sb_circles` | `2026_01_14` | `odometry` | 229.963 | 107,233 | **0** | **0 / 0 / 0** | PASS |
| `2026_01_14_drive_0002_main_gate_loop` | `2026_01_14` | `odometry` | 381.563 | 177,937 | **0** | **0 / 0 / 0** | PASS |
| `2026_01_14_drive_0003_port_calib` | `2026_01_14` | `calibration` | 89.534 | 41,756 | **0** | **0 / 0 / 0** | PASS |

## 2. RTK-GNSS Ground-Truth Precision (`2026_01_14`)

| Drive ID | GNSS Samples | Path Length (m) | Median σ_x (cm) | Median σ_y (cm) | Median σ_z (cm) | Max σ_xy (cm) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026_01_14_drive_0001_sb_circles` (`Seq-G00`) | 2,300 | 452.67 | **1.35** | **1.55** | 3.94 | 7.17 |
| `2026_01_14_drive_0002_main_gate_loop` (`Seq-G01`) | 3,815 | 819.26 | **0.94** | **1.29** | 3.43 | 10.99 |
| `2026_01_14_drive_0003_port_calib` | 896 | 42.26 | **1.94** | **2.61** | 8.45 | 7.26 |

![Verified RTK-GNSS Ground-Truth Trajectories](https://raw.githubusercontent.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV/main/docs/assets/gt_trajectories_2026_01_14.png)

## 3. Reference Monocular VO Benchmarks (NVIDIA Jetson Xavier NX)

Published in our companion IEEE DISCOVER paper across `Seq-G00` and `Seq-G01` under 7-DoF similarity alignment:

| Method | ATE (m) | RPE_T (m) | RPE_R (°) | t_rel (%) | r_rel (°/100m) | Drift (m) | FPS (Xavier NX) | RAM (MB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ORB-SLAM (Mono)** | **7.98** | **0.17** | 0.78 | 58.67 | 62.88 | **11.27** | 3.69 | 1,280 |
| **DPVO** | 38.60 | 0.18 | **0.55** | 43.07 | 43.51 | 35.47 | 1.84 | 2,653 |
| **Optical Flow VO** | 65.77 | 0.16 | 8.05 | **35.06** | **31.97** | 56.66 | 2.91 | **106** |
| **Feature-based VO** | 66.20 | 0.24 | 7.01 | 44.59 | 45.45 | 65.08 | 3.66 | 128 |
| **DF-VO** | *Failed* | — | — | — | — | — | — | — |

## 4. Citation

```bibtex
@inproceedings{kumar2026gitam_vo,
  title     = {Vision-Based Odometry: Comparative Analysis on Standard and Custom Datasets for Resource-Limited Vehicle Platforms},
  author    = {Kumar, N Sai Pranay and K S, Thippeswamy and Pagala, Prithvi Sekhar},
  booktitle = {IEEE DISCOVER},
  year      = {2026},
  note      = {GITAM-Campus-AV Dataset (MURTI-SDV Lab, GITAM University Bengaluru)}
}
```
