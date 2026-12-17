# Physical AI 认知库

| # | 文件 | 内容 | 认知象限 |
|---|---|---|---|
| 01 | [01_robotics_ai_landscape.md](01_robotics_ai_landscape.md) | 机器人 AI 现状：技术栈、路线、数据、格局、难题、趋势 | 已知的已知 |
| 02 | [02_known_unknowns_map.md](02_known_unknowns_map.md) | 13 个核心未解问题、9 类盲区、类比陷阱、历史参照、情景推演、自测题、扩展认知的方法 | 已知的未知、未知的未知、未经审视的假设 |

## 分层专题

| 层 | 目录 | 内容 |
|---|---|---|
| L1 硬件本体 | [L1_hardware/](L1_hardware/README.md) | 系统分解、执行器、灵巧手、感知、算力与能源、供应链与玩家、硬件层的未知与评估工具 |
| L2 底层运动控制 | [L2_motion_control/](L2_motion_control/README.md) | 控制回路层级、模型驱动与学习驱动两大范式、仿真 RL 与 sim2real、全身控制与 L2/L3 接口、工具链、产业格局、运控层的未知与评估工具 |
| L3 操作策略 | [L3_manipulation_policy/](L3_manipulation_policy/README.md) | 能力分级、VLA 架构与动作表示、训练配方（预训练、后训练、RL）、数据、评测与部署、产业与开源生态、策略层的未知与评估工具 |
| L4 任务理解与推理规划 | [L4_reasoning_planning/](L4_reasoning_planning/README.md) | 接地问题、场景理解与空间推理、任务规划与闭环、长流程任务的数学、架构与 L4/L3 接口、人机交互与语义安全、产业格局、推理层的未知与评估工具 |

## 跨层专题

| 专题 | 目录 | 内容 |
|---|---|---|
| SOTA 快照（2026-12） | [SOTA_2026-12/](SOTA_2026-12/README.md) | 联网检索：L1–L4 各层当前最强方案、各阵营的全栈参考方案、跨层主题、成熟度、对已有"已知的未知"的更新、来源链接 |
| 机器人本体芯片 | [onboard_chips/](onboard_chips/README.md) | 联网检索（2026-12）：芯片地图、主控 SoC（Thor、高通、国产）、关节 MCU 与 GaN 驱动、感知、通信、电源、安全芯片、带宽瓶颈与大小脑融合、单台芯片价值、生态锁定、中美管制、国产化热力图、选型与尽调 |
| 主 AI SoC、实时控制与大小脑融合 | [soc_realtime_fusion/](soc_realtime_fusion/README.md) | 联网检索（2026-12）：三层计算加一条安全线的框架、大脑 SoC 的内部结构与设计取舍、车规和 PC 血统、产业结构与价值链、BIS 代工新规、上层小脑跑在哪里、实时和关节芯片的竞争要素、欧日主导的格局、融合的五个级别、共享 DRAM 干扰、神经网络小脑、认证、汽车舱驾先例、情景与观察信号 |
| NVIDIA 在机器人领域 | [nvidia_robotics/](nvidia_robotics/README.md) | 联网检索（2026-12）：三台计算机与商业模式（软件送、硬件收钱）、收入口径与"物理 AI 250 亿美元"、Jetson 与 IGX 产品线、Thor 上的 MIG 与 Isaac OS、本体软件栈与锁定点、GR00T 与 Cosmos 模型家族、数据工厂管线、训练硬件与训练算力规模（各模型 GPU·h、按玩家类型的规模要求、成本粗算）、生态与竞争、中国的结构性矛盾 |
| Intel 在机器人领域 | [intel_robotics/](intel_robotics/README.md) | 联网检索（2026-12）：公司状态与机器人组织（CCPG 下隔两层）、报表上看不见的量级、机器人相关资产的拆散（RealSense 卖给 Cognex、Altera、Mobileye / Mentee）、Panther Lake → Nova Lake → Razor Lake-AX、小核退出风险、软件栈与性能宣传怎么读、客户与分层竞争（最直接的对手是高通）、训练端基本缺席、代工与 Tesla、中国存量与美国政策、**方向性判断**（机会地图、情景与概率、兑现条件、观察信号） |

> 知识截止：分层专题约到 2026 年年中；SOTA 快照联网更新到 2026-12-08；芯片专题联网更新到 2026-12-10；NVIDIA、Intel 专题联网更新到 2026-12-17。
