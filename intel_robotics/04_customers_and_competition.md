# 04 客户与竞争

> 证据标记同 [01](01_company_and_strategy.md)。中国部分只列客户，结构性问题见 [06](06_china_and_policy.md)。

---

## 1. 谁在用 Intel，用在哪一层

| 客户 | 地区 | 类型 | Intel 的角色 | 具体方案 | 证据 |
|---|---|---|---|---|---|
| Oversonic RoBee | 意大利 | 人形（医疗、工业） | **大小脑融合** | 只用一颗酷睿 Ultra 第三代：语言、视觉、推理、运控都在上面 | 〔媒体〕 |
| Circulus Pion | 韩国 | 人形 | 小脑 + 感知，外加独显做大脑 | 酷睿 Ultra 第三代 + Arc Pro B70；另在酷睿 Ultra + RHEL 上为宇树 G1 做软件栈 | 〔媒体〕〔官方〕 |
| Movensys | 韩国 | 运动控制软件 | **用软件替代独立控制器** | WMX-ROS2 软件运动控制器跑在酷睿 Ultra 第三代上，OpenVINO + TCC | 〔官方〕〔媒体〕 |
| Sensory AI（Ella） | 美国 | 自动咖啡站 | 单芯片 | Sensory AI 说原来那块 GPU 比机器人其余部分加起来还贵 | 〔媒体〕 |
| Trossen Robotics | 美国 | 机械臂 | 测试中 | — | 〔媒体〕 |
| One AI | 韩国 | — | 首尔研讨会展出 | — | 〔媒体〕 |
| SAP 联合演示 | 德国 | 仓储 | IT/OT 打通 | 刻意不用 NVIDIA Isaac（[nvidia_robotics/06](../nvidia_robotics/06_ecosystem_and_competition.md)） | 〔官方〕 |
| 宇树 H1 / H2 | 中国 | 全尺寸人形 | **小脑** | H2 标配酷睿 i5 做运控（宇树自用），i7 做开发机，可选 Jetson；**G1 用瑞芯微 RK3588** | 〔官方〕〔媒体〕 |
| 加速进化 T1 | 中国 | 人形 | 小脑 | i7-1370P 做运控，AGX Orin 做感知 | 〔媒体〕 |
| 众擎 PM01 | 中国 | 人形 | 小脑 | N97 做实时运控 + Jetson Orin | 〔媒体〕 |
| 信步 HB03 | 中国 | 大小脑融合平台 | 融合 | 酷睿 Ultra 200 + 锐炫 B570；浙江人形机器人创新中心在上面验证过 | 〔官方〕 |
| 安努智能、富临精工 | 中国 | 工厂场景 | 融合 | 工博会发布的落地案例 | 〔官方〕 |
| 智微智能 | 中国 | 控制器 ODM | 多家之一 | 同时提供 NVIDIA、Intel、瑞芯微的控制器 | 〔媒体〕 |

**没查到 2026 年用 Intel 的证据**：优必选、智元（大脑用 Thor，小脑用"国产芯片"）、傅利叶、银河通用、乐聚、Agility、Apptronik、1X、Boston Dynamics、Universal Robots、斗山、Rainbow、NEURA（NEURA 公开说会用高通 IQ10）。

**规律（我的判断）**：
- **Intel 的客户是中小型整机厂和工业集成商**，作为"大脑"进入头部人形厂商的案例一个都没有。
- 在头部人形厂商里，Intel 的位置是**小脑**，而且这个位置在中国正被 Arm 和国产芯片替代（宇树 G1、智元）。
- 韩国是一个值得注意的据点：Circulus、Movensys、One AI，以及 10 月的首尔研讨会。

---

## 2. 份额数据

| 来源 | 口径 | 数字 | 证据 |
|---|---|---|---|
| **DIGITIMES**（2026-10-30） | 2026 年 AI 机器人计算芯片（预测） | **NVIDIA 69%，Intel 11%，高通 5%，AMD 2%** ✔ | 〔第三方〕 |
| Yole（经二手转引） | 2025 年机器人 SoC | NVIDIA 69%，中国厂商合计约 5% | 〔第三方〕 |
| Counterpoint（2026-10） | 人形机器人 AI 加速器 | NVIDIA 领先，**高通和 Intel 正在拿到 design win**；没给百分比 | 〔第三方〕 |
| MarketIntelo（低质量） | 2025 年物理 AI 边缘芯片 | NVIDIA 34.2%，高通 18.6%，Intel（含 Mobileye）11.3% | 〔第三方〕，低置信 |
| Intel 自述 | design win | 130 个（或"130 多家客户采用或测试"） | 〔财报〕 |

**怎么读（我的判断）**：
- 两个"69%"来自不同机构、不同年份、不同口径，可能一方引错了另一方。
- **Intel 的 11% 很可能主要是工业机器人和 AMR 里的 x86 控制器和小脑**，不应读成"人形大脑份额 11%"。Counterpoint 说 Intel 在人形上"还在拿 design win"，和这个解读一致。

---

## 3. 分层竞争

| 层 | Intel 的位置 | 主要对手 | 趋势 |
|---|---|---|---|
| **高端人形大脑**（500 TOPS 以上） | 2028 年前缺席 | NVIDIA Thor T5000 / T4000；高通 IQ10；AMD X100；地瓜 S600；Tesla AI5（自用） | NVIDIA 份额被稀释，但 Intel 不是受益者 |
| **中端"算控一体"**（AMR、协作臂、服务、中小人形） | **主攻**：Panther Lake → Nova Lake | 高通 IQ9 / IQ10、Dragonwing（研华也加入了）；AMD X100 + Kria；**NVIDIA T3000 / T2000 和 Orin Nano 2（2027 年）**；瑞芯微 RK3688；地瓜 S600 | 2027 年最拥挤 |
| **上层小脑（x86 运控板）** | **存量领先** | Arm：瑞芯微 RK3588（宇树 G1、智元灵犀 X2）；国产小脑芯片；AMD Ryzen Embedded（承接 Intel 小核退出的客户） | 被融合芯片和 Arm 两头挤 |
| **工控 IPC、PLC** | 强 | 高通 Q-2390 / IQ-2390、联发科（Arm）；AMD | Intel 的涨价和停产在加速流失 |
| **关节层** | 无 | TI、Infineon、ST、NXP、Renesas、兆易等 | 不相关 |
| **深度相机** | 已退出（RealSense 卖给 Cognex） | Cognex/RealSense、奥比中光、Stereolabs | 不相关 |
| **软件生态** | OpenVINO | CUDA + Isaac；高通 AI Hub + ROS；AMD ROCm + 机器人 SDK | NVIDIA 遥遥领先，其余三家处境相近 |

---

## 4. 主要对手的打法对照

| 公司 | 机器人上的打法 | 和 Intel 的关系 | 证据 |
|---|---|---|---|
| **NVIDIA** | 三台计算机；软件和模型送、硬件收钱；Thor 往下补 T3000 / T2000；Isaac OS 往小脑伸手 | Intel 的数据中心客户（Xeon 主机 CPU），也是边缘的正面对手 | [nvidia_robotics](../nvidia_robotics/README.md) |
| **高通** | "像做手机一样做机器人"：IQ10（700 TOPS，原生 EtherCAT，承诺 10 年以上供货，SIL 3 计划中）、参考设计、收购 Arduino；Figure 合作"定义下一代计算架构"；NEURA 是最明确的客户；加速进化是生态和早期伙伴（**没查到确定的 design win**）✔ | **最像 Intel 的对手**：同样是"单芯片 + 中端 + 工业渠道"；Intel 恰好挖了高通的 Katouzian | 〔官方〕〔媒体〕 |
| **AMD** | X100（CPU、GPU、NPU、FPGA 共享内存，称比 Thor T5000 快 3.4 倍）+ Kria 机器人套件 + Robotics Partner Network；Foundation 的军用人形 Phantom MK-2 用 X100 | **讲的是 Intel 原本能讲的"CPU + FPGA + AI"故事**；x86 兼容，是 Intel 小核退出的直接受益者 | 〔媒体〕 |
| **地瓜 S600** | 单芯片大小脑：18 核 A78AE + 6 核 R52+，32 路 PWM、12 路 CAN FD，**可以直接替代 x86 运控板**；20 多家人形厂商在用 | 在中国直接替代 Intel 的小脑位置 | 〔媒体〕 |
| **瑞芯微** | RK3588 管运动、RK182X 管大模型，快慢分离；RK3688 在路线图上 | 在中国低成本小脑上替代 Intel | 〔媒体〕 |

---

## 5. 我的判断

1. **Intel 是"第二名，但差得很远"**：11% 对 69%，而且这 11% 主要在存量的小脑和工控，不在增长最快的人形大脑。
2. **最直接的对手是高通，不是 NVIDIA。** 两家都在中端"单芯片 + 工业渠道"上竞争，高通有更高的 AI 算力（700 TOPS）、原生 EtherCAT、明确的 10 年供货承诺，还拉走了 Intel 的老伙伴研华。Intel 的优势只剩 x86 兼容和实时工具链。
3. **AMD 是 Intel 自己打开的缺口**：Intel 卖掉 Altera 多数股、可能退出小核，AMD 正好用"x86 + FPGA + AI"和 Ryzen Embedded 接住。
4. **2027 年中端会最拥挤**：NVIDIA 往下（T3000 / T2000、Orin Nano 2）、高通往上、中国芯片往外。Intel 需要在 2027 年 AMR 量产潮里拿到可以点名的头部客户，否则"130 个 design win"很难转成份额。
