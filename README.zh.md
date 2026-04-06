# StabiEdge

**StabiEdge** 是一个面向**移动端电子稳像（EIS）**与端侧视频处理的开源工具集——融合 IMU 传感、经典计算机视觉几何，以及（可选的）轻量神经网络推理。

[English README](README.md)

---

## 这个项目做什么

手机相机会抖。StabiEdge 通过以下管线把抖动画面变成平稳视频：

```
  IMU（陀螺仪/加速度计）      视频帧
       │                         │
       ▼                         ▼
  姿态积分               特征检测
       │              (goodFeaturesToTrack / ORB)
       ▼                         │
  卡尔曼滤波                光流追踪
  平滑轨迹              (Lucas-Kanade)
       │                         │
       └──────── 融合 ───────────┘
                  │
                  ▼
          仿射补偿
        (warpAffine)
                  │
                  ▼
          稳像输出
```

项目按 **三个层次** 逐步实现：

1. **Python 参考管线** — 可读的原型，用于实验和产出对照基准。
2. **C++ 核心** — 面向性能的移植，目标为实时处理（720p >= 30 fps）。
3. **端侧扩展** — ONNX 导出、NCNN 量化推理、JNI/Android 集成示例。

各层独立；你可以只用 Python 原型，不碰 C++。

## 当前状态

| 里程碑 | 内容 | 状态 |
|--------|------|------|
| **M0** | 仓库基础与文档 | **当前** |
| **M1** | Python 参考管线（IMU、卡尔曼、光流、warp） | 即将开始 |
| **M2** | C++ 核心（CMake + OpenCV + Eigen） | 规划中 |
| **M3** | ML 与端侧集成（ONNX、NCNN、JNI） | 规划中 |

完整路线图见 [docs/ROADMAP.zh.md](docs/ROADMAP.zh.md)，含子步骤与完成标准。

## 快速开始

> **随 M1 落地。** Python 管线合入后，这里会提供环境搭建说明和一行命令稳像示例。

目标前置依赖：Python 3.10+、OpenCV、NumPy、matplotlib。环境管理推荐 Miniconda + uv。

## 仓库结构（目标）

```
docs/           设计说明、路线图与参考文献
python/         参考管线与工具脚本              (M1)
cpp/            性能向核心                      (M2)
examples/       最小示例与样例配置              (M1+)
```

## 涉及的关键技术

- **IMU 信号接入** — 陀螺仪/加速度计信号处理、姿态积分
- **卡尔曼滤波** — 从一维到三轴的噪声运动轨迹平滑
- **光流** — Lucas-Kanade 稀疏追踪、基于特征的帧间运动估计
- **仿射补偿** — 变换累计、轨迹平滑、`warpAffine` 及裁切/视场权衡
- **量化推理** — FP32 → FP16/INT8，实现移动端 SoC 上的实时神经网络稳像
- **JNI 桥接** — 从 Android Java/Kotlin 调用原生 C++ 稳像代码

## 文档

| 文档 | 说明 |
|------|------|
| [docs/ROADMAP.zh.md](docs/ROADMAP.zh.md) | 中文 — 里程碑、子步骤与完成标准 |
| [docs/ROADMAP.md](docs/ROADMAP.md) | English — milestones, sub-steps & exit criteria |

## 参与贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。在根目录加入 `LICENSE` 之前，也欢迎通过 Issue 讨论方向，避免重复劳动。

## 许可证

尚未选定；在首个可发布版本前会添加 `LICENSE` 文件。
