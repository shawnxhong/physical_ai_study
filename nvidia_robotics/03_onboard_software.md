# NVIDIA 机器人专题 · 03 本体软件栈：从加速库到机器人运行时

> 整理日期：2026-12-17 ｜ 索引：[README.md](README.md)
> 版本号、日期大多来自 NVIDIA 官方文档、GitHub 和论坛的搜索摘要。原文都没有打开，release notes 里的细节可能有出入。

---

## 1. 分层图

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 应用和模型    GR00T N1.7 / GR00T 2 Turbo（VLA、世界动作模型）、SONIC（全身控制）、   │
│              Cosmos Reason 2 / Cosmos 3 Edge（VLM）、Alpamayo 2 Edge（导航）     │
├────────────────────────────────────────────────────────────────────────────┤
│ 机器人框架    Isaac ROS 5.x（ROS 2 加速包：cuVSLAM、nvblox、cuMotion、            │
│              FoundationPose……）          Isaac OS（实时运行时，2026-10 新出）     │
├────────────────────────────────────────────────────────────────────────────┤
│ 推理运行时    TensorRT、TensorRT Edge-LLM、vLLM / SGLang 镜像、Triton              │
├────────────────────────────────────────────────────────────────────────────┤
│ 中间件       Holoscan SDK（传感器到 GPU 的流水线）、Holoscan Sensor Bridge           │
├────────────────────────────────────────────────────────────────────────────┤
│ 系统         JetPack 7.x：Ubuntu 24.04、Linux 6.8（可选 PREEMPT_RT）、CUDA 13、     │
│              MIG / Green Context / MPS          Halos OS（安全版，可配 QNX）        │
├────────────────────────────────────────────────────────────────────────────┤
│ 硬件         Jetson Thor / Orin / IGX Thor                                        │
└────────────────────────────────────────────────────────────────────────────┘
```

NVIDIA 自己的划分〔官方〕：**Isaac ROS 提供 ROS 2 组件，Isaac OS 负责把感知、AI 和控制串起来的实时运行时，Halos OS 负责安全相关的系统功能**，三者互补，不互相替代。

---

## 2. 系统层：JetPack

| 版本 | 时间 | 要点 | 证据 |
|---|---|---|---|
| JetPack 7.0 | 2025-08 | 首个支持 Thor 的版本；Ubuntu 24.04、Linux 6.8、CUDA 13.0；**软件改为按 Arm 服务器标准（SBSA）构建**，和数据中心共用一套 CUDA；可选 PREEMPT_RT | 〔官方〕 |
| 7.1 | 2026-01 | 支持 T4000；加入 TensorRT Edge-LLM | 〔第三方〕 |
| **7.2** | 2026-06 | **Orin 全系并入 JetPack 7**；CUDA 13.2；**Thor 上开放 MIG（技术预览）**；单一安装镜像；官方 Yocto 支持 | 〔官方〕✔ |
| 7.2.1 | 2026-08 | 可以仿真 T3000 | 〔官方〕 |
| 7.2.2 | 约 2026-12 | 只在论坛帖和第三方指南里出现，没找到官方 release notes | 〔未证实〕 |

两个结构性变化：
1. **Jetson 和数据中心共用一套 CUDA。** 这让"在 DGX 上训练、在 Thor 上部署"的迁移成本更低，也让 NVIDIA 的锁定从训练端一路延伸到本体端。
2. **Orin 和 Thor 统一到一个版本**，开发者不用再维护两套系统。

---

## 3. 推理运行时

| 运行时 | 作用 | 2026 年的状态 | 证据 |
|---|---|---|---|
| TensorRT | 通用推理引擎；支持 FP8、NVFP4 | 10.16 | 〔官方〕 |
| **TensorRT Edge-LLM** | 面向车和机器人的 C++ 运行时，覆盖 LLM、VLM、语音和动作模型；支持 Jetson、DRIVE、DGX Spark | 0.11（2026-09）**加入实验性的 π0.5 支持**（PI 的 VLA） | 〔官方〕 |
| vLLM、SGLang | 跑通用大模型 | Jetson AI Lab 提供 Thor 和 Orin 镜像 | 〔官方〕 |

**Thor 上的实测数字**：

| 模型 | 数据 | 证据 |
|---|---|---|
| GR00T N1.7（30 亿参数 VLA） | TensorRT 下约 28 Hz（仓库说明）；混合 NVFP4 下 39.9 ms | 〔官方〕，两个数字口径不一 |
| GR00T 2 Turbo（20 亿参数世界动作模型） | 每次 124 ms，一次预测 1.6 秒的动作 | 〔官方〕 |
| Qwen3.6-27B，Edge-LLM，MLPerf Edge | 端到端 52 tok/s；首字延迟中位数 247 ms；比 llama.cpp 快 6.4 倍（量化格式不同） | 〔官方〕 |
| Qwen3-30B-A3B，vLLM | 单路 61 tok/s；8 路并发 226 tok/s | 〔第三方转引官方〕 |
| Cosmos 3 Edge，vLLM | Thor 57.6 tok/s；Orin 38.9 tok/s | 〔官方〕 |

含义：一颗 Thor 可以跑 30B 级的 MoE 大模型做对话和任务规划，同时跑一个 VLA。但同时跑四类模型（VLM、VLA、全身控制、感知）的整机数字，**NVIDIA 还没发布过**。

---

## 4. Isaac ROS：从 4.x 到 5.x

| 版本 | 时间 | ROS 2 | 变化 |
|---|---|---|---|
| 4.0 | 2025-11 | Jazzy | 支持 Thor |
| 4.1 / 4.2 | 2026-02 至 03 | Jazzy | Docker 变为可选；支持 DGX Spark；release notes 写明 Perceptor 和 Nova 包"还没针对 Thor 优化" |
| 4.4 | 2026-04 | Jazzy | isaac_manipulator 改名为 isaac_ros_manipulation |
| 4.5 | 2026-07 | Jazzy | **G1 真机上的 GR00T 端到端流程** |
| 4.6 | 2026-08 | Jazzy | 支持 Orin（JetPack 7.2）；cuMotion 1.1 |
| **5.0** | 2026-09（ROSCon 宣布） | **Lyrical** | **删除 NITROS，改用上游 ROS 2 的 `rosidl::Buffer` 加 CUDA 后端**；新增 apt 源；新增 `isaac_ros_gpu_partitioning`；新增 Agent Skills |
| 5.1 | 2026-11 | Lyrical | 以修复为主 |

来源：〔官方〕（4.2 和 5.0 的具体日期各有两种写法）。

**5.0 的意义**：
- NITROS 是 NVIDIA 自己的零拷贝传输层，用的是"只能用于 NVIDIA GPU"的专用许可。5.0 把它换成了上游 ROS 2 的通用接口，**接口是开放的，但只有 CUDA 后端是加速的**。
- 这是"标准开放、加速独占"的做法：降低开发者的抵触，又不放弃硬件锁定。
- 代价是迁移成本：直接调 NITROS 的代码要改源码；部分厂商包没跟上 Lyrical。
- 另外，ROS 2 Lyrical 的一级平台是 Ubuntu 26.04，而 Isaac ROS 5.0 跑在 24.04 上，用户可能要同时维护两个系统版本〔媒体〕。

---

## 5. Isaac OS：NVIDIA 第一次做"机器人运行时" ✔

### 5.1 是什么

| 项目 | 内容 |
|---|---|
| 发布 | 2026-10-21，GTC Berlin ✔ |
| 定位 | 基于 Holoscan 的开源运行时，把传感器、AI、控制和机器人硬件串起来，**从仿真到真机都保证确定性和实时性** ✔ |
| 做法 | 在系统层把 CPU 和 GPU 分区，叠加 PREEMPT_RT 和 CPU 隔离；GPU 侧用 Green Context；计算图是静态的，运行前整体校验；通过 ros2_bridge 对接 ROS 2 |
| 许可 | Apache 2.0，但仓库"目前不接受外部贡献"；商业支持走 NVIDIA AI Enterprise |
| 版本 | v0.11 Beta；**真机只支持随附的 G1 模型**；仿真 demo 只能在 x86 上跑；要求 Thor 和 JetPack 7.2.1 ✔ |
| 早期集成方 | ABB、KUKA、Sereact、NEURA、Humanoid、Hexagon，承诺在产品路线图里支持 ✔ |

### 5.2 实测数字（NVIDIA 官方，Thor 上，每种条件约一小时）✔

| 场景 | 不隔离 | Green Context 隔离 | 说明 |
|---|---|---|---|
| **全身控制（WBC），GR00T N1.7 以 5 Hz 同时跑在同一块 GPU 上** | p99.9 延迟 2.57 ms；抖动 3.00 ms | **p99.9 0.37 ms；抖动 0.23 ms**（约 7 倍和 13 倍改善） | GR00T 从图像到指令：中位数 120 ms，p99.9 140 ms；没有一次超出 20 ms（WBC）和 200 ms（GR00T）的预算 |
| GPU 逆运动学，1 kHz，1,024 个候选并行，GPU 重负载 | p99.99 6.60 ms；迟到指令 310 万次 | **p99.99 0.27 ms；迟到 0 次** | |
| CPU 逆运动学，1 kHz，隔离的 PREEMPT_RT 核 | — | **p99.99 小于 19 µs**，加不加 CPU 压力测试都一样；迟到 0 次 | |

**局限**（NVIDIA 自己写明的）：先测"不隔离"、后测"隔离"，各只做了一次，没有重复试验；SM 的划分比例要手动设。

### 5.3 我的判断

- **这是"大小脑同芯"的第一份官方实测。** 结论是：50 Hz 级的神经网络全身控制，可以和 VLA 在同一块 GPU 上共存，尾部延迟在亚毫秒级。
- **离 1 kHz 级的硬实时还有距离。** GPU 侧的 0.27–0.37 ms 对 1 kHz（1 ms 周期）来说已经占了三分之一；真正能做到 µs 级的仍是隔离的 CPU 核。这和 [soc_realtime_fusion/05](../soc_realtime_fusion/05_fusion.md) 的判断一致：神经网络小脑上 GPU，经典的高频环留在 CPU 或 MCU。
- **战略含义更大。** Isaac OS 加 Halos OS 加 Isaac ROS 等于一套"机器人操作系统"。NVIDIA 正在从"卖加速库"走向"卖运行时"，往上层小脑这一层伸手。这会和整机厂的自研中间件、ROS 2 生态的其他玩家形成竞争。
- **要看的信号**：有没有整机厂在量产机型上用 Isaac OS（而不是"承诺支持"）；v1.0 什么时候出；支持的机型从 G1 扩到多少。

---

## 6. Halos OS 与安全软件

| 项目 | 内容 | 状态 | 证据 |
|---|---|---|---|
| Halos for Robotics 的组成 | IGX Thor（含功能安全岛）、Holoscan Sensor Bridge、Halos OS、"由外向内"安全蓝图、"由内向外"安全、ANAB 认可的 AI 系统检测实验室 | 2026-06-22 发布 | 〔官方〕 |
| Halos OS | Halos Core 有两种配置：**纯 Linux**，或 **Linux 加 QNX OS for Safety 8.0**；另有安全扩展包。延续了 DriveOS 的安全工作，面向 IEC 61508 和 ISO 13849 | 发布时 TÜV 莱茵只在做"认证就绪性检查" | 〔官方〕 |
| IGX Thor SoC | IEC 61508 认证 | **已认证**（12-01），SIL 等级没披露，只覆盖芯片 | ✔ |
| Halos OS 是否已认证 | 产品页写"safety-certified OS foundation"，但没写依据哪个标准、哪家机构 | **按"按认证要求设计"理解** | 〔官方〕，存疑 |
| Jetson AGX Thor、Isaac OS、Isaac ROS | 没有功能安全认证 | — | 推断 |

---

## 7. GR00T 的部署工具链

| 工具 | 内容 | 证据 |
|---|---|---|
| Isaac-GR00T 仓库（N1.7） | 整条管线导出 ONNX 和 TensorRT；Thor、Orin 要求 JetPack 7.2；全身控制通过 `UNITREE_G1_SONIC` 接 SONIC 解码器 | 〔官方〕 |
| GR00T-WholeBodyControl（NVlabs） | 用 C++ 和 TensorRT 部署 SONIC；2026-05 发布 G1 上"遥操作采数 → 微调 N1.7 → 部署"的完整流程 | 〔官方〕 |
| 两机参考流程 | Thor 负责控制、感知和 GR00T 推理；RTX 工作站跑 Isaac Sim | 〔官方〕，约 2026-12 的博客，没拿到链接 |
| Jetson AI Lab | 收录 Cosmos Reason 2、Cosmos 3 Edge、GR00T N1.7 的上机教程 | 〔官方〕 |

---

## 8. 开放、专有和锁定点

| 组件 | 许可 | 能不能离开 NVIDIA 硬件 |
|---|---|---|
| CUDA、TensorRT、Jetson 驱动 | 专有 | 不能 |
| Isaac ROS（大部分仓库） | Apache 2.0 | 节点接口兼容 ROS 2，但加速只在 CUDA 上 |
| NITROS（已在 5.0 移除）、isaac_ros_common | **只能用于装有 NVIDIA GPU 的系统**，不得修改和再分发 | 不能 |
| cuMotion、cuVSLAM、cuAprilTags | 5.0 起以**预编译 SDK** 分发 | 不能 |
| Isaac OS | Apache 2.0 | 官方说"与硬件无关"，但依赖 Holoscan、Green Context，目前只在 Thor 上验证 |
| Holoscan SDK、TensorRT Edge-LLM | 代码公开，许可没核实 | 只支持 NVIDIA 平台 |
| GR00T 权重 | N1.7 可商用；GR00T 2 许可未公布 | **权重可以移植**（有人把 N1.7 移植到 Tenstorrent），但官方加速路径只在 NVIDIA 上 |
| Halos、IGX | 专有，加认证 | 不能 |

**锁定的层次**（我的判断）：
1. **最硬**：安全认证（Halos、IGX）。一旦整机的安全论证建立在 IGX 上，换芯片要重新认证。
2. **很硬**：TensorRT 部署路径、预编译的 cuMotion / cuVSLAM、CUDA 统一架构。
3. **中等**：Isaac ROS、Isaac OS。接口开放，但性能只在 NVIDIA 上。
4. **软**：模型权重。可以拿走，在别的芯片上重新优化。

---

## 9. 真实使用证据

| 公司 | 用了什么 | 证据强度 |
|---|---|---|
| Chef Robotics | **cuMotion 已在生产线上使用**（2026-10） | 〔官方，公司自述〕 |
| Universal Robots | FoundationStereo、FoundationPose、cuMotion 跑在一台 Jetson 上，称已在生产部署 | 〔媒体〕 |
| Agility | 人体检测安全系统集成 IGX Thor 和 Halos Core | 〔官方〕〔SEC 文件〕 |
| Humanoid（英国） | Thor、Isaac OS、Holoscan、Halos | 〔媒体〕 |
| Doosan | 在 GitHub 公开了基于 Isaac ROS 4.0 和 Thor 的 cuMotion 驱动 | 〔官方，公司 GitHub〕 |
| Mentee、Magna、Flexiv、Ekumen、ROBOTIS | Isaac ROS 感知、硬件在环测试、cuMotion 等 | 〔官方博客，经媒体转述〕 |
| nvblox | **没找到任何具名的生产用户** | — |

**我的判断**：Isaac ROS 的生产使用集中在**机械臂运动规划和感知**（cuMotion、FoundationPose），这是最成熟的部分。人形机器人上的 Isaac OS、GR00T 部署还处在早期集成阶段。

---

## 10. 开发者的痛点

- **版本升级频繁且有回归**：JetPack 7.0 到 7.2.x 都有严重的稳定性和驱动问题（见 [02](02_onboard_hardware.md) 第 6 节）。
- **Isaac ROS 迁移成本**：5.0 删除 NITROS 要改代码；部分示例因为厂商包没适配而跑不通；Thor 上 nvblox 和 GXF 感知节点同时跑会崩溃。
- **GPU 隔离不灵活**：MIG 只有固定的 12 / 8 两分区；MPS 不隔离显存。
- **实时性数据少**：Thor 上没有 cyclictest；Isaac OS 的实测只有单次试验。
- **产品线分散**：Isaac ROS、Isaac OS、Holoscan、Halos OS、GR00T 仓库、Jetson AI Lab 各有各的文档和版本节奏。
