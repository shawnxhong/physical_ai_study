# NVIDIA 机器人专题 · 06 生态、竞争与中国

> 整理日期：2026-12-17 ｜ 索引：[README.md](README.md)
> 本体芯片的竞争格局已写在 [onboard_chips/06](../onboard_chips/06_industry_landscape.md) 和 [soc_realtime_fusion/03](../soc_realtime_fusion/03_brain_soc_industry.md)，这里从 NVIDIA 的视角看整条链。

---

## 1. 生态：谁在用 NVIDIA 的哪一部分

| 地区 | 公司和所用部分 | 证据 |
|---|---|---|
| **美国** | Boston Dynamics：Thor、Isaac Lab、GR00T，**同时用 Gemini Robotics**；Agility：IGX Thor + Halos；Figure：用 Cosmos、Isaac Sim / Lab 开发，训练算力签给 Nscale 的 Vera Rubin；1X、Apptronik（GR00T 和 Gemini 两套都用）、Skild、Field AI、Serve、Caterpillar、GXO | 〔官方〕〔媒体〕 |
| **中国** | 宇树（G1 用 Orin，H2 用 Thor，也有不用 Jetson 的版本）、智元（Thor，采用 GR00T N 系列）、银河通用、优必选（Thor，同时接华为昇腾）、众擎、傅利叶、小鹏。**至少 14 家中国公司用过 NVIDIA 机器人平台的组件** | 〔媒体〕〔第三方〕 |
| **欧洲** | NEURA（GR00T、Thor，同时用 Qualcomm IQ10）、Agile Robots（第二款参考人形）、Humanoid（英国，Isaac OS 早期用户）、ABB、KUKA、Universal Robots、Franka、Hexagon、Sereact、Siemens、Schaeffler | 〔官方〕〔媒体〕 |
| **日本** | FANUC、Yaskawa、川崎、富士通等；22 家公司"有意加入" Cosmos 联盟（2026-07） | 〔媒体〕 |
| **韩国** | 现代（DGX、Omniverse、Cosmos、DRIVE Thor；5 万颗 Blackwell 的物理 AI 集群）；三星（Thor、RTX PRO）；LG（基于 GR00T 自研人形模型）；斗山（把 Isaac、Cosmos、Newton、Thor 集成进自己的机器人系统）；RLWRLD | 〔官方〕〔媒体〕 |

**工业伙伴**：
- **Siemens**（2026-01）：共建"工业 AI 操作系统"，首个试点是 Erlangen 电子工厂〔官方〕。
- **FANUC、ABB、Yaskawa、KUKA**（2026-03）：合计装机 200 万台以上，把 Omniverse 和 Isaac 集成进产品，控制器里用 Jetson〔官方〕。
- **Mega 蓝图**（2025-10）：工厂数字孪生；Foxconn、Toyota、TSMC 等在用；2026 年的进展没找到〔官方〕。

**一个规律**：几乎所有头部整机厂都在用 NVIDIA 的**某一部分**，但很少有人**全栈只用 NVIDIA**。最常见的组合是：训练和仿真用 NVIDIA，模型自研或用 Google，本体芯片多家供应。

---

## 2. 竞争：按层看

| 层 | NVIDIA 的产品 | 主要对手 | 威胁程度（我的判断） | 证据 |
|---|---|---|---|---|
| **训练** | DGX、GB300、Vera Rubin | Google TPU（DeepMind 自用）；国产算力（中国）；AMD MI 系列（机器人公司里很少见到） | **低（西方）／高（中国，因为管制）** | 〔论文〕Gemini Robotics 用 TPU |
| **仿真** | Omniverse、Isaac Sim / Lab、Newton | MuJoCo 和 MuJoCo-Warp（DeepMind）、mjlab、Genesis | **中**：物理仿真有开源替代，但 Newton 本身就和 DeepMind 合建；带光追的传感器仿真和生成式数据增强仍是 NVIDIA 独有 | 〔官方〕 |
| **基础模型** | GR00T、Cosmos | **Google Gemini Robotics**（ER 1.6、Gemini Robotics 2）、PI 的 π 系列、Skild、Generalist、国内各家 VLA | **高**：这一层竞争最激烈，NVIDIA 的模型是开放的，本身也不直接赚钱 | 〔媒体〕 |
| **本体芯片** | Jetson Thor、IGX Thor | Qualcomm IQ10、AMD Ryzen AI Embedded、Intel Core Ultra、地瓜 S600、辉羲、黑芝麻、Tesla AI5（自用） | **中到高**：2025 年 NVIDIA 占 69%，但份额会被稀释 | [soc_realtime_fusion/03](../soc_realtime_fusion/03_brain_soc_industry.md) |
| **本体软件和安全** | Isaac ROS、Isaac OS、Halos | ROS 2 生态、整机厂自研中间件、QNX、Wind River | **低到中**：Halos 拿到了认证，先发优势明显 | 〔官方〕 |

几个具体动向：
- **Google DeepMind 抢的是 GR00T 的位置，不是 Thor 的位置。** 它的合作方（Apptronik、Boston Dynamics、Agility、Agile Robots）大多同时在用 NVIDIA 的算力和仿真。
- **Qualcomm** 想复刻它在手机上的参考设计打法（Forbes，2026-12-16）〔媒体〕；IQ10 已有 Booster、VinMotion、NEURA 等客户〔媒体〕。
- **AMD** 拿下了 Foundation 的 Phantom 人形（2026-07），对方称推理快 2.5 倍，但没公开测试方法〔媒体〕。
- **Intel**：SAP 和 Intel 的仓储项目刻意不用 Isaac；Counterpoint 认为人形大脑正从"GPU 一家独大"转向多种架构〔媒体〕。
- **黄仁勋的离任风波**（11 月）被一些媒体解读为"机器人公司摆脱 NVIDIA 依赖的理由"〔媒体〕，但没看到实际的客户流失案例。

---

## 3. 锁定有多强：按层看

| 层 | 锁定机制 | 换掉的成本 | 有没有人换过 |
|---|---|---|---|
| 训练 | CUDA、NCCL、整个 PyTorch 生态；大集群的交付能力 | **很高**：西方几乎没有现成替代 | 只有自带芯片的公司（Google、Tesla 部分） |
| 数据工厂 | Cosmos 模型、Omniverse 渲染、OSMO | 高：没有第二家提供完整的管线 | 没看到 |
| 仿真 | Isaac Lab 的任务接口；SimReady 资产 | **中**：Isaac Lab 3.0 已经支持换物理后端，NVIDIA 主动降低了锁定 | 有人用 MuJoCo、mjlab |
| 模型 | 权重开放 | **低**：可以移植到别的芯片 | 有人把 GR00T N1.7 移植到 Tenstorrent |
| 本体推理 | TensorRT、CUDA 统一架构、Edge-LLM | 中：要重新量化和优化，动作头可能要简化 | Foundation 换 AMD；NEURA、优必选双供应 |
| 本体安全 | IGX + Halos 的认证 | **很高**：整机的安全论证建在上面，换芯片要重新认证 | 还没有，Halos 刚拿到证书 |

**我的判断**：NVIDIA 的锁定是"两头硬、中间软"。
- 两头：训练端（CUDA 加集群）和安全端（认证）都很难换。
- 中间：模型和仿真它主动开放，本体推理也已经出现了替代者。
- 所以整机厂最现实的策略是"训练留在 NVIDIA，本体多家供应"，这和汽车行业的做法一样。

---

## 4. 风险清单

| 风险 | 内容 | 证据 |
|---|---|---|
| **中国** | 中国占人形出货 95% 以上（另一口径 97%）；Jetson 管制在讨论中；训练端已经被切断大半 | 见第 5 节 |
| **大客户自研** | Tesla 用 AI5；Google 用 TPU；Figure 的本体芯片说法不一 | 〔媒体〕 |
| **模型竞争** | Gemini Robotics 等闭源模型在能力上可能领先；GR00T 2 的权重和许可迟迟未定 | ✔ |
| **价格和内存** | Thor 涨价约 67%；LPDDR5X 涨价 | 〔官方〕 |
| **参考整机的供应链** | 第一款参考人形用宇树本体；宇树被五角大楼列入 1260H 清单；中国 12-29 起管制足式机器人出口 | ✔〔媒体〕 |
| **公司治理** | 11 月黄仁勋辞职又复职；新设出口合规监督委员会 | ✔ |
| **收入口径** | "物理 AI"没有定义，外界很难判断机器人业务的真实规模 | ✔ |

---

## 5. 中国：最大的结构性矛盾

### 5.1 现状

| 环节 | 状态 | 证据 |
|---|---|---|
| **本体芯片（Jetson / Thor）** | 性能低于出口管制门槛，**目前不需要许可，可以自由销售** ✔ | ✔ |
| 美方是否要管 Jetson | 2026-11 下旬起，国家安全委员会、FCC 和部分国会议员在讨论是否把 Jetson 纳入管制；**型号和门槛都没定，报道未经证实** ✔。导火索是中国军方采购 Jetson 的研究（Jamestown 基金会分析了 5,000 多篇论文和采购记录；WSJ 12 月报道） | ✔〔媒体〕 |
| 训练用数据中心 GPU | Blackwell、Rubin 禁售；H200 已停发；境外云的路也在 11-19 被堵 | ✔（[05](05_training_compute.md) 第 9 节） |
| 对 NVIDIA 的依赖 | 智元员工在 CES 2026 上称 NVIDIA 芯片"不可替代"〔媒体〕；宇树、优必选、傅利叶、智元在 Omniverse 和 Isaac 里训练〔第三方，弱〕 | 〔媒体〕 |
| 去 NVIDIA 化 | 国产电子架构联盟（2026-04 成立，09 月扩容，摩尔线程和智元加入）；智元、优必选和国产芯片厂合作；地瓜 S600 融了 4 亿美元 | 〔媒体〕 |
| 双边的反向管制 | 美方：五角大楼 2026-06 把宇树列入 1260H 清单；FCC 2026-07 把外国产移动机器人列入"受管控清单"。中方：**商务部和海关总署 11-30 宣布管制高性能足式和轮足机器人、一体化关节及相关软件出口，12-29 生效** ✔ | ✔〔媒体〕 |

### 5.2 我的判断

- **矛盾的结构**：机器人主要在中国造，NVIDIA 的本体芯片大量卖给中国厂商；但训练端，中国公司已经很难合法用上最新的 NVIDIA 算力。
- **短期**：中国机器人公司是"本体用 NVIDIA，训练用存量卡和国产卡"。由于策略模型的训练规模小，这在 2026–2027 年还撑得住。
- **中期的两个变量**：
  1. 美方是否管 Jetson。如果管，Thor 出货的大头会消失，国产大脑芯片会加速（但国产芯片又受 11-19 代工规则约束，见 [soc_realtime_fusion/03](../soc_realtime_fusion/03_brain_soc_industry.md)）。
  2. 机器人模型是否全面转向世界模型路线。如果转，训练端的算力差距会变成能力差距。
- **对 NVIDIA**：失去中国本体市场，影响的是 Jetson 的出货量，对总收入影响有限；但会让中国形成一套从训练到本体都不用 NVIDIA 的机器人栈，长期失去这个最大的机器人市场。

---

## 6. 情景（2027–2030，我的判断）

| 情景 | 条件 | NVIDIA 在机器人上的位置 |
|---|---|---|
| **A. 汽车剧本重演**（我认为最可能） | 本体芯片份额被高通、国产、自研稀释到一半以下；训练端保持主导 | 机器人收入主要来自训练和仿真，本体端是"之一" |
| **B. 全栈标准** | Isaac OS 和 Halos 被大量量产机型采用；GR00T / Cosmos 成为默认底座；Jetson 不受管制 | 像 PC 时代的 Wintel，本体和训练两头都拿 |
| **C. 两极割裂** | 美方管制 Jetson，中国形成独立的机器人栈；西方市场的量起不来 | 西方的训练端仍是 NVIDIA 的，但最大的机器人市场整体流失 |

**要看的信号**：
- 对华 Jetson 管制是否落地，按什么门槛。
- Isaac OS 有没有进入量产机型；v1.0 的时间。
- GR00T 2 的权重和许可。
- Figure、Tesla 的本体芯片选择；Qualcomm IQ10 的量产客户名单。
- NVIDIA 会不会公布"物理 AI"收入的定义，或者单独披露机器人。
- 下一代 Thor（或者 Rubin 架构的机器人芯片）什么时候宣布。

---

## 7. 对不同角色的含义

| 角色 | 含义 |
|---|---|
| **做机器人整机或部署** | 训练和仿真用 NVIDIA 几乎是默认选项，成本也不是问题；本体芯片要准备第二供应商；如果要做安全认证，尽早决定是否走 IGX + Halos，因为这一步的锁定最强 |
| **做机器人模型** | GR00T 和 Cosmos 是免费的起点，但它们也是 NVIDIA 的竞品；世界模型路线要上千张最新卡，算力预算要按"持续集群"而不是"一次训练"来算 |
| **看产业或投资** | NVIDIA 的机器人收入主要在训练端，本体端的份额变化不太影响它的总收入；"物理 AI 250 亿美元"这个数字的口径不清楚，不能直接当成机器人收入；中国的政策是最大的变量 |
