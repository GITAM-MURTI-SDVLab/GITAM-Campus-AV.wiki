# C11 Explorer and REST API (`gitam-campus-api`)

**`gitam-campus-api`** is a zero-ROS-dependency **pure C11** binary (`c_api/`) that lets users inspect dataset folders, query topics, decode ROS 2 CDR telemetry, preview RGB/Depth frames, and export CSV/JSON slices from **extracted folders**, **zstd `.mcap` bags**, and **SQLite `.db3` bags**.

## Build (Linux, No ROS Required)

Requires only `gcc`/`clang`, `cmake`, `libsqlite3-dev`, and `libzstd-dev`:

```bash
cd c_api
cmake -B build && cmake --build build -j
```

## CLI Examples

```bash
# List all drives (filter by category or session date)
./build/gitam-campus-api list ../data
./build/gitam-campus-api list ../data --category odometry
./build/gitam-campus-api list ../data --session 2025_09_14

# Show available categories
./build/gitam-campus-api categories ../data

# Inspect topics and rates (source: auto, extracted, mcap, or db3)
./build/gitam-campus-api topics ../data/2026_01_14/2026_01_14_drive_0001_sb_circles --source mcap

# Export any topic slice directly from zstd MCAP or extracted folder to CSV or JSON
./build/gitam-campus-api export ../data/2026_01_14/2026_01_14_drive_0001_sb_circles \
  --topic /gnss/odometry/base_link --format csv --offset 0 --limit 500 --out odom.csv
```

## HTTP REST API & Built-In Browser Explorer

Start the embedded multithreaded C11 HTTP server:

```bash
./build/gitam-campus-api serve ../data --host 127.0.0.1 --port 8080
```

Open **http://127.0.0.1:8080** in your browser, or query the JSON/CSV/binary API directly:

| Endpoint | Description |
| :--- | :--- |
| `GET /` | Built-in single-page Dataset Explorer UI (category filter, topic browser, live RGB/Depth preview, CSV/JSON export) |
| `GET /api/health` | Service status |
| `GET /api/categories` | Available category tags and drive counts |
| `GET /api/sequences?category=&session=` | List drives with rig version, GNSS flag, and available formats |
| `GET /api/sequences/{drive_id}` | Single drive metadata and paths |
| `GET /api/sequences/{drive_id}/topics?source=auto\|extracted\|mcap\|db3` | Topic catalog, message types, counts, and frequencies |
| `GET /api/sequences/{drive_id}/messages?topic=...&offset=0&limit=50` | Paginated CDR-decoded JSON messages (`Imu`, `NavSatFix`, `Odometry`, `QuaternionStamped`, `CameraInfo`, `Image`, `PointCloud2`, `TFMessage`, `Float64`) |
| `GET /api/sequences/{drive_id}/export?topic=...&format=csv\|json&limit=1000` | Download topic slice as CSV or JSON |
| `GET /api/sequences/{drive_id}/frame/{index}?modality=rgb\|depth\|depth_raw\|velodyne` | Direct PNG image or binary `.bin` LiDAR scan download |
