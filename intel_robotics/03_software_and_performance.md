# 03 软件栈与性能证据

> NVIDIA 的对应软件栈见 [nvidia_robotics/03](../nvidia_robotics/03_onboard_software.md)。
> 证据标记同 [01](01_company_and_strategy.md)。

---

## 1. 软件分层图

```
                 Intel 机器人软件栈（2026-12）
──────────────────────────────────────────────────────────────────────
后训练与数据    Physical AI Studio：数据采集、标定、微调（ACT / π0 / SmolVLA）、量化、导出
模型            不做自有基础模型；适配开放模型：π0.5（+RTC）、SmolVLA、ACT、Diffusion Policy / iDP3、RDT-1B
推理运行时      OpenVINO（+ OpenVINO Physical AI 统一 API）、OVMS（模型服务）、IPEX-LLM、oneAPI
参考流水线      Robotics AI Suite 2026.0–2026.3（仍标 preview）：AMR / 人形模仿学习 / 固定式视觉与控制
                人形工具包：ACT、DP 操作，LLM 任务规划，抓取放置，ORB-SLAM3，LLM/VLM/VLA 模块
中间件          ROS 2 Jazzy；Gazebo Harmonic 仿真；AgenticROS 示例
实时与系统      ECI（Edge Controls for Industrial）：6.12 / 6.17 RT 内核、TCC 工具、优化版 IgH EtherCAT 主站
                Ubuntu 24.04；第三方有 Red Hat（RHEL）
安全            FSEDP 资料包（IEC 61508 / ISO 13849 所需的 SoC 资料）
中国            具身智能 SDK 2026.0（PREEMPT_RT、Ubuntu 24.04、ROS 2 Jazzy）；和渠道商合推开发套件
──────────────────────────────────────────────────────────────────────
硬件            酷睿 Ultra（CPU + Xe 核显 + NPU）、凌动、锐炫独显、至强
```

---

## 2. 主要组件

| 组件 | 是什么 | 2026 年的进展 | 成熟度 | 证据 |
|---|---|---|---|---|
| **OpenVINO Physical AI** | 开源推理框架，统一 API，改一个参数就能在 ACT、SmolVLA、π0.5 之间切换；示例用 LeRobot 的 SO-101 机械臂 | Computex 2026 发布 | 新 | 〔官方〕 |
| **Physical AI Studio** | 后训练工具：数据采集、标定、微调、量化、导出 | 2026 年推出 | 新 | 〔官方〕 |
| **Robotics AI Suite** | 参考流水线和样例的集合 | 2026 年发了 4 版（2026.0–2026.3）。2026.0 迁到 ROS 2 Jazzy + Gazebo Harmonic；2026.1 加 OpenClaw + AgenticROS（OVMS 跑 LLM/VLM，驱动 Gazebo 里的 JAKA 机械臂）；2026.3 加人形工具包 | **仍标 preview** | 〔官方〕 |
| **ECI** | 工业实时栈：RT 内核、TCC、EtherCAT 主站 | 持续更新 | 成熟（工控血统） | 〔官方〕 |
| **TCC**（时间协调计算） | 硬件加软件：缓存分配、内存和电源管理调优，降低实时任务抖动 | 已有多代 | 成熟 | 〔官方〕 |
| **英特尔中国具身方案** | 三档：小脑用凌动/酷睿；大小脑融合用酷睿 Ultra + 锐炫；边缘云脑用至强 + 锐炫。软件是 OpenVINO、oneAPI、IPEX-LLM、ECI | 2025-04 白皮书；2026-09 发开发套件和 SDK 2026.0 | 中 | 〔官方〕〔媒体〕 |

**第三方集成**：
- **Viam** v0.3.0：用 physicalai-train 训练 ACT，可微调 SmolVLA，只导出 OpenVINO 格式；推理只用 CPU、GPU，**不用 NPU**〔第三方〕。
- **vla.cpp**（论文，2026-06）：OpenVINO 后端只支持 SmolVLA 和 π0；GR00T N1.5–N1.7 能跑，但不走 OpenVINO〔论文〕。
- **Red Hat**：Circulus 在酷睿 Ultra + RHEL 上为宇树 G1 开发软件栈〔官方〕。

**没查到的**：OpenVINO 对 GR00T N1.x 的官方支持；MuJoCo、Isaac Sim、Isaac Lab 的官方支持；研华、东土、华硕 2026 年基于 Intel 的具身方案。

---

## 3. 和 NVIDIA 软件栈逐层对照

| 层 | NVIDIA | Intel | 差距（我的判断） |
|---|---|---|---|
| 仿真 | Omniverse（免费）、Isaac Sim 6、Isaac Lab 3.0、Newton | Gazebo；没有官方的 Isaac Sim 或 MuJoCo 支持 | **很大**；Intel 主动不做 |
| 基础模型 | GR00T N1.7 → GR00T 2、Cosmos 3 | 不做，适配开放模型 | 战略选择：Healy 明说不做预训练 |
| 数据管线 | Mimic、DreamGen、Cosmos Transfer、Curator | Physical AI Studio（采集和微调） | **很大**：Intel 没有合成数据生成 |
| 推理运行时 | TensorRT、Edge-LLM，FP8 / NVFP4 | OpenVINO，INT8 / FP16 | 中：OpenVINO 成熟，但 VLA 的覆盖和低精度路径落后 |
| 实时运行时 | **Isaac OS**（Holoscan + Green Context）、Thor 上的 MIG（12 + 8 SM） | ECI + TCC + PREEMPT_RT + E 核隔离 | **CPU 侧的实时 Intel 更成熟**；GPU 侧的隔离 NVIDIA 领先 |
| 中间件 | Isaac ROS 5 | ROS 2 Jazzy 样例 | 小 |
| 安全 | Halos OS、IGX Thor 认证路线 | FSEDP 资料包 | NVIDIA 领先 |
| 许可 | 软件大多开源或免费，但部署路径绑 CUDA 和 TensorRT | 开源，但导出格式是 OpenVINO，跑在 Intel 硬件上 | 两家都是"软件开放、硬件锁定" |

**我的判断**：
- **Intel 的软件路线是"后训练 + 部署"，在仿真、基础模型、合成数据上完全避开 NVIDIA。** 这和它的定位一致：不卖训练算力，就没有动力做数据工厂。
- 代价是：**客户得在 NVIDIA 的工具链里训练和仿真，再搬到 Intel 上部署。** 只要 NVIDIA 的部署路径（Isaac OS、TensorRT）足够好，"搬家"这一步就是 Intel 的额外摩擦。
- Intel 唯一明显领先的是 **CPU 侧的硬实时**，而这正是"小脑"那一层。

---

## 4. 性能证据怎么读

| 说法 | 数字 | 口径 | 证据 |
|---|---|---|---|
| π0.5，Intel 官方文章 | X7 358H 在 40 W 下 **294 ms**；Jetson Thor 满功率 **287 ms**；比 AGX Orin 60 W 快 3.5 倍 / 5.2 倍；每瓦性能是 Orin 64GB 的 2.6 倍、Thor 的 1.3 倍 ✔ | **stock PyTorch 2.12**；视觉编码器和 LLM 放核显，动作专家放 NPU | 〔官方〕（厂商自测） |
| π0.5，edc.intel.com | 比 AGX Orin MAXN 快 1.5 倍（3 路相机）/ 1.2 倍（2 路） | FP16，10 步去噪；Orin 标注用 JetPack 7（JetPack 7 起初只支持 Thor，需要核实） | 〔官方〕 |
| π0.5，Computex | "比 AGX Orin 快 50% 以上、成本减半" | 未说明 | 〔媒体〕转述 |
| **Thor 优化后的 π0.5** | **约 20–41 ms**（FP8 / NVFP4、TensorRT、CUDA Graphs；APXInf 约 26 ms，EmbodiInfer NVFP4 约 20 ms）✔ | 第三方优化栈 | 〔第三方〕 |
| Thor stock PyTorch 的其他测量 | 254 ms（ZETIC，68 W） | 和 Intel 用的 287 ms 不同 | 〔第三方〕 |
| 小脑控制频率 | CPU 小脑可做 4 kHz 确定性控制 | 未给抖动分布 | 〔官方/媒体〕 |
| NPU 视觉 | YOLOv12n 低至 3.55 ms | — | 〔官方/媒体〕 |
| TCC 抖动 | CODESYS 测试：最大抖动 163 µs → 开 TCC 60 µs → 再加 CAT 22 µs | 2024 年，平台未注明，**不是 Panther Lake** | 〔官方〕 |
| 社区实测 | Intel 平台 + PREEMPT_RT + IgH EtherCAT，抖动约 ±30 µs | 论坛帖 | 〔第三方〕 |
| 独立基准 | Open Navigation 机器人负载基准只测了 Orin、Thor、Strix Halo，**没测 Panther Lake** | — | 〔第三方〕 |
| 客户说法 | 安努智能换酷睿 Ultra 后，搬运节拍从 3 分钟缩到 35 秒 | 没说明对比基线 | 〔媒体〕 |

**怎么读（我的判断）**：
1. **"40 W 的 Panther Lake 接近 Thor"只在双方都不优化时成立。** Thor 用上 FP8 / NVFP4 和 TensorRT 后约 20–41 ms，是 Intel 那个数字的 7–14 倍快。Intel 还没公布同样优化过的 Panther Lake 数字，所以**目前不存在"双方都优化"的公平对比**。
2. **三套倍数（3.5×、1.5×、"50%"）互相对不上**，而且全是厂商自测。读 Intel 的性能宣传，先问三件事：精度、软件栈是否优化、对手跑在什么功率。
3. **对 Intel 有利的一点**：π0.5 在 batch=1 时受内存和延迟限制，不完全看 TOPS，再加上动作分块让大脑可以容忍上百毫秒的延迟（[soc_realtime_fusion/05](../soc_realtime_fusion/05_fusion.md)），**对很多中低速场景（AMR、服务、协作臂），294 ms 也够用**。
4. **对 Intel 不利的一点**：多模型并发（VLA + 感知 + 语音），或者换更大的模型（GR00T 一类）时，180 TOPS 和 154 GB/s 的短板会暴露。
5. **实时性这边证据更扎实**：TCC 和 PREEMPT_RT 的工控经验是真实的，但 **Panther Lake 上的抖动实测还没公开**。

---

## 5. 开放与锁定

| 维度 | 情况 |
|---|---|
| 开源程度 | Robotics AI Suite 在 GitHub（open-edge-platform）；OpenVINO 开源；OpenVINO Physical AI 开源 |
| 锁定点 | 导出格式和最优性能都在 Intel 硬件上；NPU 只有 Intel 的工具链能用 |
| 跨平台 | 模型是开放的（π0.5、SmolVLA、ACT），换平台只需重新导出和调优 |
| 对客户的含义 | **Intel 的锁定比 NVIDIA 弱得多**：这对客户是好处，对 Intel 是"随时可能被换掉" |

---

## 6. 我的判断

1. **软件是 Intel 进入机器人的必要条件，不是利润来源。** 目标应该是"开放模型在非 NVIDIA 硬件上最省事的部署路径"，而不是和 CUDA 打生态战。
2. **2026 年迭代很快，但成熟度不够**：4 个版本、中国渠道套件，仍标 preview；NPU 在第三方集成里基本没人用。
3. **可信度是最大的软件问题**：在没有独立第三方的优化对优化基准之前，Intel 的性能宣传会被打折扣。值得盯的信号是 Open Navigation 这类独立基准把 Panther Lake 或 Nova Lake 纳入测试。
4. **CPU 侧硬实时是唯一的软件护城河**，所以 Intel 的叙事应该以"小脑 + 融合"开头，而不是以"跑 VLA"开头。
