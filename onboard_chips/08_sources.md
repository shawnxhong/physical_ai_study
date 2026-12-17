# 机器人本体芯片 · 08 主要来源

> 整理日期：2026-12-09 ｜ 索引：[README.md](README.md)
> 下面是检索中用到的主要链接，不是全部。厂商页面上的数字是厂商自己的口径；投行和研究机构的数字大多是二手转述。arXiv 编号按检索结果原样抄录。

---

## 主控 SoC

| 主题 | 链接 |
|---|---|
| Jetson Thor 系列数据手册 | https://developer.nvidia.com/downloads/assets/embedded/secure/jetson/thor/docs/jetson-thor-series-modules-datasheet_ds-11945-001.pdf |
| Jetson 2026 年 7 月涨价 | https://www.cnx-software.com/2026/07/22/nvidia-increases-the-price-of-jetson-modules-and-devkits-by-up-to-101/ ；https://videocardz.com/newz/nvidia-raises-jetson-prices-by-up-to-101-agx-thor-now-costs-5499 |
| Jetson T3000 / T2000 | https://connecttech.com/jetson-t3000-t2000-launch/ ；https://wccftech.com/nvidia-jetson-thor-t3000-t2000-unveiled-for-physical-ai-powering-humanoids-robotics/ |
| NVIDIA Halos for Robotics / IGX Thor | https://nvidianews.nvidia.com/news/nvidia-announces-halos-for-robotics-the-industrys-first-full-stack-safety-system-for-physical-ai ；https://developer.nvidia.com/blog/inside-nvidia-halos-for-robotics-a-full-stack-functional-safety-system-for-physical-ai/ |
| GR00T N1.7 在 Thor 上的推理 | https://www.jetson-ai-lab.com/tutorials/groot_n17_on_thor/ |
| 高通机器人平台（CES 2026，含与 Figure 的合作） | https://www.qualcomm.com/news/releases/2026/01/qualcomm-introduces-a-full-suite-of-robotics-technologies-power |
| 高通 IQ10 产品简介 / 参考设计 | https://docs.qualcomm.com/doc/87-A2811-1/87-A2811-1_REV_B_Qualcomm_Dragonwing_IQ10_Series_Platform_Product_Brief.pdf ；https://www.edge-ai-vision.com/2026/06/introducing-the-qualcomm-dragonwing-iq10-rrd-a-full-stack-robotics-reference-design/ |
| AMD Ryzen AI Embedded X100 | https://www.eetimes.com/amd-challenges-gpu-centric-architectures-as-it-takes-aim-at-nvidia-in-robotics/ |
| Intel 机器人战略 | https://www.forbes.com/sites/johnkoetsier/2026/11/11/intel-robotics-is-key-strategic-focus-going-forward/ |
| Tesla AI5 进 Optimus | https://www.fool.com/investing/2026/11/30/elon-musk-says-teslas-ai5-chips-are-headed-for-optimus-thats-a-bigger-deal-for-shareholders-than-it-sounds/ |
| 小鹏图灵 / IRON | https://www.globenewswire.com/news-release/2026/11/25/3410455/0/en/xpeng-unveils-turing-physical-ai-architecture-and-debuts-advanced-general-purpose-humanoid-robot-iron.html |
| 地瓜 S600 / S100 | https://cn.d-robotics.cc/rdks600 ；https://d-robotics.github.io/rdk_doc/en/rdk_s/Quick_start/hardware_introduction/rdk_s100/ ；https://www.qbitai.com/2025/11/355297.html |
| 辉羲 R1 与智元 G2 | https://www.huxiu.com/article/4904648.html ；https://www.sohu.com/a/1092979352_120741796 |
| 黑芝麻 A2000 | https://www.blacksesame.com/static/upload/file/BlackSesameTechnologies_CorporateIntro_EN.pdf |
| 后摩 M50 | https://houmoai.com/60/ProductType.html |
| 国产机器人芯片的机会（含 Yole 69% / 5%） | https://autonews.gasgoo.com/articles/news/will-robots-create-new-opportunities-for-chinas-domestic-chipmakers-2130139183649579009 |
| Figure Helix 02（机载计算） | https://www.figure.ai/news/helix-02 |
| 宇树 G1 开发者文档 | https://support.unitree.com/home/en/G1_developer |
| VLA 在边缘硬件上的性能（VLA-Perf / VLA-HWBench） | https://arxiv.org/pdf/2602.18397 ；https://arxiv.org/pdf/2610.34717 |
| MolmoAct 在 Orin / Thor 上的对比（带宽瓶颈） | https://www.alphaxiv.org/abs/2603.02271 |
| MERICS 具身 AI 报告 | https://merics.org/sites/default/files/2026-04/MER-RZ-Report-Embodied-AI-260422-Web.pdf |

## 控制、驱动、感知、通信、电源、安全

| 主题 | 链接 |
|---|---|
| ST 人形关节电机控制架构 AN6569 | https://www.st.com/resource/en/application_note/an6569-motor-control-architectures-for-humanoid-robot-joints-stmicroelectronics.pdf |
| TI 人形关节参考设计 | https://www.ti.com/tool/TIDA-010979 ；https://www.ti.com/tool/TIDA-010936 ；https://www.ti.com/lit/ml/sprpen1/sprpen1.pdf |
| Infineon 人形产品组合 | https://www.infineon.com/dgdl/Infineon-Humanoid_robots-ApplicationPresentation-v04_00-EN.pdf?fileId=8ac78c8c9625080601967c3bdf8c4eb4 |
| Renesas 人形机器人方案 | https://www.renesas.com/en/applications/industrial/robotics/humanoid-robots |
| 兆易 GD32H77R / GD32F50M | https://www.gigadevice.com.cn/about/news-and-event/news/gd32-mcu-embodied-intelligence ；https://www.ne-time.cn/web/article/39339 |
| 先楫 HPM6E00 EtherCAT | https://www.hpmicro.com/service-support/technical-articles/263 |
| EPC GaN 关节参考设计 | https://www.powerelectronicsnews.com/epc-launches-industry-first-gan-based-reference-design-for-humanoid-robot-motor-joints/ |
| 英诺赛科中期报告（人形 GaN 出货） | https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0828/2026082803672.pdf |
| 新洁能：人形 MOSFET 用量 | https://www.ncepower.com/en/pdy/429.html |
| Allegro 面向物理 AI 的产品 | https://www.allegromicro.com/en/about-allegro/newsroom/press-releases/2026/power-and-precision-sensing-to-enhance-physical-ai |
| 人形半导体栈（颗数估算） | https://semiconductorx.com/humanoid-semiconductor-stack.html |
| 禾赛（机器人激光雷达出货） | https://www.sec.gov/Archives/edgar/data/0001861737/000110465926098050/tm2623467d1_ex99-1.htm |
| Holoscan Sensor Bridge | https://nvidia-holoscan.github.io/sensor-bridge/ |
| Renesas 人形 BMS 白皮书 | https://www.renesas.com/en/document/whp/high-performance-battery-systems-next-generation-humanoid-robots |
| 人形 STO 与受控下蹲的研究 | https://arxiv.org/pdf/2611.15928 |
| TI 功能安全 MCU（AM261x SIL 3） | https://www.ti.com/lit/ab/slla659a/slla659a.pdf |

## 产业结构与政策

| 主题 | 链接 |
|---|---|
| TI 2026 年第三季度财报会（每台人形 500–1,000 美元） | https://www.fool.com/earnings/call-transcripts/2026/10/21/texas-instruments-txn-q3-2026-earnings-call-transcript/ |
| Infineon 与 NVIDIA 合作（每台约 500 美元） | https://www.infineon.com/press-release/2026/infxx202603-073 |
| ST：人形机器人 | https://blog.st.com/humanoid-robots-building-a-workforce/ |
| Goldman Sachs 人形预测（二手转述） | https://247wallst.com/investing/2026/09/14/goldman-sachs-just-supercharged-its-humanoid-robot-prediction-5x-to-6-5-million-by-2035/ |
| Cestrian：机器人半导体机会（含 UBS 拆分） | https://www.cestriancapitalresearch.com/robotics-the-coming-semiconductor-opportunity/ |
| Micron：人形内存需求 | https://wccftech.com/dont-expect-cheaper-memory-even-if-the-ai-bubble-pops-micron-says-each-humanoid-robot-would-need-over-200-gb-of-dram-and-multiple-terabytes-of-nand/ |
| Counterpoint：人形 DRAM 需求 | https://247wallst.com/investing/2026/10/27/humanoid-robots-could-need-20-times-more-memory-chips-by-2030/ |
| SemiAnalysis "A Brain Too Big to Carry" | https://newsletter.semianalysis.com/p/a-brain-too-big-to-carry-on-device |
| Arm Physical AI 事业部 | https://siliconangle.com/2026/01/07/chip-designer-arm-targets-robotics-new-physical-ai-business/ |
| 地瓜机器人融资 | https://www.tmtpost.com/8144105.html |
| 曦选创智融资 | https://www.nbd.com.cn/articles/2026-11-13/4646819.html |
| 美方讨论管制 Jetson（转述路透社） | https://longbridge.com/en/dolphin/post/45465966 ；https://en.sedaily.com/world/2026/11/30/us-robot-makers-caught-in-crossfire-of-washington-beijing |
| 中方足式机器人与关节出口管制 | https://www.scmp.com/tech/tech-war/article/3376332/china-imposes-new-robot-export-controls-tech-rivalry-us-intensifies |
| 工信部人形机器人标准体系 | https://www.caa.org.cn/article/207/6137.html |
| 北京 2026–2028 年行动方案 | https://www.21jingji.com/article/20261112/herald/1138414ad341e130dbb5f7c180d1eb14.html |
