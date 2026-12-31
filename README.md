# SAL-MLO: Multi-LiDAR Odometry with Scene-Adaptive Keypoint Extraction and Learning-Assisted Hybrid Registration

Yuhang Xu<sup>1</sup>, Chi Chen<sup>1,*</sup>, Weitong Wu<sup>2</sup>, Bisheng Yang<sup>1</sup>, Shangzhe Sun<sup>1</sup>, and Tao Yan<sup>1</sup>

<sup>1</sup> Wuhan University · <sup>2</sup> Hohai University · <sup>*</sup> Corresponding author

**[Project Page](https://astronaunt.github.io/sal-mlo-page/)**

> **Release Status:** Selected core source modules, ROS launch configurations, and shared multi-platform parameter files for SAL-MLO are being organized for public release in this repository.

## Overview

**SAL-MLO** is a pure LiDAR-only multi-LiDAR odometry framework designed for heterogeneous sensor configurations across aerial, ground-vehicle, and handheld platforms under a single shared parameter setting:

1. **Temporal-Window Multi-LiDAR Synchronization:** Organizes asynchronous heterogeneous LiDAR streams into common discrete temporal windows without relying on a designated primary trigger stream, maintaining continuous pose estimation under partial-stream dropouts.
2. **Scene-Adaptive Keypoint Extraction:** Estimates scene openness online to adapt damped three-band range-wise voxel sampling, followed by dual-head score-guided voxel-wise keypoint selection.
3. **Learning-Assisted Hybrid Registration & Map Management:** Combines local eigenvalue-tested planar and point-to-point residuals with bounded score modulation while reusing the learned point scores to guide keypoint retention in the local map.

## Benchmark Summary (Single Shared Parameter Configuration)

Interactive per-sequence tables, diagnostic plots, and mapping videos across all 37 sequences are available on the **[SAL-MLO Project Page](https://astronaunt.github.io/sal-mlo-page/)**.

| Benchmark | Platform & Sensors | Sequences | Mean ATE (m) ↓ | Mean OA-AUC ↑ |
| :--- | :--- | :---: | :---: | :---: |
| **NTU VIRAL** | Aerial UAV · 2 × Ouster OS1-16 | 18 | **0.597** | **0.631** |
| **MCD** | ATV & Handheld · OS1-64 / OS1-128 + Livox Mid-70 | 18 | **1.364** | **0.915** |
| **Campus** | Ground cart · 2 × Livox Mid-360 (2.47 km indoor–outdoor–garage) | 1 | **1.567** | **0.890** |

## Datasets & Pretrained Scorer

- **NTU VIRAL:** [https://ntu-aris.github.io/ntu_viral_dataset/](https://ntu-aris.github.io/ntu_viral_dataset/)
- **Multi-Campus Dataset (MCD):** [https://mcdviral.github.io/](https://mcdviral.github.io/)
- **FeatureLIOM (frozen dual-head point scorer):** [https://github.com/scomup/FeatureLIOM](https://github.com/scomup/FeatureLIOM)

## Citation

```bibtex
@unpublished{xu2026salmlo,
  author = {Xu, Yuhang and Chen, Chi and Wu, Weitong and
            Yang, Bisheng and Sun, Shangzhe and Yan, Tao},
  title  = {{SAL-MLO}: Multi-{LiDAR} Odometry with
            Scene-Adaptive Keypoint Extraction and
            Learning-Assisted Hybrid Registration},
  year   = {2026},
  note   = {Manuscript submitted for publication},
  url    = {https://astronaunt.github.io/sal-mlo-page/}
}
```
