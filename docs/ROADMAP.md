# Roadmap

Technical milestones and scope for StabiEdge. Ordering may shift with contributors and real-world use cases.

---

## Milestone M0 — Repository foundation *(current)*

- Project README, bilingual docs, and contribution guidelines.
- **Exit:** Clear scope statement; placeholders for future packages/layout.

---

## Milestone M1 — Python reference pipeline

**Scope:** End-to-end **classical EIS** path in Python—readable, testable, and producing golden outputs that later stages can verify against.

### M1.1 IMU signal processing

- Ingest real or recorded gyroscope / accelerometer streams (CSV, JSON, or vendor-specific dumps).
- Visualize raw angular-rate noise with matplotlib; annotate sampling rate and noise floor.
- Integrate gyroscope readings to recover per-frame orientation (Yaw / Pitch / Roll).

### M1.2 Motion modeling & filtering

- Implement a **Kalman filter** class (start with 1-D, extend to 3-axis) to smooth the raw orientation trajectory.
- Explore pinhole camera intrinsics to map angular motion to pixel displacement where applicable.
- Output: a **smooth target trajectory** alongside the noisy original, with overlay plots.

### M1.3 Visual feature tracking

- Detect features with `cv2.goodFeaturesToTrack` (or ORB / SIFT for comparison).
- Track inter-frame displacement via **Lucas-Kanade optical flow** (`cv2.calcOpticalFlowPyrLK`).
- Accumulate frame-to-frame affine transforms into a global motion trajectory.

### M1.4 Warp compensation & output

- Smooth the accumulated trajectory (reuse M1.2 filter or a separate moving-average pass).
- Apply inverse compensation with `cv2.warpAffine`; document the **crop ratio vs. FOV trade-off**.
- Produce a side-by-side stabilized vs. original video for visual inspection.

**Exit criteria:**

- A runnable script that takes a sample 720p video (bundled or downloadable) and outputs a stabilized result.
- README inside `python/` explaining how to reproduce.
- Known failure modes documented (low-light, textureless scenes, rolling shutter) with notes on why IMU fusion helps.

---

## Milestone M2 — C++ core

**Scope:** Performance-oriented re-implementation. The Python pipeline is convenient for experimentation but far from real-time on video; C++ targets **>= 30 fps on 720p** as a rough baseline.

### M2.1 Build system & OpenCV bootstrap

- CMake-based project; link OpenCV C++ and Eigen3.
- "Hello world": read a frame, convert color space, display — confirms toolchain works.

### M2.2 Algorithm port

- Re-implement Kalman filter using Eigen matrices.
- Port feature detection and Lucas-Kanade tracking via OpenCV C++ API.
- Port transform accumulation, trajectory smoothing, and `cv::warpAffine` compensation.
- Document `cv::Mat` deep-copy (`clone()`) vs. shallow-copy semantics to avoid subtle bugs.

### M2.3 Profiling & threading

- Instrument each pipeline stage with `std::chrono` high-resolution timers; report per-frame breakdown.
- Identify bottlenecks (typically feature extraction or optical flow).
- Optionally parallelize independent stages with `std::thread` / `std::async`.

**Exit criteria:**

- CLI tool that processes the same sample video used in M1.
- Parity check: output frames match the Python reference within a defined tolerance (e.g. PSNR >= 40 dB).
- Published per-frame timing table (Python vs. C++) on at least one hardware config.

---

## Milestone M3 — ML-adjacent & on-device integration

**Scope:** Optional learned components and mobile deployment paths. **Modular by design**—classical EIS from M1/M2 remains fully functional without anything in M3.

### M3.1 Model export & inspection

- Export a small PyTorch model (e.g. a lightweight deblur or stabilization-class net) to **ONNX**.
- Visualize with [Netron](https://github.com/lutzroeder/netron); document input/output tensor shapes and expected latency.

### M3.2 On-device inference with NCNN

- Cross-compile [NCNN](https://github.com/Tencent/ncnn) (ARM-native on Apple Silicon for development; Android target for deployment).
- Run the exported model through NCNN; benchmark FP32 vs. **FP16 / INT8 quantized** variants.
- Document quantization's impact on output quality and why it matters for real-time stabilization.

### M3.3 Android integration sketch

- Explain the **JNI boundary**: how a Java/Kotlin camera app loads a native `.so` containing C++ stabilization code.
- Provide a minimal JNI example or annotated pseudocode (full Android app is out of scope).

### M3.4 Hardware accelerator landscape

- Survey **public** documentation on mobile SoC accelerators: Qualcomm SNPE/QNN, MediaTek NeuroPilot, etc.
- Clarify roles: CPU vs. GPU vs. NPU vs. DSP vs. dedicated ISP/coprocessor for camera pipelines.
- No vendor-confidential material; cite only publicly available sources.

**Exit criteria:**

- Documented integration points with working code snippets where feasible.
- Quantization benchmark table (model size, latency, quality delta).
- No hard dependency on a single device, SoC, or proprietary SDK.

---

## References & inspiration

Techniques and prior work that inform this project's direction:

- Classical gyro-based EIS pipelines as implemented in mobile camera stacks.
- Feature-based stabilization: Lucas-Kanade optical flow, affine/homography models.
- Deep video stabilization — see CVPR / ICCV proceedings (e.g. *Deep Online Video Stabilization*, *DUT: Learning Video Stabilization by Simply Watching Unstable Videos*).
- Sensor fusion approaches combining IMU priors with visual tracking for robustness in low-texture / low-light conditions.

Specific references will be added to a `docs/REFERENCES.md` as the codebase grows.

---

## Out of scope (for now)

- Shipping a full consumer camera app.
- Vendor-confidential or unreleased hardware details.
- OIS (optical image stabilization) hardware design.

---

## How to influence the roadmap

Open an issue with your use case (platform, latency budget, sensor availability). Milestones will be adjusted if there is sustained interest in a specific integration path.
