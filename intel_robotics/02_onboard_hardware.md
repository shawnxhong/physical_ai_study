# 02 本体硬件：产品线、在机器人里的位置、对手对照

> 芯片内部结构和"三层计算加一条安全线"框架见 [soc_realtime_fusion/01](../soc_realtime_fusion/01_framework.md)、[02](../soc_realtime_fusion/02_brain_soc_architecture.md)；这里只讲 Intel。
> 证据标记同 [01](01_company_and_strategy.md)。

---

## 1. 产品线总表

| 产品 | 定位 | 关键规格 | 状态 | 在机器人里用在哪 | 证据 |
|---|---|---|---|---|---|
| **酷睿 Ultra 第三代（Panther Lake）边缘版** | 当前主力 | 18A 计算芯粒，多芯粒；最多 16 核；Xe3 核显约 120 TOPS + NPU 5 约 50 TOPS，合计 **180 "平台 TOPS"**；可配 15–65 W（Gold Deck 标 25 W）；LPDDR5X / DDR5，带带内 ECC（IBECC）；TCC、TSN；**π0.5 文章里给的内存带宽 154 GB/s** | 嵌入式整机 2026 年第二季度开始上市 | 大脑（中等 AI）、小脑、**大小脑融合** | 〔官方〕 |
| 同上，工业 SKU | 工业和机器人 | 芯片级 −40~100°C；部分 SKU 标"工业条件下 10 年 100% 运行"；号称首次通过嵌入式和工业认证 | 同上 | 同上 | 〔官方〕 |
| Robinson Bay | 基于 Panther Lake 的机器人开发平台（软硬一体） | 规格、价格未公开 | 媒体称"已在销售"，官网没找到产品页 | 开发和样机 | 〔媒体〕 |
| Bartlett Lake | 全 P 核（Raptor Cove），Intel 7 工艺 | 11 个 SKU；TCC、TSN；去掉 E 核以降低抖动 | 2026 年发布 | 机器人和自动化控制器 | 〔媒体〕 |
| 凌动 x7000E / FE / RE | 控制器、PLC | FE 按 IEC 61508 设计；RE 支持 TCC、TSN | 在售 | 运动控制器、安全控制器 | 〔官方〕 |
| N 系列（N97、N150、N305） | 低价 x86 | — | 在售；**小核产品线有退出风险**（见第 5 节） | 中国人形的小脑（众擎 PM01 用 N97） | 〔媒体〕 |
| 锐炫 Arc Pro B70 / B60 / B570 | 独立显卡 | B70：32 GB，949 美元，367 INT8 TOPS，160–290 W；B60：24 GB，197 TOPS | B70 2026-03 发布 | 机身外挂或工作站；Circulus Pion 用 B70 做多模态推理 | 〔媒体〕 |
| **Nova Lake 机器人版** | 下一代 | 规格未公开 | **2027 年初** | — | 〔媒体〕 |
| **Razor Lake-AX** | 2028 年的机器人大脑 | **约 700 TOPS**（精度、功耗、内存、制程都没公布）✔；传闻 16 或 32 个 Xe3P 核、封装内 DRAM〔未证实〕 | **2028 年** | 高端人形大脑 | 〔媒体〕 |
| 至强 + 锐炫 | 边缘服务器 | — | 在售 | 工厂或园区的"边缘云脑" | 〔官方〕 |

**几点说明**：
- **180 TOPS 是 CPU、GPU、NPU 加起来的数**，NPU 单独约 50 TOPS，和上一代基本持平。和 Thor 的 2,070 FP4 TFLOPS 不能直接比（[onboard_chips/02](../onboard_chips/02_main_compute_soc.md) 第 3 节）。
- **Razor Lake-AX 更像"大 APU 兼做机器人"**：前身传闻是对标 AMD Strix Halo 的 Nova Lake-AX〔未证实〕。Jon Peddie 列了 Intel 还欠市场的六个答案：700 TOPS 的精度、功耗、内存容量、在哪代工、是否也卖给 PC、软件路线。
- "Nova Lake 也到 700 TOPS"是对原话的另一种读法，多数媒体认为 700 TOPS 只指 Razor Lake-AX。

---

## 2. 放进"三层计算加一条安全线"框架

| 层 | Intel 的方案 | 竞争力（我的判断） | 证据 |
|---|---|---|---|
| **大脑**（VLA、VLM，1–10 Hz） | Panther Lake 核显 + NPU；外挂 Arc 独显；2028 年 Razor Lake-AX | **中低**：中等模型够用，多模型并发或大 VLA 时 180 TOPS 和 154 GB/s 是短板 | 〔官方〕〔推算〕 |
| **上层小脑**（全身控制、MPC，0.5–1 kHz，实时 Linux） | 酷睿、凌动、N 系列 + PREEMPT_RT + TCC | **最强，是存量位置**。中国全尺寸人形普遍用 Intel CPU 做小脑（[soc_realtime_fusion/04](../soc_realtime_fusion/04_realtime_control.md)） | 〔媒体〕 |
| **大小脑融合**（一颗芯片） | Panther Lake：隔离 E 核跑实时控制，TCC 降低缓存、内存、电源管理带来的抖动，核显和 NPU 跑 AI | **主攻方向**。Oversonic RoBee 全部任务跑在一颗芯片上；Movensys 用软件运动控制器省掉独立控制器 | 〔媒体〕〔官方〕 |
| **关节层**（MCU、FOC、驱动） | 没有。Altera 的 FPGA 能做 6 轴 FOC，但 Intel 只持 49% | 无 | 〔官方〕 |
| **安全线** | Panther Lake 有 FSEDP 资料包和 Silicon Integrity（阵列/逻辑 BIST，白皮书列了 **Core Lockstep**，但 Panther Lake 上是否开放没查实）；凌动 x6000FE / x7000FE 按 IEC 61508 设计 | **弱到中**：没有芯片级 SIL，没有独立安全岛。唯一查到的已认证整机是 Nexcobot SCB100（凌动 x6427FE，IEC 61508 + ISO 13849-1）；**没查到通过认证的 Panther Lake 机器人产品** | 〔官方〕 |

**对比上一个专题的说法**：[soc_realtime_fusion/05](../soc_realtime_fusion/05_fusion.md) 把 Intel 归为"L3 单颗 SoC，同构核分区，没有独立实时岛"，这一点不变。新增的是：Intel 在用 FSEDP 和 Lockstep"加速认证"，但芯片本身没有 SIL。

---

## 3. 和对手的硬件对照（大脑级）

| | Intel Panther Lake（现在） | Intel Razor Lake-AX（2028） | NVIDIA Jetson Thor T5000 / T4000 | 高通 IQ10 | AMD X100 | 地瓜 S600 |
|---|---|---|---|---|---|---|
| AI 算力 | 180 平台 TOPS（NPU 约 50） | 约 700 TOPS（精度未知） | T5000 2,070 FP4 TFLOPS；T4000 1,200 FP4 | 700 TOPS 稀疏 / 350 稠密 | NPU 50 TOPS + 40 CU GPU | 560 INT8 TOPS（稀疏，稠密约 280） |
| CPU | 最多 16 核 x86 | 未知 | 14 / 12 核 Arm | 18 核 Oryon | 最多 16 核 Zen 5 | 18 核 A78AE + **6 核 R52+ 实时核** |
| 内存带宽 | 154 GB/s | 未知（传闻封装内 DRAM） | 273 GB/s | 270 GB/s 以上 | 273 GB/s | 约 205 GB/s |
| 实时 | TCC + PREEMPT_RT（应用核分区） | 未知 | 隔离 CPU 核 + Isaac OS | 原生 EtherCAT | Xen 虚拟化，没有实时核 | **片上实时岛** |
| 安全 | FSEDP，无芯片级 SIL | 未知 | IGX Thor 走认证路线 | SIL 3 子系统"在计划中" | 未知 | 车规血统 |
| 功耗 | 15–65 W | 未知 | 40–130 W / 70 W 起 | 未知 | 未知 | 约 80 W |
| 制造 | **Intel 18A（美国）** | 未知 | 台积电 | 台积电 | 台积电 | 受 11-19 代工规则影响 |
| 证据 | 〔官方〕 | 〔媒体〕 | [onboard_chips/02](../onboard_chips/02_main_compute_soc.md) | 同左 | 同左 | 同左 |

**怎么读这张表（我的判断）**：
1. **按内存带宽看，Panther Lake 比同代对手低约 40%**（154 对 205–273 GB/s）。VLA 在 batch=1 时主要受带宽限制，所以**这个差距比 TOPS 差距更说明问题**。
2. **Intel 唯一结构性的硬件优势是 x86 + 成熟的实时工具链**，外加美国本土制造（只有在客户在意芯片原产地时才算优势）。
3. **2028 年的 Razor Lake-AX 能不能翻盘，取决于三件事**：带宽是否到 273 GB/s 以上（封装内 DRAM 是个信号）；有没有独立安全岛；有没有工业级长期供货承诺。三样都没有的话，它就是"能跑机器人的大 APU"，不是机器人原生芯片。

---

## 4. 模组和整机生态

| 类型 | 厂商和产品 | 证据 |
|---|---|---|
| COM / 模组 | congatec（−40~85°C 的 Series 3 COM，2026-03）；凌华 Express-PTL（4P+8E+4LPE，−40~85°C），后续 COM-HPC-mPTL、SBC35-PTL、MXE-330 面向 AMR；研扬 CEXD-INTRBL 开放机器人开发系统（X7 358H，2026-04） | 〔媒体〕 |
| 加固机和控制器 | Premio 凌动 x7000 加固机（2026-06）；Future Robot 运动控制器（12 代酷睿、凌动 x7000E、N 系列可选） | 〔媒体〕 |
| 中国 | 信步 HB03（酷睿 Ultra 200 + 锐炫 B570）；智微智能同时供 NVIDIA、Intel、瑞芯微三种控制器；科通工业、神州数码的开发套件 | 〔官方〕〔媒体〕 |
| 注意 | **研华（Intel 的老工控伙伴）也是高通 IQ10 的早期伙伴** ✔ | 〔官方〕 |

**我的判断**：模组厂和 ODM 是"中立的结构洞"（[soc_realtime_fusion/03](../soc_realtime_fusion/03_brain_soc_industry.md)），它们会同时做 Intel、NVIDIA、高通的板子。Intel 在工控渠道上的历史优势，不会自动转成机器人份额。

---

## 5. 一个被低估的风险：Intel 自己的利润率纪律

| 事实 | 证据 |
|---|---|
| DIGITIMES（11-02）："Intel 退出低毛利工业芯片，把边缘 AI 市场让给 AMD 和 Arm 对手" ✔ | 〔第三方〕（付费文章，只见开头） |
| 2026-09 报道：Intel 在评估是否**完全退出**服务工业 PC、边缘计算和 IoT 的低毛利"小核"产品线（凌动、赛扬一类）；同时连续第三次给 PC CPU 涨价约 10% ✔ | 〔媒体〕（转引 DIGITIMES，Intel 未确认） |
| 凌动 E3805、E3845、赛扬 J1900、凌动 x5-E8000 已发停产通知，第三方开始接最后一次采购订单；行业惯例是 15 年生命周期，这次算突然 ✔ | 〔媒体〕 |
| 高通 2026-09 发布 Dragonwing Q-2390 / IQ-2390，明确瞄准 Intel 小核所在的那一档工业市场 | 〔媒体〕 |
| 36Kr：工控和 IoT 客户非常看重芯片 10 年持续供货，削减小核会动摇他们对 Intel 供货稳定性的信任 | 〔媒体〕 |

**我的判断**：
- **机器人小脑的存量，恰好建立在低毛利、长生命周期的工业芯片上**：N97、N305、凌动 x7000、12/13 代酷睿。Tan 的利润率纪律在 PC 和数据中心上是对的，**但在机器人和工控上直接削弱 Intel 最大的存量优势**。
- 受益者是 AMD（x86 兼容，迁移成本最低）和高通、联发科（Arm，集成度高）。
- 要看的信号：Intel 是否给机器人和工业 SKU 单独做长期供货承诺（10 年以上），还是让这块随小核一起退出。

---

## 6. 本体硬件的弱点（汇总）

| 弱点 | 说明 | 证据 |
|---|---|---|
| AI 算力 | 180 平台 TOPS，NPU 50 TOPS；700 TOPS 要等到 2028 年，Thor 有约两年窗口 | 〔第三方〕 |
| 内存带宽 | 154 GB/s，比同代对手低约 40% | 〔官方〕〔推算〕 |
| 安全 | 没有芯片级 SIL、没有独立安全岛，只有"可认证资料包" | 〔官方〕 |
| 供货 | 小核退出风险和老凌动停产，和工业客户的长期供货预期冲突 | 〔媒体〕 |
| NPU 好不好用 | 第三方集成（Viam）推理不走 NPU；Intel 自己的方案只把动作专家放到 NPU | 〔第三方〕 |
| 产品节奏 | 机器人芯片全部是 PC 芯片的衍生，跟着客户端的节奏走 | 〔推算〕 |

---

## 7. 我的判断

1. **Intel 在本体上能站住的位置是"小脑 + 中等 AI 合并到一颗芯片"**，主战场是 AMR、协作臂、服务机器人和中小人形，而不是高端人形大脑。
2. **2027 年是中端市场的硬仗**：Nova Lake 机器人版对上 NVIDIA 的 T3000 / T2000 和 Orin Nano 2（2027 年）、高通 IQ 系列、AMD X100、中国的 S600 和 RK3688。Intel 的差异化只有 x86 实时工具链和成本。
3. **2028 年 Razor Lake-AX 是唯一一次挑战高端的机会**，正好赶上"第一代机器人原生大脑芯片"那一年（[soc_realtime_fusion/02](../soc_realtime_fusion/02_brain_soc_architecture.md)），对手是地瓜下一代、Tesla AI6，以及 Thor 之后的 NVIDIA 产品。
4. **最大的内部风险不是技术，而是利润率纪律和机器人存量之间的冲突**（第 5 节）。
