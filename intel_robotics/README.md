# Intel 在机器人领域：现状与机会判断

> 整理日期：2026-12-17 ｜ 来源：联网检索，分三路并行（公司、训练与代工；本体硬件、软件与客户；关联资产、竞争与中国），关键事实我另外单独核对过（标 ✔）。
> 范围：Intel 在机器人（物理 AI）上的全部位置：本体芯片和软件、客户与竞争、关联资产（Mobileye / Mentee、RealSense、Altera）、训练算力、代工与封装、中国与政策；最后给出方向性判断。
> 和前几个专题的分工：芯片内部结构和"三层计算加一条安全线"框架见 [soc_realtime_fusion](../soc_realtime_fusion/README.md)；本体芯片全景见 [onboard_chips](../onboard_chips/README.md)；NVIDIA 的方案和训练算力台阶见 [nvidia_robotics](../nvidia_robotics/README.md)。这里只引用，不重复。

---

## 导航

| 文件 | 内容 |
|---|---|
| [01_company_and_strategy.md](01_company_and_strategy.md) | 2026 年 Intel 的公司状态；2025–2026 年怎么讲机器人；**组织：机器人在 CCPG 下隔两层**；报表里看不到机器人收入；**过去两年机器人相关资产的"拆散"**；和 NVIDIA 既竞争又供货 |
| [02_onboard_hardware.md](02_onboard_hardware.md) | 产品线（Panther Lake → Nova Lake → Razor Lake-AX）；放进三层框架；和 Thor、IQ10、X100、S600 的硬件对照；模组生态；**被低估的风险：小核退出** |
| [03_software_and_performance.md](03_software_and_performance.md) | 软件分层；OpenVINO Physical AI、Physical AI Studio、Robotics AI Suite；和 NVIDIA 栈逐层对照；**性能证据怎么读（π0.5 的 294 ms 对 Thor 优化后的 20–41 ms）** |
| [04_customers_and_competition.md](04_customers_and_competition.md) | 谁在用 Intel、用在哪一层；份额数据（DIGITIMES 11%）；分层竞争；**为什么最直接的对手是高通** |
| [05_affiliates_training_foundry.md](05_affiliates_training_foundry.md) | Mobileye / Mentee（用的是 NVIDIA）；RealSense 卖给 Cognex；Altera；**Intel 在机器人训练里的位置（基本缺席）**；**代工：Tesla 和 14A** |
| [06_china_and_policy.md](06_china_and_policy.md) | Intel 在中国机器人里的小脑存量；替代压力；中直机关采购清零；哪些管制卡 Intel；美国 Section 232 等政策 |
| [07_opportunity_judgment.md](07_opportunity_judgment.md) | **方向性判断**：机会地图、七条判断、两条轴的情景和概率、五个兑现条件、观察信号、对不同角色的含义、历史参照 |
| [08_unknowns_and_evaluation.md](08_unknowns_and_evaluation.md) | I1–I12 已知的未知；盲区；怎么读 Intel 的说法；三份尽调清单；12 道自测题 |
| [09_sources.md](09_sources.md) | 主要来源链接，以及我单独核对过的条目 |

---

## 1. 一页纸全景

```
             训练与仿真                      机器人本体                              周边与关联
────────────────────────────────────────────────────────────────────────────────────────────────
硬件      训练加速器：已退出（Gaudi 3         大脑：Panther Lake 180 平台 TOPS        Mobileye（约 78% 持股）
          边缘化；D 系列只做推理）            → Nova Lake 机器人版（2027 年初）        └ Mentee 人形：2028 有限量产，
          主机 CPU：Xeon 6 在 DGX B300 /      → Razor Lake-AX 约 700 TOPS（2028）✔      用 NVIDIA Jetson + Isaac
          Rubin NVL8 里；NVL72 用 Grace/Vera  小脑：酷睿 / 凌动 / N 系列 + TCC          RealSense：已卖给 Cognex ✔
          微调：Arc Pro B70 工作站            独显：Arc Pro B70                        Altera：只持 49%
软件      没有仿真平台、没有基础模型          OpenVINO Physical AI、Physical AI        Intel Capital：不再投机器人 ✔
          Physical AI Studio（后训练）        Studio、Robotics AI Suite（preview）、
                                              ECI 实时栈；中国具身 SDK
代工      ———————————————— 18A（Panther Lake）在量产；14A 2028 年；Tesla 在谈代工备份 ✔ ————————————————
────────────────────────────────────────────────────────────────────────────────────────────────
份额      无                                  AI 机器人计算芯片 11%（NVIDIA 69%）✔      —
位置      主动退出                            小脑存量 + 中端算控一体                   资产拆散，筹码只剩自家 SoC
```

---

## 2. 八个核心结论

1. **机器人是"客户端芯片的延伸"，不是独立的大赌注。**
   - 2026-05 把客户端部门扩成 CCPG（客户端计算与物理 AI），挖来高通老将 Katouzian ✔；机器人部门在 CCPG 之下隔了两层。
   - 芯片全部是 PC 芯片的衍生；软件主打"后训练 + 部署"；不做预训练、仿真和基础模型（[01](01_company_and_strategy.md)）。
2. **报表上看不见，量级很小。**
   - 没有单独披露机器人收入。DIGITIMES 给 Intel 2026 年 AI 机器人计算芯片份额 11%（NVIDIA 69%）✔。
   - 假设这个市场在 10 亿–30 亿美元，Intel 就是 1 亿–3 亿美元，不到 Intel 收入的 0.5%〔推算〕。**到 2028 年前它是期权，不是业绩**（[01](01_company_and_strategy.md) 第 4 节）。
3. **真正站得住的位置是"小脑"和"中端算控一体"，不是人形大脑。**
   - 中国全尺寸人形普遍用 Intel CPU 做小脑；海外客户是 Oversonic、Circulus、Movensys 这样的中小厂商，**没有一家头部人形用 Intel 做大脑**。
   - Panther Lake 的 AI 算力（NPU 约 50 TOPS）和内存带宽（154 GB/s，比同代对手低约 40%）撑不起高端人形；700 TOPS 的 Razor Lake-AX 要到 2028 年（[02](02_onboard_hardware.md)、[04](04_customers_and_competition.md)）。
4. **性能宣传要打折扣。**
   - Intel 称 π0.5 在 40 W 下 294 ms，"接近 Thor 的 287 ms" ✔，但双方用的都是没优化的 PyTorch。Thor 优化后约 20–41 ms ✔，快 7–14 倍；Intel 优化后的数字没公布。
   - Intel 真正扎实的是 CPU 侧的硬实时（TCC、PREEMPT_RT、EtherCAT），但 Panther Lake 上的抖动实测也还没公开（[03](03_software_and_performance.md) 第 4 节）。
5. **最大的内部风险是利润率纪律和机器人存量的冲突。**
   - DIGITIMES 报道 Intel 在评估退出低毛利的小核产品线（凌动、赛扬一类）✔，老凌动和 J1900 已发停产通知 ✔。
   - 机器人小脑和工控的存量恰好建立在这类长生命周期芯片上；受益者是 AMD（x86 兼容）和高通、联发科（Arm）（[02](02_onboard_hardware.md) 第 5 节）。
6. **机器人相关资产已经拆散，筹码只剩自家 SoC。**
   - RealSense 2026-12-01 被 Cognex 以约 5 亿美元收购 ✔；Altera 只持 49%；Intel Capital 不再投机器人 ✔。
   - 并表的 Mobileye 收购了人形公司 Mentee（9 亿美元）✔，但 Mentee 用的是 NVIDIA 的 Jetson 和 Isaac，量产在 2028 年 ✔。
   - "CPU + FPGA + AI"的系统故事现在由 AMD 在讲（[05](05_affiliates_training_foundry.md)）。
7. **训练端基本缺席，连"过路费"都在缩小。**
   - Tan 说训练"太晚了"；Gaudi 3 边缘化，D 系列只做推理。
   - Xeon 6 是 DGX B300 / Rubin NVL8 的主机 CPU，但越大的机器人训练集群越走 NVL72，CPU 用 NVIDIA 自家的 Grace / Vera（[05](05_affiliates_training_foundry.md) 第 2 节）。
8. **代工是天花板最高的期权，而且和机器人部门无关。**
   - Musk 称 Terafab 计划用 Intel 14A ✔；12-02 报道 Tesla 和 Intel 在谈由 Intel 代工 AI 芯片作为备份 ✔；AI5 先给 Optimus。
   - 如果谈成，Intel 就是 Optimus 大脑的制造商。但 14A 2028 年后才上量，目前没有签字的订单（[05](05_affiliates_training_foundry.md) 第 3 节）。

---

## 3. 方向性判断（摘要，全文见 [07](07_opportunity_judgment.md)）

**一句话：Intel 在机器人领域的机会是"中端单芯片 + 工业存量 + 代工期权"，不是"人形大脑 + 训练算力"。**

| 机会 | 方向 |
|---|---|
| 中端"算控一体"单芯片（AMR、协作臂、服务机器人、中小人形） | **主攻**，2026–2028 年窗口，胜算中高 |
| x86 小脑和工控存量 | **防守**：关键是给机器人 SKU 书面的 10 年以上供货承诺 |
| 工厂和园区边缘（IT/OT 打通） | 被低估，值得做 |
| 高端人形大脑 | **2028 年前不正面打**；Razor Lake-AX 必须做到机器人原生（带宽、安全岛、长期供货） |
| 代工与封装 | **期权，天花板最高**，结果二元 |
| 训练加速器、仿真、深度相机、关节芯片 | 放弃或已退出 |

**情景（主观概率）**：本体芯片业务"守住中端"约 55%、"进入高端"约 15%、"收缩为长尾"约 30%；代工拿到机器人相关大客户约 30%。**最可能的组合是"本体守住中端、代工没吃到机器人"（约 40%）：机器人对 Intel 是一个讲得通、但在报表上看不见的业务。**

**最近的检验节点**：CES 2027（2027-01-05 至 01-07）上 Nova Lake 机器人版的规格和客户。

---

## 4. 几个值得注意的信号（我的判断）

- **Intel 挖了高通的人来做物理 AI，而高通是它在机器人上最直接的对手。** 两家都在中端"单芯片 + 工业渠道"上竞争，高通的 IQ10 算力更高（700 TOPS）、原生 EtherCAT、承诺 10 年供货，还拉走了 Intel 的老伙伴研华。
- **Intel 集团内部做人形的子公司用 NVIDIA。** 这是 Intel 机器人栈成熟度最直白的注脚。
- **按台数最大的市场在中国，政策顺风在美国。** 中国的存量靠惯性，正在被 Arm 小脑、单芯片融合和采购导向侵蚀（中直机关 2026 年笔记本采购 Intel 清零 ✔）；美国的 Section 232 和 FCC 政策推动"非中国整机" ✔，但受益者是所有美国芯片公司。
- **Intel 在边缘和机器人业务上反复进出过**（Galileo、Edison、Joule；RealSense）。对机器人客户来说，长期供货承诺比任何性能指标都重要。
- **最大的"未知的未知"是 Intel 和 NVIDIA 的 x86 + RTX SoC**：如果出了边缘或机器人版，就会把 x86 实时存量和 CUDA 生态合到一颗芯片上，整个判断都要重做。目前没有任何证据。

---

## 5. 可信度说明

- **检索方式**：
  - 三路检索的网页抓取（WebFetch）**被拦截**，按规则没有绕过，所以内容几乎都来自**搜索结果摘要**，没有读到财报、电话会、官方文档的原文。
  - 每路设了搜索上限（24、24、18 次），三路都用满；我自己用了 15 次做核对，合计约 81 次。
- **我单独核对过的（✔）**：
  - Q3 2026 的分部收入、外部代工收入和 Q4 指引；
  - CCPG 成立和 Katouzian 的任命；
  - DIGITIMES 的份额数字；DIGITIMES 关于退出低毛利工业芯片和小核产品线的报道；老凌动停产；
  - Cognex 收购 RealSense；Mobileye 收购 Mentee、2028 年有限量产、商誉减值；
  - 230 亿美元增发和股东诉讼；Intel Capital 的取消分拆和改投方向；
  - π0.5 的 294 ms 对 287 ms 及其口径，以及 Thor 优化后的数字；
  - Tesla 和 Intel 的代工谈判报道；Section 232 机器人公告；
  - Razor Lake-AX 路线图和 Intel 对 AMR、人形量产时间的预期；
  - 高通 IQ10 和加速进化的关系；中直机关采购结果。
- **核对中纠正的**：检索代理报告"Intel Capital 2026-12 取消分拆"，实际是 **2025-04 就取消了**，2026-12 是 Tan 回顾这个决定并宣布新的投资方向。
- **口径冲突**：各篇都列出了。比如"130"指 design win 还是客户；π0.5 的三套倍数；Mentee 的四个价格数；RealSense 的份额（按台数还是按收入）；两个"69%"；Healy 的头衔。
- **我自己的推算和判断**都标了"〔推算〕"或"我的判断"，包括机器人收入的量级、内存带宽差距、情景概率。[07](07_opportunity_judgment.md) 整篇是判断。历史参照（Galileo、Edison、Joule、RealSense 收缩）来自我的背景知识，这次没有重新核对。
- **对前几个专题的补充**：
  - [onboard_chips/04](../onboard_chips/04_sensing_comm_power_safety.md) 和 [L1_hardware/04](../L1_hardware/04_sensing.md)：RealSense 已被 Cognex 收购。
  - [soc_realtime_fusion/05](../soc_realtime_fusion/05_fusion.md)：Panther Lake 的功能安全从"没找到安全认证"更新为"有 FSEDP 资料包和 Silicon Integrity，但没有芯片级 SIL"。
  - [soc_realtime_fusion/07](../soc_realtime_fusion/07_unknowns_and_evaluation.md) 的 F10（独立的中央运控芯片会不会消失）：补上 Intel 小核退出评估、Movensys 软件控制器、Arm 小脑替代这三条证据。
