# NVIDIA 机器人专题 · 02 本体硬件：Jetson、IGX 与参考整机

> 整理日期：2026-12-17 ｜ 索引：[README.md](README.md)
> 芯片规格、价格和内部结构已经写在 [onboard_chips/02](../onboard_chips/02_main_compute_soc.md) 和 [soc_realtime_fusion/02](../soc_realtime_fusion/02_brain_soc_architecture.md)，这里不重复，只补 NVIDIA 视角的产品线逻辑和 2026 年下半年的新信息。

---

## 1. 产品线一览（2026-12）

| 档位 | 产品 | 定位 | 状态 | 规格在哪里 |
|---|---|---|---|---|
| 旗舰 | **Jetson AGX Thor T5000** | 人形和通用机器人的大脑；2,070 FP4 TFLOPS（稀疏），128 GB，273 GB/s | 2025-08 上市；千片价 2,999 → **4,999 美元**（2026-07 涨价） | [onboard_chips/02](../onboard_chips/02_main_compute_soc.md) |
| 次旗舰 | Jetson T4000 | 中端人形；64 GB | 2026-01 上市 | 同上 |
| 入门 Thor | **Jetson T3000 / T2000** | 用更低价格守住中低端；**带宽不变，砍容量和算力** | 2026-07 发布，**2027 年第一季度供货**；JetPack 7.2.1 已经能仿真 T3000 | 同上 |
| 安全版 | **IGX Thor**（另有 IGX T3000） | 工业和人形的功能安全；开放片上安全岛 | **2026-12-01 宣布获得 IEC 61508 认证**，SIL 等级未披露 ✔ | [soc_realtime_fusion/05](../soc_realtime_fusion/05_fusion.md) |
| 车规版 | DRIVE AGX Thor | 汽车；和 Jetson Thor 是同一颗晶圆，驱动和软件栈不通用 | 量产 | [soc_realtime_fusion/02](../soc_realtime_fusion/02_brain_soc_architecture.md) |
| 上一代 | AGX Orin、Orin NX、Orin Nano（Super） | 中低端机器人、四足、AMR；也用作小脑，如 GR00T 2 参考设计里跑 SONIC 的 Orin NX | **商用模组供货延长到 2032 年第一季度**，工业版到 2033-07〔官方〕 | 同上 |
| 下一代入门 | **Orin Nano 2** | 78 TOPS，号称推理性能翻倍 | 2026-08 宣布，2027 年上半年上市；**没找到 NVIDIA 的一手公告**，只有合作方 Seeed 的〔第三方〕 | — |
| 开发机 | DGX Spark、DGX Station | 不上机器人；用于微调、仿真、跑参考工作流 | 已上市 | [05](05_training_compute.md) |

**几条产品线逻辑**：
1. **Thor 没有继任者，策略是往下补位。** 2026 年发布的全是 Thor 的低档版本（T4000、T3000、T2000）和 Orin Nano 2，没有更高一档的芯片。和国产芯片、高通 IQ10 的竞争，主要发生在价格带上。
2. **分档时保住带宽。** T3000 的容量只有 T5000 的 25%、FP4 算力只有 42%，但带宽相同，NVIDIA 称推理性能约为 T5000 的 90%。这说明 NVIDIA 自己也认为带宽才是瓶颈（[soc_realtime_fusion/02](../soc_realtime_fusion/02_brain_soc_architecture.md)）。
3. **安全能力用产品线切，不用芯片切。** 同一颗 Thor：Jetson 版不开放安全岛，IGX 版开放并拿到了证书 ✔。Agility 正是因此从 Jetson 转到 IGX〔推断〕。
4. **涨价和内存成本。** T5000 涨价约 67%，背景是 LPDDR5X 大涨。这是 NVIDIA 在本体端最容易被国产芯片攻击的一点（[soc_realtime_fusion/03](../soc_realtime_fusion/03_brain_soc_industry.md)）。

---

## 2. 一颗 Thor 上怎么分资源（2026 年的新变化）

JetPack 7.2（2026-06）给 Thor 带来了几种 GPU 隔离手段，按隔离强度从高到低排：

| 手段 | 怎么分 | 隔离什么 | 限制 | 证据 |
|---|---|---|---|---|
| **MIG** | **固定两个实例：12 个 SM（1,536 个 CUDA 核）跑 AI 推理和图形，8 个 SM（1,024 个 CUDA 核）跑控制、感知和安全** | NVIDIA 称计算、缓存和**内存带宽**都隔离，各自有复制引擎和媒体引擎 | 比例固定，不能按负载调；开启前要停掉显示和相机服务；T5000 上是技术预览 | 〔官方〕✔ |
| **CUDA Green Context** | 按 SM 数量给某个进程划一块专用资源 | 计算单元 | 不隔离显存 | 〔官方〕 |
| **MPS** | 按比例分 SM，多个进程共享 | 计算单元，软隔离 | 不隔离显存；Isaac ROS 的 `isaac_ros_gpu_partitioning` 用的就是它 | 〔官方〕 |
| CPU 隔离加 PREEMPT_RT | 把几个 CPU 核单独留给实时任务 | CPU | 需要自己调；**Thor 上还没有公开的 cyclictest 数据** | 〔官方〕 |

**我的判断**：
- MIG 宣称隔离了"内存带宽"，但 Thor 的 CPU、GPU、视频引擎共用同一组 LPDDR5X。MIG 能管住 GPU 内部两个实例之间的争用，**管不住 CPU 一侧和其他引擎对 DRAM 的争用**。所以它缓解了 [soc_realtime_fusion/05](../soc_realtime_fusion/05_fusion.md) 讲的共享 DRAM 干扰，但没有消除它。
- 8 个 SM 的小实例正好对应"神经网络小脑"。这是 NVIDIA 第一次在硬件层面给"大小脑同芯"留出位置。真实效果见 [03](03_onboard_software.md) 第 5 节的 Isaac OS 实测。

---

## 3. 传感器和接口

- **Holoscan Sensor Bridge**：相机、激光雷达走以太网（4 路 25 GbE），数据直接写进 GPU 内存；3.0 正式版 2026-11 发布，要求 JetPack 7.2.1〔官方〕。TI、Infineon、NXP、Altera、ST 都已接入（[soc_realtime_fusion/04](../soc_realtime_fusion/04_realtime_control.md)）。
- **开发套件没有相机接口**，要接 GMSL 相机得用合作方的载板〔官方〕。

| 合作方载板 | 配置 | 价格 | 证据 |
|---|---|---|---|
| Seeed reComputer Robotics J601 | T5000 或 T4000；8 路 GMSL2、CAN、EtherCAT、最多 4 路 10 GbE | 带 T5000 约 5,599 美元，带 T4000 约 3,399 美元 | 〔第三方〕 |
| Connect Tech Gauntlet AGX301 | T5000、T4000、IGX Thor；GMSL3/2、SDI；-40~85 °C | — | 〔第三方〕 |
| Advantech、NexCobot | IGX Thor 安全系统 | — | 〔官方〕 |

---

## 4. 参考整机：NVIDIA 不造机器人，但定义参考机器人

| 参考整机 | 构成 | 用途 | 状态 | 证据 |
|---|---|---|---|---|
| **宇树 H2 Plus**（Isaac GR00T 参考人形） | 宇树 H2 本体、Sharpa Wave 灵巧手、Jetson T5000、GR00T 软件和模型 | 学术研究；Ai2、ETH、斯坦福、UCSD 等采用 | 2026-06 发布，2026 年底由宇树供货 | 〔官方〕 |
| **Agile ONE SN** | Agile Robots 制造；Jetson Thor，预装 GR00T，计划集成 Halos；1.40 m、约 40 kg、31 自由度、每臂负载 3 kg | 研究和开发 | 2026-10 发布，2027 年初上市；价格没公布 | 〔官方〕✔ |
| GR00T 2 的实验平台 | 宇树 G1；**GR00T 2 Turbo 跑在 Thor 上，SONIC 全身控制跑在单独的 Orin NX 上** | 研究 | 白皮书 | ✔ |
| Hugging Face Reachy 2 等 | 和 Thor 互通 | 开源社区 | 2026-01 | 〔官方〕 |

**我的判断**：
- 参考整机的作用是让高校和开发者"拿来就能用 GR00T"，从而把模型、数据和训练习惯锁在 NVIDIA 生态里。它不是卖整机的生意。
- **合规风险**：第一款参考人形用的是宇树的本体。宇树 2026-06 被五角大楼列入 1260H 清单〔媒体〕，中国从 12-29 起管制高性能足式机器人出口 ✔。第二款参考人形换成了德国的 Agile Robots，可能和这些因素有关（推断）。

---

## 5. 谁在用 NVIDIA 本体硬件

| 公司 | 用什么 | 备注 | 证据 |
|---|---|---|---|
| Agility Digit 5 | **IGX Thor + Halos**，正式版独家采用 | 第一家采用 IGX Thor 的厂商 | 〔官方〕✔ |
| Boston Dynamics Atlas | Thor | 模型方面同时和 Google DeepMind 合作 | 〔媒体〕 |
| 1X NEO、智元 A3 Ultra、宇树 H2 Plus | Thor | | 〔官方〕〔媒体〕 |
| Humanoid（英国） | Thor、Isaac OS、Holoscan Sensor Bridge、Halos | 用 Isaac OS 的早期案例 | 〔媒体〕 |
| LG CLOiD | Thor | 自研的人形模型基于 GR00T | 〔媒体〕 |
| NEURA | Thor 和 Qualcomm IQ10 两家都用 | | 〔媒体〕 |
| 优必选 | Thor，同时接入华为昇腾 | | 〔媒体〕 |
| 宇树 G1、H2 | G1 用 Orin；H2 可选 Thor 或 Orin NX；**另有完全不用 Jetson 的版本** | 运控用 Intel 或瑞芯微 | 〔媒体〕 |
| Figure | **说法冲突**：有报道说它用的是 RTX GPU 模组而不是 Thor；也有报道把它列为 Qualcomm IQ10 的发布伙伴 | | 〔媒体〕〔未证实〕 |
| Foundation Phantom | **2026-07 从 NVIDIA 换到 AMD X100** | | 〔媒体〕 |
| FANUC、ABB、Yaskawa、KUKA | 控制器里用 Jetson；仿真用 Omniverse 和 Isaac | 合计装机 200 万台以上 | 〔官方〕 |

---

## 6. 本体硬件的弱点

| 问题 | 内容 | 证据 |
|---|---|---|
| 开发套件稳定性 | JetPack 7.0 上 Thor 开发套件随机关机、网口失效、Wi-Fi 掉线、SSH 卡死等 | 〔官方论坛〕 |
| JetPack 7.2.x 回归 | PCIe 总线失效；自制载板上 UART 驱动不工作；高温下无法启动；刷机中途失败 | 〔官方论坛〕 |
| 服务缺位 | Jetson Platform Services 和 VST 在 Thor 上不支持（2026-04 版主回复） | 〔官方论坛〕 |
| 实时性没有公开数据 | Thor 没有 cyclictest 数据；Orin 上即使隔离了 CPU，不同模组之间的最大延迟也能相差 90 µs 以上 | 〔官方论坛〕 |
| 价格 | 涨价约 67%，叠加内存涨价 | 〔官方〕 |
| 政策 | 对华 Jetson 管制在讨论中（[06](06_ecosystem_and_competition.md) 第 5 节） | ✔ |
