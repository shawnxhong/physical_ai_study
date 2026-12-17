# 主 AI SoC · 实时控制 · 大小脑融合 · 08 主要来源

> 整理日期：2026-12-10 ｜ 索引：[README.md](README.md)
> 下面列的是主要链接，不是全部。**检索代理的网页抓取全部被拦截，我们没有绕过**，所以这些链接的内容大多只看到了搜索结果摘要，没有打开原文。标了 ✔ 的条目是我单独检索核对过的。
> 上一个专题的来源见 [onboard_chips/08](../onboard_chips/08_sources.md)，重复的不再列出。

---

## 我单独核对过的（✔）

| 主题 | 链接 |
|---|---|
| BIS 11-19 规则；台积电、三星暂停部分中国订单 | https://casrai.org/news/tsmc-samsung-suspend-china-chip-shipments-bis-rule-2026 ；https://www.neoteo.com/en/tsmc-reportedly-halted-some-china-linked-chip-orders-after-new-us-rule ；https://wisevoter.com/world/2026/12/08/tsmc-samsung-pause-china-automotive-chips ；https://www.vlsi.kr/en/bis-remote-access-rule-en/ |
| 黄仁勋辞职与复职（SEC 8-K） | https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000082/nvidiaannouncesceotransiti.htm ；https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000090/nov23pressrelease.htm |
| IGX Thor 获 IEC 61508 认证 | https://roboticsdaily.robotshop.com/capsules/nvidia-halos-igx-thor-iec61508-2026-12/ ；https://www.tao.media/nvidia-igx-thor-gains-iec-61508-certification-as-agility-and-boston-dynamics-adopt-halos/ |
| "Jetson Thor 不支持 FSI" | https://forums.developer.nvidia.com/t/functional-safety-island-in-jetson-thor-t5000-module/360033 ；https://dam-cdn.nvd.orangelogic.com/AssetLink/v686u306w26ftuk863xjeimilimtx55e.pdf |
| Figure Helix 02（S0 1 kHz） | https://www.figure.ai/news/helix-02 |
| GR00T 2 白皮书（Thor + Orin NX） | https://research.nvidia.com/labs/gear/gr00t-2/ ；https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf |
| SONIC | https://arxiv.org/abs/2511.07820 |
| Agility Digit 5 全面采用 IGX Thor | https://www.agilityrobotics.com/content/agility-robotics-expands-nvidia-collaboration-as-it-prepares-digit-5-for-commercial-scale |
| Tesla AI5 先给 Optimus；AI4.5 取消的报道 | https://electrek.co/2026/11/27/tesla-ai5-optimus-real-reason-tsmc-3nm/ ；https://electrek.co/2026/12/03/tesla-ai4-5-chip-cancelled-no-next-car-computer/ |
| 地瓜：2028 年下一代大芯片、旭日 7、累计出货超过 1,000 万片 | https://www.sohu.com/a/1112160087_362225 ；https://finance.sina.com.cn/tech/shenji/2026-12-07/doc-inkchqqw3437508.shtml |
| π0 在 RDK S600 上 98 ms | https://developer.d-robotics.cc/case_doc/en/advanced/vla |
| Omdia 2025 年 MCU 份额 | https://www.infineon.com/press-release/2026/infxx202603-066 |
| Renesas Physical AI 事业部与北京实验室 | https://www.morningstar.com/news/business-wire/20260826040795/renesas-establishes-physical-ai-robotics-lab-in-beijing-to-accelerate-next-generation-robotics-innovation |

## 大脑 SoC：结构

| 主题 | 链接 |
|---|---|
| Thor 数据手册与技术简介 | https://developer.nvidia.com/downloads/assets/embedded/secure/jetson/thor/docs/jetson-thor-series-modules-datasheet_ds-11945-001.pdf |
| Thor 没有 DLA（TensorRT 文档） | https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/work-with-dla.html |
| T3000 / T2000 | https://blogs.nvidia.com/blog/jetson-thor-robotics-edge-ai-agent/ ；https://chipmark.cn/news/news-20260806-4-en.html |
| Jetson Orin Nano 2 | https://theaiinsider.tech/2026/08/27/nvidia-releases-jetson-orin-nano-2-robotics-computer-for-entry-level-edge-ai/ |
| DRIVE 和 Jetson Thor 的 GMSL 差别 | https://forums.developer.nvidia.com/t/difference-in-gmsl-between-drive-and-non-drive-jetson-thors/390945 |
| 高通 IQ-10800；IQ10 与 Nord 的设备树 | https://www.qualcomm.com/internet-of-things/products/iq10-series/iq-10800 ；https://github.com/qualcomm-linux/qcom-dtb-metadata/pull/169 |
| 在高通 NPU 上跑 VLA（1.6 s 到 230 ms） | https://www.edge-ai-vision.com/2026/12/running-vla-without-a-gpu-1-6s-to-230ms-on-a-qualcomm-npu/ |
| 地瓜 RDK S600 / S100 | https://developer.d-robotics.cc/rdk_s_doc/01_Quick_start/01_hardware_introduction/02_rdk_s600/01_rdk_s600_kit ；https://developer.d-robotics.cc/rdk_doc/en/rdk_s/Quick_start/hardware_introduction/rdk_s100/ |
| 辉羲 R1 PRO | https://www.sohu.com/a/1065760118_163278 |
| 黑芝麻 A2000 | https://finance.sina.com.cn/tech/roll/2026-04-22/doc-inhvkcsk4400759.shtml |
| AMD X100；Versal AI Edge Gen 2 | https://www.techpowerup.com/351008/amd-advancing-ai-2026-ryzen-ai-embedded-x100-kria-ai-robotics-platform-and-robotics-partner-network ；https://www.amd.com/content/dam/amd/en/documents/products/adaptive-socs-and-fpgas/versal/versal-ai-edge-gen2-product-brief.pdf |
| Intel Panther Lake 工业和机器人版 | https://cdrdv2-public.intel.com/873114/873114_Panther_Lake_Gold_Deck_IRD_Rev001.pdf |
| 联发科 Genio Pro 5100 | https://www.mediatek.com/products/iot/genio-iot/genio-pro-5100 |
| 瑞芯微 RK3688 | https://sbcwiki.com/docs/soc-manufacturers/rockchip/rk3688/ |
| Tesla AI5 | https://www.tomshardware.com/tech-industry/artificial-intelligence/elon-musk-demonstrates-first-sample-of-tesla-ai5-processor-accidentally-thanks-tsc-rather-than-tsmc-claims-40x-performance-boost-over-the-predecessor |
| LPDDR6、LPW、PIM | https://morethanmoore.substack.com/p/lpddr6-samsungsk-hynix-at-isscc-2026 ；https://www.trendforce.com/news/2025/03/14/news-samsung-reportedly-teams-up-with-apple-for-next-gen-lpw-dram-eyes-2028-mass-production/ |
| VLA 在各类处理器上的表现；FP4 量化 | https://arxiv.org/pdf/2604.24447 ；https://arxiv.org/pdf/2610.15675 |

## 大脑 SoC：产业结构

| 主题 | 链接 |
|---|---|
| NVIDIA 第三季度财报 | https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027 |
| NVIDIA Thor 合作伙伴生态 | https://www.edge-ai-vision.com/2026/07/nvidia-introduces-new-jetson-thor-computers-to-advance-mainstream-robotics-and-edge-ai/ |
| 高通 IQ10 伙伴与财报 | https://the-gadgeteer.com/2026/06/01/qualcomm-computex-snapdragon-c-dragonwing-iq10-robotics/ ；https://www.fool.com/earnings/call-transcripts/2026/11/05/qualcomm-qcom-q4-2026-earnings-call-transcript/ |
| 地平线中报 | https://autonews.gasgoo.com/articles/news/horizon-robotics-2026-interim-report-gross-margin-maintains-high-of-66-2095039844043800577 |
| 地平线对 BIS 新规的回应 | https://autonews.gasgoo.com/articles/news/horizon-robotics-yu-kai-responds-to-bis-new-rules-2127785502480465921 |
| 黑芝麻通过美方审查 | https://www.investing.com/news/company-news/black-sesame-gets-us-approval-to-sell-autonomous-driving-chip-globally-93CH-4428944 |
| 整机厂造芯（曦选创智、芯际无限） | https://www.tmtpost.com/8214962.html |
| Arm Physical AI 事业部的评论 | https://implicator.ai/arms-physical-ai-division-is-a-rebrand-in-search-of-a-revenue-stream/ |
| 内存涨价 | https://utmel.com/blog/categories/memory%20chip/lpddr5-memory-2026-lead-times-hbm-impact-and-procurement-strategies |
| 长鑫 | https://www.huxiu.com/article/4892686.html |
| 人形出货（IDC） | https://www.forbes.com/sites/johnkoetsier/2026/09/30/humanoid-robot-shipments-jump-432-china-has-95-market-share/ |
| Intel 机器人路线图 | https://www.digitaltrends.com/computing/intel-wants-to-give-humanoid-robots-a-700-tops-brain-by-2028/ |
| Foundation 采用 AMD X100 | https://aiweekly.co/alerts/foundation-picks-amd-x100-to-power-phantom-humanoid-robots |
| 联发科与华睿智普 | https://www.mediatek.com/press-room/mediatek-adds-new-genio-platforms-to-bring-ai-processing-to-robotics-drones-and-industrial-iot |

## 实时控制

| 主题 | 链接 |
|---|---|
| 宇树 G1 的运控（RK3588、PREEMPT_RT） | https://arxiv.org/html/2509.14139v3 ；https://support.unitree.com/home/en/G1_developer/basic_motion_routine |
| Intel 人形工具包 | https://developer.robotics.intel.com/2026.3/development-stack/hardware_blueprints/humanoid/index.html |
| TI AM263Px / AM261x / AM243x / F29H85x | https://www.ti.com/lit/ds/symlink/am263p4.pdf ；https://www.ti.com/lit/ds/symlink/am2612.pdf ；https://www.ti.com/lit/ds/symlink/am2434.pdf ；https://www.ti.com/lit/ds/symlink/f29h859tu-q1.pdf |
| Renesas RZ/T2H、RA8T2 | https://www.renesas.com/en/products/rz-t2h ；https://www.renesas.com/en/products/ra8t2 |
| NXP RT1180 与人形方案 | https://www.nxp.com/products/i.MX-RT1180 ；https://www.investing.com/news/company-news/nxp-launches-robotics-solutions-with-nvidia-for-humanoid-robots-93CH-4563886 |
| ST STM32G5、AN6570 | https://blog.st.com/stm32g5/ ；https://www.st.com/resource/en/application_note/an6570-motor-control-architectures-for-dexterous-humanoid-robot-hands-stmicroelectronics.pdf |
| Infineon PSOC Control C3 | https://documentation.infineon.com/psoccontrolc3/docs/zme1730181802915 |
| 兆易 GD32（人形马拉松） | https://www.gigadevice.com.cn/about/blog/humanoid-robot-evolution-marathon-gd32-mcu-motion-control |
| 先楫 HPM6E00 出货 | https://www.eet-china.com/news/202608134159.html |
| Lattice 人形方案；同周期灵巧手控制 | https://www.latticesemi.com/en/Solutions/Humanoid-Solutions ；https://www.eejournal.com/industry_news/inova-and-lattice-demonstrate-same-cycle-distributed-motor-control-for-a-humanoid-hand-with-dlr-powered-by-lattice-fpgas/ |
| Altera drive-on-chip | https://altera-fpga.github.io/rel-26.1.1/embedded-designs/agilex-5/e-series/modular-065b/drive-on-chip/doc-crc/ |
| SOEM 2.0 授权变化 | https://rt-labs.com/fieldbus_in_software/soem-v2-0-major-release-of-the-open-source-ethercat-master/ |
| QNX 与 IGX Thor | https://qnx.software/en/partner/partner-program/nvidia-igx-thor |
| 中国 MCU 市场 | https://info.gongkong.com/Article/202607/1296.html |
| 控制回路频率 | https://arxiv.org/pdf/2609.19194 |

## 大小脑融合

| 主题 | 链接 |
|---|---|
| 佐思汽研：融合四阶段 | https://zhuanlan.zhihu.com/p/2097011995681863063 |
| 王丛、汪志伟的观点 | https://www.guancha.cn/GongSi/2026_07_08_822995.shtml |
| 中国信通院报告 | https://www.caict.ac.cn/kxyj/qwfb/ztbg/202610/P020261024380797577424.pdf |
| 芯驰的分离方案 | https://www.semidrive.com/en/news/view-NDUwMzc=.html ；https://www.qbitai.com/2026/04/407975.html |
| 黑芝麻 SesameX | https://www.blacksesame.com/zh/list_8/1004.html |
| Halos 安全体系详解 | https://developer.nvidia.com/blog/inside-nvidia-halos-for-robotics-a-full-stack-functional-safety-system-for-physical-ai/ |
| 高通 IQ10 参考设计 | https://docs.qualcomm.com/doc/87-A0789-1/87-A0789-1_REV_A_Qualcomm_Dragonwing_IQ10_Robotics_Reference_Design_Product_Brief.pdf |
| NXP i.MX 95 | https://www.nxp.com/docs/en/fact-sheet/IMX95FS.pdf |
| QNX Hypervisor 8.0 for Safety | https://qnx.software/en/press-release/2026/qnx-hypervisor-8-0-for-safety-powers-the-industry-shift-toward-physical-ai-through-deterministic-safety-certified-virtualization |
| 东土 Intewell | https://www.intewellos.com/news/info_itemid_6842_lcid_38.html |
| MPAM 在实际芯片上的评估 | https://blexi.de/papers/rtsswip2025mpam.pdf |
| Jetson 上 GPU 对实时任务的干扰 | https://arxiv.org/abs/1712.08738 ；https://www.wimcorp.co.kr/tech/en/posts/embedded/preempt-rt-jetson-orin/ |
| 分区隔离降低控制抖动 | https://arxiv.org/abs/2605.03641 |
| fail-passive gap | https://arxiv.org/abs/2608.02809 |
| 大脑和小脑之间的通信延迟 | https://arxiv.org/pdf/2605.11564 |
| 汽车舱驾一体的现状 | https://m.jiemian.com/article/14304382.html ；http://www.autolab.cn/2026/07/81503/ |
| Agility 的安全架构 | https://www.agilityrobotics.com/content/jonathan-hurst-answers-your-questions-about-building-digit-5 |
| 优必选年报和中报 | https://owebsite-cdn.ubtrobot.com/resources/file/2026/09/02/844614814105669.pdf |
| HyperFRAME：电机控制器是被低估的插槽 | https://hyperframeresearch.com/2026/11/10/is-the-motor-controller-the-most-underrated-socket-in-robotics/ |
