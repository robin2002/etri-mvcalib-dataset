# ETRI-MVCalib: Multi-Vehicle LiDAR-Camera Calibration Dataset

**ETRI Multi-Vehicle Calibration (ETRI-MVCalib)** is the first publicly available calibration dataset featuring multiple vehicle platforms with diverse sensor configurations, designed to advance research on vehicle-agnostic LiDAR-camera extrinsic calibration.

> **Note:** The full dataset will be publicly available upon acceptance of the associated paper.

---

## Overview

Existing LiDAR-camera calibration datasets (e.g., KITTI) are collected from a single vehicle platform, limiting the evaluation of calibration methods across diverse sensor geometries. ETRI-MVCalib addresses this gap by providing synchronized LiDAR-camera data from **three distinct vehicle platforms** with significantly different sensor mounting positions, orientations, and platform structures.

## Vehicle Platforms

| | IONIQ5 | APOLLO | EV9 |
|---|---|---|---|
| **Type** | Mid-size SUV | Large Autonomous Bus | Large SUV |
| **Camera** | 1920×1536 (raw) | 1920×1536 (raw) | 1920×1536 (raw) |
| **Rectified Resolution** | 1354×942 | 1301×1039 | 1352×955 |
| **LiDAR** | Hesai Pandar128E3X | Hesai OT128×2 + QT128×3 | Hesai OT128 |
| **Points/frame** | ~304K | ~575K | ~316K |
| **Sync** | Hardware, 10 Hz | Hardware, 10 Hz | Hardware, 10 Hz |

## Dataset Statistics

| Split | Vehicle | Frames | Coverage (km²) |
|---|---|---|---|
| Train | IONIQ5 | 10,000 | 51.2 |
| Train | APOLLO | 10,000 | 51.0 |
| Train | EV9 | 10,000 | 51.2 |
| Test | IONIQ5 | 2,000 | 51.3 |
| Test | APOLLO | 2,000 | 50.9 |
| Test | EV9 | 2,000 | 51.1 |
| **Total** | **3 vehicles** | **36,000** | — |

## Key Features

- **Multi-vehicle diversity:** Three distinct vehicle platforms (Hyundai IONIQ5, Woojin APOLLO bus, Kia EV9) spanning mid-size SUV, large bus, and large SUV categories
- **Diverse sensor geometries:** Different sensor mounting heights, orientations, and fields of view across platforms
- **Large-scale:** 36,000 frames (12,000 per vehicle: 10,000 train + 2,000 test)
- **GPS-based spatial sampling:** Farthest Point Sampling (FPS) in geographic space ensures maximum spatial diversity
- **Hardware synchronization:** All sensors synchronized at 10 Hz with GPS/INS positioning at 100 Hz
- **Diverse environments:** Urban streets, highways, intersections, and residential areas in the Daejeon and Sejong metropolitan areas, South Korea

## Data Format

Each frame includes:
- Rectified camera image
- LiDAR point cloud (PCD)
- Extrinsic calibration parameters (ground truth)
- Vehicle platform identifier

*Detailed data format documentation will be provided upon dataset release.*

## Collection Area

Data was collected in the **Daejeon and Sejong metropolitan areas, South Korea**, covering diverse driving environments as part of the Vehicle on-board Sensor System (VoSS) project at ETRI.

## Citation

If you use this dataset in your research, please cite:

```bibtex
@article{lee2026bevcalib,
  title={Towards Robust Multi-Vehicle LiDAR-Camera Calibration: A Vehicle-Aware BEV Approach},
  author={Lee, Dongjin},
  journal={IEEE Transactions on Intelligent Vehicles},
  year={2026}
}
```

## License

*License information will be provided upon dataset release.*

## Contact

- **Dongjin Lee** — Electronics and Telecommunications Research Institute (ETRI), Daejeon, South Korea
- Email: dongjin.lee@etri.re.kr
