# 01 公司现状与机器人战略

> 先看公司本身，再看它怎么讲机器人、怎么组织、能不能从报表里看到。最后一节梳理过去两年 Intel 对机器人相关资产做了什么。
> 证据标记：〔官方〕〔财报〕〔媒体〕〔第三方〕〔未证实〕〔推算〕；✔ 表示我单独核对过。

---

## 1. 2026 年的 Intel：机器人业务所处的公司环境

| 维度 | 现状 | 证据 |
|---|---|---|
| 领导层 | Lip-Bu Tan 2025-03 起任 CEO；Pushkar Ranade 2026-05 起任 CTO | 〔官方〕✔ |
| 收入（Q3 2026，10-29 发布） | 总收入 165 亿美元，同比 +21% ✔ | 〔财报〕 |
| 分部 | CCPG（客户端计算与物理 AI）81 亿，−5%；DCAI（数据中心与 AI）73 亿，+78%；Foundry 67 亿，+58%；All Other 7 亿，−30% ✔ | 〔财报〕 |
| 外部代工 | 4.11 亿美元，环比 +1.18 亿，**主要来自一次性客户项目** ✔ | 〔财报〕 |
| 指引 | Q4 收入 150–160 亿美元 ✔；PC 放缓"至少持续到 2027 年上半年" ✔；Q4 计入以色列 Fab 28 事故的影响（约 −3 亿美元收入、−200 bp 毛利率） | 〔财报〕（事故部分经转述） |
| 毛利率 | Q3 non-GAAP 44.1%；Q4 指引约 38% | 〔财报〕 |
| 资本 | 美国政府持股 9.9%（2025-08）；NVIDIA 50 亿美元入股（2025-12 交割）；软银 20 亿（2025-09）；**2026-08 以每股 95 美元增发约 230 亿美元，是美国史上最大的普通股增发** ✔ | 〔财报〕〔官方〕 |
| 股价与诉讼 | 增发后股价回落，12 月初约 60 美元 ✔；11-13 有股东集体诉讼，指控增发前没披露 PC 需求走弱 ✔ | 〔媒体〕 |
| 资本开支 | 2026 年 200 亿美元；2027 年"大幅上升"；2027 年自由现金流预计不为正 | 〔财报〕（经转述） |
| 代工进度 | 18A 在量产（Panther Lake）；11-18 宣布第一个 18A-P 外部客户（未具名），Tan 称良率约 70%；14A 计划 2028 年量产，10-K 写明**拿不到重要外部客户可能暂停 14A** | 〔官方〕〔财报〕 |
| AI 数据中心 | 主打推理、不追训练。Tan 2025-07 对员工说："On training I think it is too late for us." | 〔媒体〕 |

**我的判断**：
- 2026 年 Intel 的资产负债表明显修复（DCAI 大涨、230 亿增发、约 540 亿美元现金），**机器人业务有了试错的预算**。
- 但三件事会挤压机器人：PC 周期偏弱，而机器人恰好放在 PC 部门里；2027 年代工资本开支大增；Tan 的"利润率优先"纪律（见第 5 节的小核产品线）。

---

## 2. Intel 怎么讲机器人：2025–2026 年时间线

| 时间 | 场合 | 说法或动作 | 证据 |
|---|---|---|---|
| 2025-03/04 | Intel Vision | Tan："人形机器人，我是忠实粉丝"，称会开启"机器人与智能系统的新时代" | 〔媒体〕 |
| 2025-04 | 英特尔中国 | 发布"大小脑融合"白皮书，首发伙伴信步科技 HB03 | 〔官方〕 |
| 2026-01 | CES 2026 | Panther Lake（酷睿 Ultra 第三代）推出边缘版；Oversonic 的 RoBee 人形用一颗 Core Ultra 跑全部任务 | 〔媒体〕 |
| 2026-05-04 | 组织调整 | 把客户端部门扩成 **CCPG（Client Computing and Physical AI Group）**，挖来高通老将 Alex Katouzian 任 EVP/GM，直接向 Tan 汇报 ✔。Tan："reimagine client computing beyond the traditional PC" | 〔官方〕 |
| 2026-06 | Computex | Tan 主题演讲；发布开源的 **OpenVINO Physical AI**；称 Series 3 有 130 多个边缘设计合作 | 〔官方〕〔媒体〕 |
| 2026-07-23 | Q2 电话会 | "130 Series 3 design wins for edge AI applications, including brain and control deployments for robotics"；CFO："edge and physical AI opportunity is likely to at least match the client TAM over time"；Tan："We still have work to do to establish strong footprint in the edge and physical AI ecosystem"，并称物理 AI 是"不远的将来"数十亿美元级的年收入机会之一 | 〔财报〕 |
| 2026-09-22/23 | 中国行业大会 | 和科通工业、神州数码（都是渠道和分销商）推出"具身智能开发套件"；称 CPU 小脑可做 4 kHz 确定性控制。中国区负责人高嵩承认"英特尔在这一领域不是领先者" | 〔媒体〕 |
| 2026-10-14/16 | 首尔研讨会 | "一颗芯片替代三套子系统"（CPU 管实时控制和安全，GPU 跑 VLA/LLM，NPU 管传感器）；路线图：Nova Lake 机器人版 2027 年初，**Razor Lake-AX 2028 年约 700 TOPS**；**Intel 预计客户 2027 年量产 AMR、2028 年量产人形** ✔ | 〔媒体〕 |
| 2026-10-29 | Q3 电话会 | 边缘业务有韧性，靠"continued momentum in Edge and physical AI design wins"；**没有客户名，也没有金额** | 〔财报〕 |
| 2026-11-11 | Forbes 采访机器人部门 VP&GM John Healy | 想做"下一代机器人的大脑"；**推理优先**，CPU+GPU+NPU 单芯片、不用独显，以降成本、功耗和散热；**不做基础模型预训练**，预训练留在云端；目标是"多数机器人"，不是超算级机器人 | 〔媒体〕（内容是 Intel 自述） |
| 2026-12-07 | Forbes（Freund） | Tan 称公司聚焦"reasoning models, agentic and physical AI, and inference at scale" | 〔媒体〕 |
| 2027-01-05/07 | CES 2027（已公布日程） | 1-05 Intel 主题演讲；1-07 Healy 参加"Physical AI in Action: Scaling Intelligent Robotics"和"Cost Per Task"两场 | 〔官方〕 |

**几个口径要分清**：
- **"130"**：电话会说是 130 个 design win；新闻稿说是"130 多家客户在采用或测试"，后者更宽。
- **"和 PC 一样大"**：CFO 说的是**市场空间（TAM）**"随时间"至少和客户端相当，不是 Intel 的边缘业务会和 PC 业务一样大。
- **"Physical AI Group"**：不是独立的物理 AI 部门，而是客户端业务改名扩展成的 CCPG。

---

## 3. 组织：机器人在哪一层

```
CEO Lip-Bu Tan
 └─ CCPG 客户端计算与物理 AI（EVP/GM Alex Katouzian，2026-05 从高通加入）✔
     └─ Edge Computing Group（GM 未查到）
         └─ Industrial Robotics Division（VP&GM John Healy）
     中国：高嵩（VP，端侧计算和物理 AI 事业部中国区总经理）
```

- 层级是按 Healy 的两个头衔推断的（"Industrial and Robotics"和"Industrial Robotics Division, Edge Computing Group"）〔官方〕〔推算〕。
- 2026 年中推出"Intel Robotics"品牌；有媒体称未来可能独立成事业部〔媒体〕。
- NEX（网络与边缘）没有对外分拆，但 2026-08 有报道称已在内部拆并进 CCG 和 DCAI〔媒体〕。
- Intel Labs：2025–2026 年没检索到有分量的具身 AI 或机器人学习成果（"没找到"不等于"没有"）。机器人工作的重心在业务线。

**我的判断**：
- **机器人是"客户端 SoC 的延伸"，不是独立的大赌注。** 它在 CCPG 之下隔了两层，芯片全部是 PC 芯片的衍生型号。
- 这是在资源约束下合理的轻资产打法：复用客户端的芯片、工艺和软件。代价是 **2028 年之前没有机器人原生的设计**（安全岛、为 VLA 优化的内存带宽）。
- Katouzian 在高通管的是手机、PC、XR，不是机器人和 IoT。他的到来说明 Intel 把物理 AI 当作"客户端芯片的新出口"来经营。

---

## 4. 从报表里能看到多少

| 问题 | 答案 | 证据 |
|---|---|---|
| 有没有单独披露机器人或边缘收入 | **没有**。只给 design win 数量 | 〔财报〕 |
| 第三方估计 | Zacks 称 Q2 边缘部署约占 CCPG 收入的 10%（官方文本里没看到） | 〔第三方〕，低置信 |
| 份额 | DIGITIMES 预测 2026 年 AI 机器人计算芯片：**NVIDIA 69%，Intel 11%**，高通 5%，AMD 2% ✔ | 〔第三方〕 |

**量级推算**〔推算〕：
- DIGITIMES 没公布这个市场的总规模。**假设**它在 10 亿–30 亿美元之间，Intel 11% 就是 1 亿–3 亿美元。
- Intel 2026 年全年收入约 600 亿美元级，机器人芯片**不到 0.5%**。作为参照，NVIDIA 边缘计算分部一个季度就是 82 亿美元（[nvidia_robotics/01](../nvidia_robotics/01_strategy_and_business.md)）。
- **结论：到 2028 年前，机器人业务不会影响 Intel 的财务表现，它是期权，不是业绩。**

---

## 5. 资产的"拆散"：过去两年 Intel 对机器人相关资产做了什么

| 资产 | 动作 | 时间 | 现在和 Intel 的关系 | 证据 |
|---|---|---|---|---|
| **RealSense**（深度相机） | 2025-07 分拆，融资 5,000 万美元 → **Cognex 以约 5 亿美元现金收购，2026-09-22 宣布，12-01 交割** ✔。人脸认证业务交割前分出去（RealSenseID） | 2025–2026 | 只剩间接关系（Intel Capital 曾跟投 A 轮，退出收益未查到） | 〔官方〕〔财报〕 |
| **Altera**（FPGA） | 51% 卖给 Silver Lake（估值 87.5 亿美元） | 2025-09 | Intel 持 49%。2026-09 传出秘密递交 IPO；10-28 发布 Agilex 2X，其中 Agilex 23 面向机器人、实时控制和功能安全 | 〔官方〕〔媒体〕 |
| **Mobileye** | Intel 持股 79.8%（2025-09）；Mobileye 收购人形机器人公司 **Mentee Robotics**（名义 9 亿美元，2026-02-03 交割）✔ | 2025–2026 | 并表子公司。增发股份后 Intel 持股约 77–78%〔推算〕。详见 [05](05_affiliates_training_foundry.md) | 〔财报〕 |
| **Intel Capital** | 2025-04 取消分拆 ✔；2026-12 Tan 宣布这支约 50 亿美元的基金改投高速互连、量子、先进材料、存储、电源、光学，**名单里没有机器人** ✔ | 2025–2026 | 保留在内部。已有机器人持仓：Figure（2025-09）、FieldAI、Dyna、Formant 等 | 〔媒体〕 |
| **小核产品线**（凌动、赛扬一类） | DIGITIMES 报道 Intel 在**评估退出**低毛利的小核产品线，可能把工业 PC 和 IoT 市场让给 Arm 和 AMD ✔（报道，Intel 未确认）；凌动 E3805/E3845、赛扬 J1900、凌动 x5-E8000 已发停产通知 ✔ | 2026 | 机器人小脑和工控板的存量基础之一，见 [02](02_onboard_hardware.md) 第 5 节 | 〔媒体〕 |

**我的判断**：
- **"感知 + FPGA + CPU"这套组合已经拆散了**：RealSense 卖了，Altera 只持少数股，Intel Capital 不再投机器人。Intel 在机器人上的筹码，基本只剩**自己的 x86 SoC 和软件栈**。
- 讽刺的是，这套组合故事现在由 AMD 在讲：X100 加 Kria 和 Xilinx FPGA（见 [04](04_customers_and_competition.md)）。
- 每一步单独看都合理（变现、去杠杆、聚焦），合起来就是**放弃做机器人的"系统供应商"，退回到"芯片供应商"**。

---

## 6. 和 NVIDIA 的关系：既是对手，也是供应商

| 方面 | 内容 | 证据 |
|---|---|---|
| 资本 | NVIDIA 50 亿美元入股，2025-12 交割 | 〔财报〕 |
| 合作产品 | x86 + RTX 小芯片的 PC SoC（传闻代号"Serpent Lake"，传 2028 年第一季度，两家未确认）；NVIDIA 定制的 NVLink Xeon（在做，无出货时间）。**截至 2026-10 没有联合产品出货** | 〔财报〕〔媒体〕〔未证实〕 |
| 数据中心 | Xeon 6 是 DGX B300 和 DGX Rubin NVL8 的主机 CPU（GTC 2026） | 〔官方〕 |
| 机器人 | 合作里**没发现机器人或边缘方向的内容** | — |
| 边缘 | 正面竞争：Panther Lake 对 Jetson Orin / Thor | — |

**我的判断**：
- 在机器人上，Intel 一边在边缘跟 NVIDIA 正面竞争，一边在训练集群里给 NVIDIA 供 CPU。
- 一个值得留意的变量：**如果 x86 + RTX 的 SoC 出了边缘或机器人版**，就会把 Intel 的实时控制存量和 CUDA 生态合到一颗芯片上，正好补上 Intel 最大的短板。但 NVIDIA 有 Thor，未必愿意自我蚕食。这一点目前**完全没有证据**，只能列为"未知的未知"。
