# Autonomous Vehicle – Road Perception Prototype

 This repository documents the available Python perception modules for an autonomous vehicle prototype, combining classical computer vision and YOLOv5-based object detection.

**Status:** Archived engineering project / educational prototype. The uploaded modules are not a complete self-driving system. End-to-end execution and model accuracy have not been verified in this archive.

## Features

| Module | Function |
|---|---|
| `LaneDetection.py` | Lane detection, curvature estimation, visual overlays and left/right/straight direction indicators |
| `road_sign.py` | YOLOv5-based road sign detection using a dedicated checkpoint |
| `traffic_light.py` | Detection of green, red and yellow traffic lights, with optional CSV prediction output |
| `pathole_hump.py` | YOLOv5-based detection of potholes and road humps |

Checkpoint metadata contains 21 road-sign classes, three traffic-light classes and two road-hazard classes. The original pothole class spelling is `pathole`. These are configured labels, not measured detection performance.

## Processing architecture

```mermaid
flowchart TD
    A[Camera or recorded input] --> B[OpenCV lane processing]
    A --> C[YOLOv5 road sign detector]
    A --> D[YOLOv5 traffic light detector]
    A --> E[YOLOv5 road hazard detector]
    B --> F[Lane overlay and direction indicator]
    C --> G[Annotated detections]
    D --> G
    E --> G
```

The branches represent separate modules, not a verified simultaneous or integrated control pipeline.

### Lane processing

Camera undistortion → color and edge thresholding → perspective transformation → sliding-window lane fitting → curvature estimation → visualization and direction indicators.

### Object detection

Input loading → tensor preprocessing → model inference → non-maximum suppression → bounding boxes and confidence scores.

## Technology stack

- Python, OpenCV, NumPy
- YOLOv5, PyTorch, torchvision, Ultralytics
- Jupyter Notebook and supporting Python libraries

## Repository structure

```text
autonomous-vehicle/
├── README.md
├── .gitignore
├── LaneDetection.py
├── utlis.py
├── cal_pickle.p
├── road_sign.py
├── road_sign.pt
├── traffic_light.py
├── traffic_light.pt
├── pathole_hump.py
├── pathole_hump.pt
├── requirements.txt
├── train.py
├── val.py
├── export.py
└── tutorial.ipynb
```

Original filenames are preserved to avoid breaking imports and default checkpoint paths. `train.py`, `val.py`, `export.py` and `tutorial.ipynb` are Ultralytics framework/reference materials, not evidence that the project team authored YOLOv5 or completed a particular training run.

## Reproducing the project

The archive is incomplete as a standalone application. Recover the original YOLOv5 checkout (including `models/`, `utils/` and `data/`) and its compatible Python/dependency versions before attempting execution. The original YOLOv5 commit and exact dependency versions are not established. Use an isolated virtual environment. The supplied requirements are historical, with minimum version constraints rather than a reproducible lockfile.

After recovering a compatible environment, place the supplied project-specific detector scripts and trusted checkpoints in the YOLOv5 root. Example commands from that root (not runtime-tested):

```bash
python road_sign.py --weights road_sign.pt --source 0 --view-img
python traffic_light.py --weights traffic_light.pt --source 0 --view-img
python pathole_hump.py --weights pathole_hump.pt --source 0 --view-img
```

For lane detection, the default input is `project_video.mp4`, which is not included. Provide a suitable recorded test video with that name alongside the lane scripts, or configure the original `cameraFeed` and `cameraNo` variables for a camera. Run from the folder containing `cal_pickle.p`:

```bash
python LaneDetection.py
```

Known compatibility issues: `utlis.py` uses legacy NumPy aliases (`np.int`, `np.float`); `LaneDetection.py` uses `time.sleep` without an explicit `time` import and does not check frame-read success before processing. These need to be addressed and tested before claiming a runnable demo.

Only load trusted `.pt` and `.p` files: legacy PyTorch checkpoints and Python pickle data may execute code during deserialization. This archive is for offline educational demonstrations, not public-road deployment or safety-critical vehicle control.

## Missing project materials

- Original compatible YOLOv5 framework checkout and environment details
- Test video and demo photographs or recordings
- Training datasets, labels, custom dataset YAML files and evaluation metrics
- Arduino firmware, wiring details and integration code (if used in the hardware prototype)

No hardware control, fully autonomous navigation or measured accuracy is claimed from this archive.

## Credits and publication

This Autonomous Vehicle project was developed as part of the
final-year engineering curriculum at Siddaganga Institute of
Technology, Tumakuru.

- Contributor: Amogh Venkatesh Prasad K S
- Department: Computer Science and Engineering
- Project Type: Final-Year Major Project
- Academic Year: 2024–2025

This repository showcases the technical implementation and
development of the Autonomous Vehicle project.

This project uses [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5). Original framework notices are retained where present. The supplied training, validation and export scripts identify the upstream AGPL-3.0 license. Before making this repository public, verify the applicable upstream license requirements, include required license and attribution notices, confirm the origin and redistribution rights of all code, model weights and calibration data, and obtain any required project-team or institutional permissions. No new repository-wide license has been assigned in this draft.
