# StabiEdge

**StabiEdge** is an open-source toolkit for **mobile electronic image stabilization (EIS)** and on-device video processing — combining IMU sensing, classical computer-vision geometry, and (optionally) lightweight neural inference.

[中文说明](README.zh.md)

---

## What this project does

A phone camera shakes. StabiEdge turns that shaky footage into smooth video through a pipeline that looks roughly like this:

```
  IMU (gyro/accel)          Video frames
       │                         │
       ▼                         ▼
  Orientation integral     Feature detection
       │                   (goodFeaturesToTrack / ORB)
       ▼                         │
  Kalman-filtered            Optical flow
  smooth trajectory        (Lucas-Kanade)
       │                         │
       └──────── fuse ───────────┘
                  │
                  ▼
        Affine compensation
          (warpAffine)
                  │
                  ▼
          Stabilized output
```

The project walks through this pipeline in **three layers**:

1. **Python reference** — readable prototype for experimentation and golden outputs.
2. **C++ core** — performance-oriented port targeting real-time (>= 30 fps @ 720p).
3. **On-device extras** — ONNX export, NCNN quantized inference, JNI/Android integration sketches.

Each layer is independent; you can use just the Python prototype without touching C++.

## Status

| Milestone | Description | Status |
|-----------|-------------|--------|
| **M0** | Repository foundation & docs | **current** |
| **M1** | Python reference pipeline (IMU, Kalman, optical flow, warp) | up next |
| **M2** | C++ core (CMake + OpenCV + Eigen) | planned |
| **M3** | ML & on-device integration (ONNX, NCNN, JNI) | planned |

See the full [roadmap](docs/ROADMAP.md) for sub-steps and exit criteria.

## Quick start

> **Coming with M1.** Once the Python pipeline lands, this section will contain setup instructions and a one-liner to stabilize a sample video.

Prerequisites being targeted: Python 3.10+, OpenCV, NumPy, matplotlib. Environment management via Miniconda + uv.

## Repository layout (target)

```
docs/           Design notes, roadmap, and references
python/         Reference pipeline and tooling          (M1)
cpp/            Performance-oriented core               (M2)
examples/       Minimal demos and sample configs        (M1+)
```

## Key techniques involved

- **IMU ingest** — gyroscope/accelerometer signal processing, orientation integration
- **Kalman filtering** — 1-D to 3-axis smoothing of noisy motion trajectories
- **Optical flow** — Lucas-Kanade sparse tracking, feature-based inter-frame motion
- **Affine compensation** — accumulated transforms, trajectory smoothing, `warpAffine` with crop/FOV trade-offs
- **Quantized inference** — FP32 → FP16/INT8 for real-time neural stabilization on mobile SoCs
- **JNI bridge** — calling native C++ stabilization code from Android Java/Kotlin

## Documentation

| Document | Language |
|----------|----------|
| [docs/ROADMAP.md](docs/ROADMAP.md) | English — milestones, sub-steps & exit criteria |
| [docs/ROADMAP.zh.md](docs/ROADMAP.zh.md) | 中文 — 里程碑、子步骤与完成标准 |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and PRs are welcome once a `LICENSE` is added; until then, feel free to discuss direction in issues.

## License

License not yet chosen. A `LICENSE` file will be added before the first release-worthy tag.
