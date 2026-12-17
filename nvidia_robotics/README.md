# NVIDIA 在机器人领域：本体方案、训练方案与算力规模

> 整理日期：2026-12-17 ｜ 来源：联网检索，分三路并行（战略与商业；本体软件栈；离线训练与算力），关键事实我另外单独核对过（标 ✔）。
> 范围：NVIDIA 在机器人（物理 AI）上的全栈，包括本体硬件和软件、模型与数据管线、离线训练硬件和训练算力规模、商业模式、生态和竞争。
> 和前几个专题的分工：芯片规格和内部结构见 [onboard_chips](../onboard_chips/README.md)、[soc_realtime_fusion](../soc_realtime_fusion/README.md)；模型能力和排名见 [SOTA_2026-12](../SOTA_2026-12/README.md)。这里只引用，不重复。
> 和"训练 GPU 专题"的关系：本专题覆盖 NVIDIA 的训练方案和机器人模型的训练算力规模；**不覆盖** TPU、Trainium、昇腾等其他训练芯片，也不覆盖数据中心 GPU 本身的产业结构。

---

## 导航

| 文件 | 内容 |
|---|---|
| [01_strategy_and_business.md](01_strategy_and_business.md) | "三台计算机"的当前讲法；高管怎么讲机会；2026 年事件时间线；**报表口径和"物理 AI 250 亿美元"**；本体端和训练端的量级差；送什么、卖什么；NVentures 投资；组织；汽车打法的第二遍 |
| [02_onboard_hardware.md](02_onboard_hardware.md) | Jetson、IGX 产品线和分档逻辑；**一颗 Thor 上怎么分资源（MIG 12 + 8 SM）**；传感器接口和载板；参考整机（宇树 H2 Plus、Agile ONE SN）；谁在用；本体硬件的弱点 |
| [03_onboard_software.md](03_onboard_software.md) | 本体软件分层图；JetPack 7.x；推理运行时和 Thor 上的实测；Isaac ROS 5.0 拿掉 NITROS；**Isaac OS 和"大小脑同芯"的第一份官方实测**；Halos OS；GR00T 部署链；开放、专有和锁定点；生产案例；开发者痛点 |
| [04_models_and_data_pipeline.md](04_models_and_data_pipeline.md) | GR00T、Cosmos、SONIC 等模型家族和许可；从 VLA 到世界动作模型；仿真栈（Omniverse、Isaac Sim、Isaac Lab 3.0、Newton）；**数据工厂的十个步骤和每一步的算力**；开放数据 |
| [05_training_compute.md](05_training_compute.md) | **训练算力的五个台阶**；按阶段配硬件；NVIDIA 和其他机构公开的训练算力表；和 LLM 比；数据生成的算力；微调需要多少；**按玩家类型的规模要求**；成本粗算；中国的约束；趋势 |
| [06_ecosystem_and_competition.md](06_ecosystem_and_competition.md) | 各地区谁在用哪一部分；按层的竞争；锁定强度；风险清单；**中国的结构性矛盾**；三个情景和观察信号；对不同角色的含义 |
| [07_unknowns_and_evaluation.md](07_unknowns_and_evaluation.md) | N1–N12 已知的未知；盲区；怎么读 NVIDIA 的说法；三份尽调清单；12 道自测题 |
| [08_sources.md](08_sources.md) | 主要来源链接，以及我单独核对过的条目 |

---

## 1. 一页纸全景

```
             训练计算机                       仿真计算机                          部署计算机（机器人本体）
────────────────────────────────────────────────────────────────────────────────────────────────────────
硬件      GB200 → GB300 NVL72 → Vera Rubin     RTX PRO 6000 服务器、L40S             Jetson Thor T5000 / T4000 / T3000 / T2000
          DGX Station、DGX Spark（微调）       （带光追，能渲染传感器）               Orin 家族、Orin Nano 2；IGX Thor（安全）
系统      CUDA 13（和 Jetson 共用）、OSMO 编排  Omniverse（2026-05 起免费 ✔）          JetPack 7.2（MIG 12 + 8 SM ✔）、Halos OS
框架      PyTorch、Cosmos 训练框架              Isaac Sim 6、Isaac Lab 3.0、Newton     Isaac ROS 5、Isaac OS（新 ✔）、Holoscan、
                                                                                      TensorRT、Edge-LLM
模型      GR00T N1.7 → GR00T 2（世界动作模型）、Cosmos 3、Cosmos Reason 2、SONIC、Alpamayo 2 Edge
数据      遥操作 → 人类视频 → Curator 整理 → Mimic / Dreams 生成 → Transfer 增强 → Isaac Lab 强化学习 → 评测
────────────────────────────────────────────────────────────────────────────────────────────────────────
怎么收钱  卖 GPU 系统和云：收入大头             卖 RTX PRO 服务器；软件免费            卖模组（每颗 2,000–5,000 美元级）；
                                                                                      IGX + Halos + 认证服务
锁定强度  很强（CUDA + 集群交付）               中（物理仿真主动开放；渲染和            推理中等；安全认证很强
                                               生成数据仍独有）
```

---

## 2. 八个核心结论

1. **商业模式是"软件和模型送，硬件收钱"。**
   - 2026 年 NVIDIA 把几乎所有软件层都开放或免费了：Omniverse 5 月起生产使用免费 ✔；Isaac Sim 用 Apache 2.0，Isaac Lab 用 BSD-3；GR00T N1.7 权重可商用；Cosmos 3 用 OpenMDW。
   - 收钱的是三台计算机的硬件，加企业支持和安全认证。保留锁定的地方是 CUDA 和 TensorRT 部署路径、预编译的加速库、IGX 加 Halos 的认证（[01](01_strategy_and_business.md)、[03](03_onboard_software.md)）。
2. **收入重心在训练和仿真端，本体芯片是长期期权。**
   - NVIDIA 口径的"物理 AI"收入 FY27 预计超过 250 亿美元，Q3 同比近 3 倍 ✔。但整个边缘计算分部（含 PC、游戏、汽车、机器人）一个季度才 82 亿美元 ✔，所以这个数字几乎必然包括卖给车厂、工厂、机器人公司的数据中心 GPU（我的推断，NVIDIA 没给定义）。
   - 对照：2026 年全球人形大脑 SoC 市场我们估计只有 0.4–1.4 亿美元；Figure 一家和 Nscale 签的训练算力合同就有 35 亿美元 ✔（[01](01_strategy_and_business.md)）。
3. **本体端 2026 年变化最大的是软件，不是芯片。**
   - 硬件：Thor 没有继任者，只往下补 T3000 / T2000（2027 年第一季度）和 Orin Nano 2；安全另走 IGX Thor。
   - 软件：JetPack 7.2 在 Thor 上开放 MIG（固定 12 + 8 个 SM）✔；Isaac ROS 5.0 拿掉 NITROS、并入上游 ROS 2；新出的 **Isaac OS**（10-21）是一个实时运行时 ✔。
   - **NVIDIA 正从"卖加速库"走向"卖机器人运行时"**，往上层小脑这一层伸手（[02](02_onboard_hardware.md)、[03](03_onboard_software.md)）。
4. **"大小脑同芯"有了第一份官方实测，但只到毫秒级。**
   - Isaac OS 在 Thor 上让 GR00T N1.7（5 Hz）和全身控制共用 GPU，用 Green Context 隔离后，全身控制的 p99.9 延迟从 2.57 ms 降到 0.37 ms ✔。
   - 这够 50 Hz 级的神经网络全身控制用；1 kHz 级的 µs 确定性仍靠隔离的 CPU 核（p99.99 小于 19 µs）✔。而且只做了单次一小时的试验（[03](03_onboard_software.md) 第 5 节）。
5. **模型路线从 VLA 转向世界动作模型，全部建在 Cosmos 上。**
   - GR00T 2 基于 Cosmos-Predict2.5-2B ✔；Cosmos 3 把推理和生成并进一个模型，Nano 和 Super 从阿里的 Qwen3-VL 初始化 ✔。
   - GR00T 2 的权重截至 12-09 还没放出，许可也没公布 ✔（[04](04_models_and_data_pipeline.md)）。
6. **训练算力：策略模型 10⁴–10⁵ GPU·h，世界模型 10⁶–10⁷，而且在往上走。**
   - GR00T N1 约 5 万 H100·h ✔；N1.7 约 3 万 GB200·h（256 卡 × 120 小时）✔；GR00T 2 主训练用了 1,024 张 GB300，集群共 2,016 张 ✔。Cosmos 1 用了 1 万张 H100 跑 3 个月 ✔。
   - 微调一个 VLA，一台 8 卡服务器几小时就够。
   - 机器人专用训练比前沿 LLM 小 2–3 个数量级（Epoch，2025 年中）✔，但世界模型路线把差距缩小到约 1 个数量级。"算力不是瓶颈"这个结论**对 VLA 仍成立，对世界模型正在过时**（我的判断）（[05](05_training_compute.md)）。
7. **护城河"两头硬、中间软"。**
   - 硬的两头：训练端在西方几乎没有替代；安全认证一旦用上就很难换。
   - 软的中间：仿真它主动开放（Isaac Lab 3.0 可换物理后端，Newton 和 DeepMind 合建）；模型可以拿走；本体推理已有替代者（Foundation 换了 AMD，NEURA、优必选两家供应）。
   - Google Gemini Robotics 抢的是 GR00T 的位置，不是 Thor 的位置（[06](06_ecosystem_and_competition.md)）。
8. **中国是最大的结构性矛盾：机器人在中国造，训练算力却在被切断。**
   - 中国占人形出货 95% 以上。Jetson 低于管制门槛、仍可自由销售，但美方在讨论是否纳入管制（未定）✔。
   - 训练端：NVIDIA 已停发获许可的 H200，Q4 指引不计中国数据中心收入 ✔。11-19 的规则要求境外数据中心给中资企业提供超过 1,200 万 TPP（约 760 张 H100 当量）的算力需要许可 ✔。
   - 因为策略模型的训练规模小，短期影响有限；**如果主流转向世界模型路线，训练端的算力差距会变成能力差距**（[05](05_training_compute.md) 第 9 节、[06](06_ecosystem_and_competition.md) 第 5 节）。

---

## 3. 几个值得注意的信号（我的判断）

- **这是 NVIDIA 汽车打法的第二遍。** 汽车上的结局是"车端份额被稀释，训练端稳拿"，机器人很可能重演。本体份额从 69% 往下走，不太影响 NVIDIA 在机器人上的总收入。
- **Isaac OS 加 Halos OS 加 Isaac ROS，是一套"机器人操作系统"。** 要看它能不能进入量产机型，而不只是"承诺支持"。
- **训练端的大单比 Thor 出货更能说明问题。** 现代的 5 万颗 Blackwell、Figure 的 10 万张 Rubin，单笔就超过全球人形大脑芯片市场好几年的规模。
- **参考整机有供应链风险。** 第一款参考人形用宇树本体，宇树被列入五角大楼 1260H 清单，中国从 12-29 起管制足式机器人出口 ✔。第二款换成了德国的 Agile Robots。
- **Cosmos 3 借用 Qwen3-VL**，说明在开放模型这一层，NVIDIA 追求的是"最快做出可用的底座"，不是全自研；开源生态在实际上是跨国的。
- **算力需求两极分化。** 少数基础模型公司吃掉绝大部分训练算力，大量整机厂和集成商只需要微调级的算力。

---

## 4. 可信度说明

- **检索方式**：
  - 三个检索代理的网页抓取（WebFetch）**全部被拦截**，按规则没有绕过，所以内容几乎都来自**搜索结果摘要**，没有读到财报、论文、release notes 的原文。
  - 这次给每个代理设了搜索次数上限（30、35、45 次），我自己用了约 17 次做核对，额度没有用完。
- **我单独核对过的（✔）**：
  - Q3 FY27 的分部数字和"物理 AI 超过 250 亿美元"；
  - 停发 H200、Q4 不计中国数据中心收入；
  - Isaac OS 的发布和 Green Context 实测数字；
  - Thor 上 MIG 的 12 + 8 SM 两分区；
  - Omniverse 免费；
  - GR00T 2 的 1,024 张 GB300、集群规模和数据构成，以及权重截至 12-09 未放出；
  - GR00T N1 的 5 万 H100·h 和 DreamGen 的 10.5 万 L40·h；
  - GR00T N1.7 模型卡上的 64 个 GB200 节点 × 120 小时；
  - Cosmos 1 的 1 万张 H100 × 3 个月；Cosmos 3 Super 的 2,048 张 GB200 和 Qwen3-VL 初始化；
  - Epoch AI 的机器人训练算力估算；
  - Figure 和 Nscale 的 35 亿美元合同；
  - BIS 远程访问规则；对华 Jetson 管制的讨论状态；中国管制足式机器人出口。
- **口径冲突**：各篇最后都列出了。比如物理 AI 收入从"过去 12 个月 90 亿"到"全年 250 亿"的跳跃、SONIC 的训练算力（9,000 到 3.2 万 GPU·h）、GR00T 2 的数据规模、Cosmos 3 的卡数、Figure 的本体芯片。
- **我自己的推算和判断**都标了"〔推算〕""我的估算"或"我的判断"，包括 Cosmos 3 的 GPU·h、GR00T 2 若跑 2–4 周的算力、按租用价的成本、三个情景。成本表的租用价是假设，没有核实。
- **对前几个专题的补充**：
  - [soc_realtime_fusion/03](../soc_realtime_fusion/03_brain_soc_industry.md) 和 [onboard_chips/06](../onboard_chips/06_industry_landscape.md)：11-19 的 BIS 规则不只管代工，**同一规则还限制境外云向中资企业出租算力**，已补上。
  - [soc_realtime_fusion/07](../soc_realtime_fusion/07_unknowns_and_evaluation.md) 的 F1（神经网络小脑能否和大脑共用一颗 SoC）：补上了 Isaac OS 的第一份官方实测。
