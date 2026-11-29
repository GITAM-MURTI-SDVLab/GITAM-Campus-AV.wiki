# Quickstart and Download

## 1. Install the Python SDK

```bash
git clone https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV.git
cd GITAM-Campus-AV
pip install -e "./python[download]"
```

## 2. Selective Download from Hugging Face (`SDVLab/GITAM-Campus-AV`)

You do **not** need to download all 48.11 GB at once. Filter by **category**, **session date**, **single drive**, and **format** (`extracted`, `ros2_mcap`, or `both`):

```bash
# Download only the odometry benchmark drives (Seq-G00 + Seq-G01) as extracted folders
# (automatically unpacks extracted.tar into extracted/)
gitam-campus-download \
  --repo SDVLab/GITAM-Campus-AV \
  --category odometry \
  --format extracted \
  --out ./data

# Download a single drive as a zstd-compressed ROS 2 MCAP bag
gitam-campus-download \
  --repo SDVLab/GITAM-Campus-AV \
  --drive-id 2026_01_14_drive_0001_sb_circles \
  --format ros2_mcap \
  --out ./data

# Download the calibration drive in both formats
gitam-campus-download \
  --repo SDVLab/GITAM-Campus-AV \
  --category calibration \
  --format both \
  --out ./data
```

## 3. Load Data in Python (NumPy / PyTorch Ready)

```python
from gitam_campus import GitamCampusDataset, evaluate_trajectory, load_se3_poses

ds = GitamCampusDataset("./data")
print("Categories:", ds.list_categories())
print("Odometry drives:", ds.list_drives(category="odometry"))

drive = ds.load_drive("2026_01_14_drive_0001_sb_circles", load_depth_raw=True)
sample = drive[0]
print("RGB:", sample.rgb.shape, sample.rgb.dtype)           # (480, 640, 3) uint8
print("Aligned Depth:", sample.depth.shape, sample.depth.dtype)  # (480, 640) uint16 (mm)
print("Raw Depth:", sample.depth_raw.shape)                 # (480, 640) uint16 (mm)
print("Velodyne:", sample.velodyne.shape)                   # (N, 4) float32 [x, y, z, intensity]
print("GT Pose (4x4 SE3):\n", sample.gt_pose)
```

## 4. Evaluate an Odometry Trajectory

```bash
# Rigid start-point alignment (no scaling; preserves true metric drift)
gitam-campus-eval \
  --est ./my_est_poses.txt \
  --gt ./data/2026_01_14/2026_01_14_drive_0001_sb_circles/extracted/ground_truth/poses_se3.txt \
  --mode start_point

# 6-DoF SE(3) rigid alignment (LiDAR / RGB-D / VIO) or 7-DoF Sim(3) (Monocular VO)
gitam-campus-eval --est ./my_est.txt --gt ./poses_se3.txt --mode se3
gitam-campus-eval --est ./my_est.txt --gt ./poses_se3.txt --mode sim3
```

## 5. Play Back in ROS 2 Jazzy

```bash
source /opt/ros/jazzy/setup.bash

# Inspect bag metadata
ros2 bag info ./data/2026_01_14/2026_01_14_drive_0001_sb_circles/ros2_mcap

# Launch playback (optionally pass rviz:=true)
ros2 launch ros2/launch/play_sequence.launch.py \
  bag_path:=$(pwd)/data/2026_01_14/2026_01_14_drive_0001_sb_circles/ros2_mcap \
  rviz:=true
```
