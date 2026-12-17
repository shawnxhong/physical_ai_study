# 05 关联资产、训练算力与代工

> 三件和"本体芯片"不同、但都影响 Intel 机器人机会的事：并表或参股的机器人资产；Intel 在机器人模型训练里的位置；代工和封装。
> 训练算力的台阶和各模型的 GPU·h 见 [nvidia_robotics/05](../nvidia_robotics/05_training_compute.md)，这里不重复。
> 证据标记同 [01](01_company_and_strategy.md)。

---

## 1. 关联资产

### 1.1 Mobileye 和 Mentee Robotics：Intel 并表范围内唯一的人形整机押注

| 事实 | 证据 |
|---|---|
| Mobileye 2026-01-06 宣布收购 Mentee Robotics（以色列人形机器人公司，Mobileye CEO Shashua 联合创立并任董事长，属关联交易），**2026-02-03 交割，100% 股权** ✔ | 〔官方〕〔财报〕 |
| 名义总价 **9 亿美元** ✔；约 6.12 亿现金加约 2,620 万股 Mobileye A 股；Intel 报表里的会计对价 6.37 亿；创始人的限制性股按收购后薪酬处理（未确认的薪酬成本 1.73 亿美元） | 〔财报〕 |
| Q3 2026 电话会：V3.2 在运行，**V4 进入最终设计，2028 年有限量产** ✔；没有披露收入、客户或部署。收购时说的"2026 年客户试点"没再提 | 〔财报〕 |
| **Mentee 用的是 NVIDIA**：MenteeBot V3 机载是双 Jetson AGX Orin〔第三方〕；Mobileye Q3 新闻稿写明用 NVIDIA Isaac 的仿真和 AI 计算平台〔官方〕 | 见左 |
| "改用 EyeQ6H"只有二手媒体的说法 | 〔未证实〕 |
| Mobileye 前三季度计提 **37.88 亿美元**非现金商誉减值 ✔（减值原因本次未核实） | 〔财报〕 |
| Shashua 2026-07 告知董事会，找到继任者后卸任 CEO、改任董事长 | 〔媒体〕 |
| Intel 持股：79.8%（2025-09 的 13G）；Mentee 增发后约 77–78% | 〔财报〕〔推算〕 |

**我的判断**：
- **这是期权，不是近期支柱**：量产在 2028 年，规模是"有限"；短期拉低 Mobileye 利润；CEO 交接加了不确定性。
- **一个尴尬的事实：Intel 并表的子公司做人形，用的是 NVIDIA 的芯片和仿真。** 这既说明 Intel 的机器人栈还不足以让自家人"吃自己的狗粮"，也说明 Intel 集团内部没有强制协同。
- 要看的信号：Mentee V4 的机载算力换成 Mobileye EyeQ 或 Intel 芯片，还是继续用 Jetson Thor。

### 1.2 RealSense：已经卖给 Cognex

| 事实 | 证据 |
|---|---|
| 2025-07 从 Intel 分拆，A 轮 5,000 万美元（一家半导体 PE 领投，Intel Capital、联发科跟投） | 〔官方〕 |
| 2026-06 Automate 发布 D585 Pro（自研第 5 代 SoC，预计 2027 年第一季度出货） | 〔官方〕 |
| **Cognex 2026-09-22 宣布以约 5 亿美元现金收购，12-01 交割** ✔；另有给员工的 RSU 4,500 万–5,500 万美元，现金留任最高 6,900 万 | 〔官方〕〔财报〕 |
| RealSense 2026 年预计收入 8,000–9,000 万美元，同比增长超过 50%；Cognex 估计机器人感知市场今天约 6 亿美元，2030 年约 16 亿 | 〔官方〕 |
| 份额口径：RealSense 自称 AMR 和人形深度相机的 60–80%（按台数）；按 Cognex 的口径只有约 13–15%（按收入）〔推算〕。两个定义不同，不能混用 | — |

**我的判断**：Intel 从机器人感知彻底退出。RealSense 卖给一家机器视觉公司，说明 3D 感知在被整合进"工业视觉平台"，而不是芯片公司的生态。

### 1.3 Altera：只剩 49%

- 2025-09 Silver Lake 收购 51%（估值 87.5 亿美元），Intel 持 49%；2026-09 传出秘密递交 IPO〔媒体〕。
- 2026-10-28 发布 Agilex 2X，其中 **Agilex 23 面向机器人、工业自动化和汽车的嵌入式计算、实时控制和功能安全**〔第三方〕；Agilex 5 能在可编程逻辑里跑 6 轴 FOC，已接入 NVIDIA Holoscan Sensor Bridge（[soc_realtime_fusion/04](../soc_realtime_fusion/04_realtime_control.md)）。
- **我的判断**：Altera 在机器人上更像 NVIDIA 生态的伙伴，而不是 Intel 的协同资产。对 Intel 来说主要是财务价值（IPO 变现）。

### 1.4 Intel Capital 和 Intel Labs

- Intel Capital 2025-04 取消分拆，保留在内部 ✔；2026-12 改投方向里没有机器人 ✔。已有持仓：Figure（2025-09 C 轮）、FieldAI、Dyna Robotics、Formant 等。
- Intel Capital 自己的观点（2026-11）：物理 AI 的机会正转向软件、数据和部署〔媒体〕。
- Intel Labs：2025–2026 年没查到有分量的具身 AI 成果。

---

## 2. 训练与数据中心：Intel 在机器人模型训练里的位置

| 环节 | Intel 的产品 | 在机器人训练里的实际角色 | 证据 |
|---|---|---|---|
| **训练加速器** | Gaudi 3（仍在售，HyperFRAME 称"商业牵引有限"，第三方估计 2026 年出货 8 万–12 万片，低置信）；Jaguar Shores（机架级，2027 年）；Falcon Shores 只作内部开发载体 | **没查到任何机器人或物理 AI 训练客户用 Intel 加速器** | 〔第三方〕〔媒体〕 |
| 推理加速器 | Intel GPU D 系列（原 Crescent Island）：风冷 PCIe，Xe3P，FP8 1.3 PFLOPS，350 W；内存从发布时的 160 GB 到"最高 480 GB"两种说法；计划 2026 年下半年送样、2027 年广泛供货，**送样未确认** | 数据中心推理，和机器人训练无关 | 〔媒体〕 |
| **主机 CPU** | Xeon 6 是 **DGX B300**（Xeon 6776P）和 **DGX Rubin NVL8** 的主机 CPU；NVIDIA 自家 Vera CPU 用在 NVL72 机架 | **只在 8 卡节点里有 Intel**；机架级 NVL72 用的是 NVIDIA 自家的 Grace / Vera | 〔官方〕 |
| 微调级算力 | Arc Pro B70（32 GB，949 美元）；Physical AI Studio | 理论上够 π0.5 一类模型做 LoRA 微调（openpi 要求 LoRA 22.5 GB 以上）〔推算〕；没查到实际案例 | 〔媒体〕〔推算〕 |
| 仿真和合成数据 | 没有 Omniverse 的对应物；Arc Pro 是工作站卡 | 基本缺席 | — |
| 战略表态 | Tan（2025-07）："On training I think it is too late for us"；Healy（2026-11）：不做预训练，预训练留在云端 | 主动退出 | 〔媒体〕 |

**对照 [nvidia_robotics/05](../nvidia_robotics/05_training_compute.md) 的五个台阶**：

| 台阶 | 典型规模 | Intel 能参与的方式 |
|---|---|---|
| 微调一个机器人模型 | 一台 8 卡服务器几小时 | Arc Pro 工作站、Physical AI Studio（小众） |
| 训练全身运动控制器 | 128 张卡跑几天 | 无（仿真和 RL 都在 NVIDIA 上） |
| 中等规模 VLA 预训练 | 2 万–7 万 GPU·h | 只有 DGX B300 / Rubin NVL8 里的主机 CPU |
| 前沿世界动作模型 | 1,000 张以上 GB300 | **基本没有**：GR00T 2 用 GB300 NVL72，CPU 是 Grace |
| 视频世界模型 | 数千张卡跑数月 | 同上；Figure 和 Nscale 签的 Vera Rubin 机架用 Vera CPU |

**我的判断**：
1. **Intel 在机器人训练上没有直接机会，也不应该讲这个故事。** 加速器已经退出，Tan 自己说了"太晚"。
2. **连"过路费"都在缩小**：越大的机器人训练集群越走 NVL72 这类机架级方案，CPU 用 NVIDIA 自家的 Grace / Vera。Xeon 只留在 8 卡节点里。DCAI 的 +78% 主要来自 agentic AI 带动的通用 CPU 需求，和机器人关系很小。
3. **唯一说得通的训练侧位置是微调**：给集成商和中小整机厂提供工作站级的微调和部署一体工具（Physical AI Studio + Arc Pro + 酷睿 Ultra）。规模小，但和 Intel 的"后训练 + 部署"定位一致。

---

## 3. 代工与封装：和机器人业务无关、但天花板最高的杠杆

| 事实 | 证据 |
|---|---|
| 18A 在量产，Panther Lake 用 18A，也是 Intel 当前的机器人主力平台 | 〔官方〕 |
| 2026-11-18 Tan 宣布第一个 18A-P 外部客户（未具名），称良率约 70%；另一分析师称约 80% | 〔官方口头〕〔第三方〕 |
| 14A：PDK 1.0 2027 年第一季度，2028 年量产，外部客户产品 2028–2029 年；10-K 写明拿不到重要外部客户可能暂停 | 〔财报〕 |
| **Tesla**：Musk 在 Tesla Q1 电话会说 Terafab 计划用 Intel 14A ✔；The Information 12-02 报道 Tesla 和 Intel 初步讨论**由 Intel 晶圆厂代工 Tesla AI 芯片**，作为 Terafab 延期的备份，没有条款 ✔；Intel 员工在协助评估 Terafab 的设备选型 ✔。"Intel 授权 14A 给 Terafab"只见于一家媒体 | 〔媒体〕 |
| Musk 说 **AI5 先给 Optimus**，车继续用 AI4；AI5 另由三星德州厂和台积电生产 | 〔媒体〕 |
| Apple 和 Intel 达成初步代工协议（WSJ，2026-05），两家未正式确认，量产要数年 | 〔媒体〕 |
| 封装：Microsoft 是首个公开的 EMIB 客户；Nikkei 12-16 报道 Microsoft、联发科、Cisco、Marvell 都确认了封装合作；槟城封装厂 2027-01 启用 | 〔媒体〕 |
| **没查到任何机器人或人形芯片公司在 Intel 18A / 14A 流片** | — |

**和政策的关系**：
- 11-19 的 BIS 规则（91 FR 74970）取消了代工厂对中资设计公司的自行核验通道（[soc_realtime_fusion/03](../soc_realtime_fusion/03_brain_soc_industry.md) 第 5.2 节）。这影响的是中国机器人芯片能不能在台积电造，**对 Intel 代工没有直接好处**，因为同样的限制也适用于 Intel。
- 美国的机器人 Section 232 公告把"激励在美国生产机器人及零部件的投资计划"列为可能的后续手段（见 [06](06_china_and_policy.md)）。如果落地，美国本土制造的机器人芯片可能受益。

**我的判断**：
1. **代工是 Intel 在物理 AI 上天花板最高的杠杆，但结果是二元的，而且和 Intel 的机器人部门无关。**
   - 如果 Tesla 把 AI5 / AI6 交给 Intel（或 Terafab 用 14A 并量产），Intel 就成了**西方量最大的人形机器人 Optimus 的大脑制造商**，这比 Intel 自己卖机器人芯片的收入大得多。
   - 但 14A 2028 年以后才上量，目前没有签字的晶圆订单。
2. **代工让 Intel 不必押注"谁的架构赢"**：不管机器人大脑最后是 NVIDIA、Tesla 自研、高通还是初创公司的芯片，只要在美国造、用先进封装，Intel 都有机会。这是"卖铲子给卖铲子的人"。
3. 这条路的风险是**代工的成败由大客户（Tesla、Apple、Microsoft）决定**，机器人只是 AI 芯片里的一个子类，不会单独撑起 14A。
