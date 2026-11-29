# Contributing New Sessions and Categories

**`GITAM-Campus-AV`** is built to grow across future GITAM University MURTI-SDV Lab research cohorts (e.g., object detection, semantic segmentation, night driving, multi-agent navigation, and full target-calibrated sensor rigs).

## Step-by-Step Workflow

1. **Create a Date Session Calibration Folder:**
   ```text
   calibration/YYYY_MM_DD/
   ├── camera_intrinsics.yaml
   ├── extrinsics.yaml
   └── README.md
   ```
2. **Use Standardized Drive IDs:** `<YYYY_MM_DD>_drive_<NNNN>_<short_slug>` (e.g., `2026_08_20_drive_0001_campus_night`).
3. **Run Extraction, MCAP Repacking, Tar Packaging & Verification:**
   ```bash
   source /opt/ros/jazzy/setup.bash
   python3 -m gitam_campus.extract_drive --db3 <bag.db3> --out data_staging/YYYY_MM_DD/<drive_id>/extracted ...
   python3 -m gitam_campus.repack_mcap --db3 <bag.db3> --out data_staging/YYYY_MM_DD/<drive_id>/ros2_mcap
   tar -C data_staging/YYYY_MM_DD/<drive_id> -cf data_staging/YYYY_MM_DD/<drive_id>/extracted.tar extracted
   python3 -m gitam_campus.verify_dataset --root data_staging
   ```
4. **Update `manifest.json`:** Register the new drive with its `category` (`odometry`, `calibration`, `campus_raw`, `detection`, `segmentation`, `night`, etc.), `tasks`, `scene_tags`, and `rig_version`.
5. **Verify Locally & Publish:**
   - Test with `./c_api/build/gitam-campus-api list data_staging` and `python3 python/tests/test_sdk.py data_staging`.
   - Open a PR on [GITAM-MURTI-SDVLab/GITAM-Campus-AV](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV) and upload `extracted.tar` + `ros2_mcap/` to [SDVLab/GITAM-Campus-AV](https://huggingface.co/datasets/SDVLab/GITAM-Campus-AV).
