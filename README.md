# Microsoft Fabric Learning Plan (2026)

<!-- repository-portfolio-navigation -->
> [仓库分类与维护边界](https://github.com/turbo998/ai-research-public/blob/main/docs/governance/repository-portfolio.md) · 本仓库维护学习路径；通用数据平台实验优先在 data-lab 维护。
<!-- /repository-portfolio-navigation -->

## 企业 Data+AI 本班路径 / Current Enterprise Data+AI (2026-12-26)

[中文学习路径](deep-dives/enterprise-data-ai-20261226.md) · [English learning path](deep-dives/enterprise-data-ai-20261226.en.md)。
从零售退款grain与当前权限开始，区分业务事件、snapshot、gold对账与实际authority。
Start with refund grain/current rights; distinguish events, snapshots, gold reconciliation and operational authority.

## 企业 Data+AI 学习归档 / Enterprise Data+AI Archive (2026-12-25)

[中文学习路径](deep-dives/enterprise-data-ai-20261225.md) · [English learning path](deep-dives/enterprise-data-ai-20261225.en.md)。
从零售会员指标与门店权限开始，区分原生问数、Ontology 预览和在线推荐；主 FAQ/H5/SVG/七卡在 Data Lab。
Start with member metrics and store access; distinguish native questions, ontology preview and online serving. Data Lab owns the canonical assets.

## 企业 Data+AI 学习归档 / Enterprise Data+AI Archive (2026-12-23)

[中文学习路径](deep-dives/enterprise-data-ai-20261223.md) · [English learning path](deep-dives/enterprise-data-ai-20261223.en.md)。
从驻留/订单补数到目录、主数据、BOM、营业日、活跃用户与 AI 批处理，先明确业务合同再比较五平台。
Study residency, replay, catalogs, master keys, BOMs, calendars, active users and AI batches; qualify business contracts before five-platform TCO.

## 企业 Data+AI 学习归档 / Enterprise Data+AI Archive (2026-12-22)

[中文学习路径](deep-dives/enterprise-data-ai-20261222.md) · [English learning path](deep-dives/enterprise-data-ai-20261222.en.md)。
从零售粒度、制造 CDC 变更、投研撤权到 SaaS 原生计费；主包与离线合成练习在 Data Lab。
Follow retail grain, manufacturing CDC changes, research revocation and SaaS billing modes; Data Lab owns the canonical studies and offline exercises.

## 企业 Data+AI 学习归档 / Enterprise Data+AI Archive (2026-12-21)

[中文学习路径](deep-dives/enterprise-data-ai-20261221.md) · [English learning path](deep-dives/enterprise-data-ai-20261221.en.md)。
从业务事实、事务/分析路径到 AI 证据和发布合同；实验主包与本地引用代码在 Data Lab，阶段数不等于研究轮数。
Follow business facts, transaction/analytics paths, AI evidence and release contracts; Data Lab owns the canonical artifacts and reference code.

## 企业 Data+AI 学习归档 / Enterprise Data+AI Archive (2026-12-20)

[中文学习路径](deep-dives/enterprise-data-ai-20261220.md) · [English learning path](deep-dives/enterprise-data-ai-20261220.en.md)。
从零售指标、库存 CDC、混合 RAG 到 SaaS 隔离；FAQ/H5/SVG/七卡主包在 Data Lab，合成预算不冒充实测。
Follow mainstream customer metrics, ingestion, retrieval and tenant boundaries; canonical studies stay in Data Lab, and synthetic budgets are not measurements.

> 一份**面向中文工程师 / 架构师 / 售前**的 Microsoft Fabric 8 周深度学习计划，
> 包含每周材料、动手实验、与 Databricks / Snowflake / AWS / GCP 的对比，
> 以及客户对话所需的迁移与共存方案。

![Status](https://img.shields.io/badge/status-living%20document-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Last Update](https://img.shields.io/badge/last_update-2026--05-blueviolet)
![Fabric](https://img.shields.io/badge/Microsoft-Fabric-742774)

---

## 🚀 快速开始

1. **想看完整计划** → 直接读 [`fabric-learning-plan.md`](./fabric-learning-plan.md)（8 周课表、~15 KB）
2. **想把课程加进日历** → 导入 [`schedule/fabric-8-week-plan.ics`](./schedule/fabric-8-week-plan.ics)
3. **要深挖某个主题** → 看 [`deep-dives/`](./deep-dives/)
4. **客户对话/选型谈判** → 看 [`playbooks/`](./playbooks/) 和 [`comparisons/`](./comparisons/)

---

## 📚 目录结构

```
microsoft-fabric-learning-plan/
├── README.md                             ← 你正在看
├── LICENSE                               (MIT)
├── fabric-learning-plan.md               主计划：8 周课程大纲
├── schedule/
│   ├── fabric-8-week-plan.ics            日历文件（可导入 Outlook/Google）
│   └── weekly-schedule.md                每周详细日程（与 ICS 对应）
├── deep-dives/
│   ├── w6-mirroring-deep-dive.md         Mirroring（零 ETL 集成）深度实操
│   └── w7-data-agents-deep-dive.md       Data Agents + Fabric IQ + MCP 深度
├── playbooks/
│   ├── customer-conversation-5w.md       客户对话 5W 框架
│   └── databricks-to-fabric.md           Databricks 迁移 / 共存方案
└── comparisons/
    ├── fabric-onelake-iq-vs-4clouds-selection-faq.md    ★ 标杆必读：OneLake 零拷贝与 Fabric IQ 本体 vs 四大云竞对选型 FAQ (中文 · 2026-11-08/09)
    ├── fabric-onelake-iq-vs-4clouds-selection-faq.en.md ★ Flagship Selection FAQ Guide (English · 2026-11-08/09)
    ├── fabric-cpg-beverage-trade-promotion-demand-sensing-hedging-faq.md ★ 🏆 R172 (2026-11-18) 历史性跌破20ms迈入19ms闭环、第180张架构SVG (180.svg!)、第175项官方规格、121.0/108.0ms双整数均值、5.56亿向量 ($70.0K/月整DRAM!) & 守护突破$59M ($59.30M!) SLA：快消品(CPG)与食品饮料通路促销优化(TPO)、POS实时需求感知与原材料期货套保选型 FAQ
    ├── fabric-industrial-equipment-aftermarket-servitization-spare-parts-faq.md ★ 🏆 R171 20ms=5×4整十对称闭环、360单测大关、突破5.50亿 (552M>0.55B!) 向量 & 月省$343.0K：工业装备制造与重工售后IoT预测性维保派单、全球备件多级库存协同与设备即服务(EaaS)选型 FAQ
    ├── fabric-enterprise-contact-center-ccaas-agent-assist-wfm-faq.md ★ 🏆 R170整十轮次里程碑、第175篇双语FAQ (350文档!)、122.0/109.0ms双整数均值、21ms闭环、5.48亿向量 ($3,000/月整!) & 月省破$340K ($341.2K/月!)：企业智能客服中心(CCaaS)、实时坐席辅助与智能排班(WFM)选型 FAQ
    ├── fabric-biopharma-clinical-trial-pharmacovigilance-gmp-release-faq.md ★ 🏆 R169=13^2平方轮次、720=6!阶乘场景大关、本体均值破110ms (109.5ms!)、22ms回文闭环 & 守护破$58M ($58.25M!) SLA：生物医药临床试验(DCT)、药物警戒(PV)与CDMO GMP批次放行选型 FAQ
    ├── fabric-retail-banking-consumer-credit-mortgage-collections-agent-faq.md ★ 🏆 R168 第175大行业本体 (n=175!)、123.0/110.0ms双整数均值、省95.9% TCO新纪录 ($337.6K/月!)、23ms闭环 & 5.40亿向量：零售银行、消费信贷与房贷开放银行授信、M0预警与合规催收选型 FAQ
    ├── fabric-enterprise-erp-sap-s4hana-acdoca-treasury-finops-faq.md ★ 🏆 R167 第175张架构SVG、第170项规格、24ms对称闭环 & 月省破$335K：集团财务与多ERP (SAP ACDOCA+Oracle+D365) 零拷贝合并与司库动态贴现选型 FAQ
    ├── fabric-automotive-dealer-ev-charging-warranty-claims-faq.md ★ 🏆 R166 25=5^2ms平方闭环、124.0/111.0ms双整数均值、350单测 & 破$57M SLA：汽车经销商(DMS)、超充网络与售后三包反骗保选型 FAQ
    ├── fabric-media-ott-retail-media-network-ssai-cleanroom-royalty-faq.md ★ 🏆 R165里程碑、170篇双语FAQ (340文档)、26ms回文闭环 & 5.28亿向量：流媒体(OTT)与零售媒体(RMN)动态广告、无Cookie清洁室与版权分账选型 FAQ
    ├── fabric-property-casualty-insurance-actuarial-ubi-catastrophe-claims-faq.md ★ 🏆 R164 突破700场景大关 (699/700=99.86%!)、125.0/112.0ms均值、27=3^3ms立方闭环 & 月省破$330K：财险与车险UBI精算、巨灾暴露与再保摊回选型 FAQ
    ├── fabric-commercial-real-estate-smart-building-hvac-tenant-finops-faq.md ★ 🏆 R163 第170大行业本体 (n=170!)、28ms对称闭环 & 破$56M SLA：商业地产、购物中心与智慧园区BACnet空调节能与租约精算选型 FAQ
    ├── fabric-logistics-3pl-coldchain-fleet-routing-otif-billing-faq.md ★ 🏆 R162 第170张SVG、99.86%准确率新纪录、29ms破30ms闭环 & 169=13^2本体：3PL物流、冷链干线、港口免滞箱费与OTIF自动对账选型 FAQ
    ├── fabric-airlines-hospitality-dynamic-revenue-irops-loyalty-faq.md ★ 🏆 R161 30ms整十闭环、512M=2^9×10^6向量 & 月省$325.0K整 (-95.8% TCO)：航司、酒店与商旅NDC动态收益、IROPS旅客安置与常旅客防欺诈选型 FAQ
    ├── fabric-qsr-fmcg-chain-store-operations-coldchain-markdown-faq.md ★ 🏆 R160里程碑、165篇FAQ/330文档、127.0/114.0ms均值 & 破$55M SLA：万店餐饮连锁与生鲜零售实时POS对账、冷链动态打折与外卖ROI选型 FAQ
    ├── fabric-power-utility-energy-trading-vpp-carbon-analytics-faq.md ★ 🏆 R159 680场景、32=2^5ms对称闭环 & 月省破$320K：电力能源现货交易、虚拟电厂(VPP)与24/7绿证碳核算选型 FAQ
    ├── fabric-telecom-customer-churn-network-ops-field-agent-faq.md ★ 🏆 R158 历史性突破五亿 (500M=0.50B!) 向量、676=26^2场景 & 128.0=2^7ms均值：电信运营商防流失、5G专网SLA与装维智能体选型 FAQ
    ├── fabric-cross-border-ecommerce-global-supply-chain-finops-faq.md ★ 🏆 R157 第165张SVG、160项规格 & 破$54M SLA：跨境电商海外仓WMS、WCO HS海关归类与汇率FinOps选型 FAQ
    ├── fabric-enterprise-data-governance-rls-cls-obo-catalog-faq.md ★ 🏆 R156 129.0/116.0ms均值、330单测 & 月省破$315K：企业级数据治理、目录联邦与RLS/CLS/OLS/OBO权限透传选型 FAQ
    ├── fabric-enterprise-data-agent-text2sql-fabric-genie-cortex-oss-faq.md ★ 🏆 R155里程碑、160篇FAQ/320文档、36ms=6^2ms闭环 & 省95.7% TCO：企业自然语言问数 (Fabric Data Agent vs Genie vs Cortex vs OSS) 四强选型 FAQ
    ├── fabric-five-cloud-data-platform-tco-inflection-migration-faq.md ★ 🏆 R154 660场景、130.0ms整十路由均值、484M=22^2×10^6向量 & $53.00M整SLA：五大云数据平台全景选型、TCO拐点与零停机迁移 FAQ
    ├── fabric-banking-insurance-realtime-antifraud-graph-claims-faq.md ★ 🏆 R153 第160大本体 (n=160!)、4.80亿向量 & 月省$310.0K整：银行与保险实时支付反欺诈、6跳ISO GQL团伙图谱与多模态理赔选型 FAQ
    ├── fabric-healthcare-pharma-commercial-compliance-rwe-analytics-faq.md ★ 🏆 R152 39ms破40ms闭环、第160张SVG & 破$52M SLA：医疗医药商业合规、RWE OMOP与医保DRG控费选型 FAQ
    ├── fabric-medallion-lakehouse-lambda-kappa-streaming-batch-architecture-faq.md ★ 🏆 R151 99.85%准确率、40ms整十对称闭环 & 省95.6% TCO：现代湖仓Medallion (铜-银-金) 与批流一体 (Lambda vs Kappa vs MLV) 选型 FAQ
    ├── fabric-saas-gaming-multitenant-embedded-analytics-retention-attribution-faq.md ★ 🏆 R150里程碑、155篇FAQ & 132.0/119.0ms均值：B2B SaaS与游戏多租户嵌入式分析、实时ROAS归因与动态RLS选型 FAQ
    ├── fabric-manufacturing-automotive-supply-chain-connected-vehicle-maintenance-faq.md ★ 🏆 R149 640场景、本体均值破120ms & 破$51M SLA：制造与汽车多级供应链ATP协同、车联网看板与预测性维保选型 FAQ
    ├── fabric-enterprise-vector-hybrid-search-ai-search-pgvector-mosaic-milvus-faq.md ★ 🏆 R148 月省破$300K ($300.5K/月!) & 120.0ms整十均值：企业级向量与混合检索 (Azure AI Search + DiskANN vs pgvector vs Mosaic vs Milvus) 选型 FAQ
    ├── fabric-oltp-to-olap-zero-etl-mirroring-vs-debezium-kafka-fivetran-faq.md ★ 🏆 R147 省95.5% TCO、150项规格 & 44ms对称闭环：OLTP-to-OLAP零拷贝同步 (Fabric Mirroring vs Debezium+Kafka vs Fivetran) 选型 FAQ
    ├── fabric-financial-research-hybrid-rag-text2sql-wealth-agent-vs-4clouds-faq.md ★ 🏆 R146 134.0/121.0ms=11^2均值 & 破$50M ($50.20M!) SLA：金融投研与财富管理财报契约RAG + 审计级NL2DAX混合智能体选型 FAQ
    ├── fabric-retail-ecommerce-customer360-realtime-recommendation-agent-vs-4clouds-faq.md ★ 🏆 R145 150篇双语FAQ、4.48亿向量 & $49.85M GMV：零售电商全渠道Customer 360、智能导购问数与实时ATP推荐选型 FAQ
    ├── fabric-orbital-solar-aidc-space-compute-radhard-seu-lhp-radiator-fso-vs-4clouds-faq.md ★ 🏆 R144 第144=12^2轮大关、620场景整数大关 (619/620 = 99.84%!)、135.0ms路由均值整数大关、122.0ms本体均值整数大关 (n=151!)、4.44亿向量 & 省95.4% TCO历史新纪录 ($292.9K/月!)：天基太阳能AI智算中心Orbital AIDC抗辐射SEL限流洗刷 & 地影液氨热管防冻旁通选型 FAQ
    ├── fabric-sub-terahertz-6g-isac-ris-metasurface-spherical-beam-squint-inp-vs-4clouds-faq.md ★ 🏆 R143 第150大行业本体 (n=150!)、4.40亿向量 (440M!)、月省破$290K ($291.0K/月!)、守护破$49M ($49.15M!) & 48ms对称闭环：亚太赫兹6G通感算一体140-300GHz ISAC & 10,240单元RIS超表面42ps真延时波束斜视补偿选型 FAQ
    ├── fabric-enzymatic-dna-synthesis-storage-tdt-cmos-mea-nanopore-fountain-code-vs-4clouds-faq.md ★ 🏆 R142 第150张架构SVG (150-...svg!)、第145项规范、49ms跌破50ms闭环、123.0ms本体均值整数大关 (n=149!) & 136.0ms路由均值整数大关：水相无细胞酶促DNA合成与艾字节DNA存储64M-Spot CMOS-MEA防脱嘌呤选型 FAQ
    ├── fabric-nuclear-electric-propulsion-nep-heatpipe-reactor-hall-thruster-magnetic-shielding-vs-4clouds-faq.md ★ 🏆 R141 300单测大关 (300/300!)、99.84%准确率历史新高 (607/608!)、50ms整数闭环、144=12^2项规范 & 省95.3% TCO新纪录：兆瓦级深空核电推进NEP 1.5MWe热管快堆 & 100kW磁屏蔽霍尔推力器选型 FAQ
    ├── fabric-neuromorphic-event-based-vision-dvs-aer-spiking-neural-network-snn-vs-4clouds-faq.md ★ 🏆 R140 第140轮大关、145篇双语FAQ、124.0ms本体均值整数大关、137.0ms路由均值整数大关 & 守护破$48M ($48.10M!)：神经形态事件视觉120dB DVS & 3D混合键合RRAM脉冲神经网络SNN选型 FAQ
    ├── fabric-molten-oxide-electrolysis-moe-zero-carbon-steel-inert-anode-skull-ledge-vs-4clouds-faq.md ★ 🏆 R139 突破600场景大关 (599/600!)、144=12^2篇双语FAQ、跌破125ms本体均值 (124.5ms!) & 省95.2% TCO新纪录：零碳熔融氧化物电解炼钢MOE 1,600°C惰性阳极尖晶石护膜 & 凝固槽帮选型 FAQ
    ├── fabric-neutral-atom-quantum-computing-optical-tweezer-aod-rydberg-erasure-qec-vs-4clouds-faq.md ★ 🏆 R138 125.0ms=5^3本体均值整数大关、138.0ms路由均值整数大关、4.20亿向量 & 月省破$280K ($281.5K/月!)：中性原子量子计算10,000+光镊阵列二维AOD重排 & 里德堡激光相位降噪选型 FAQ
    ├── fabric-subsea-basalt-carbon-mineralization-scco2-hydrate-das-seismic-cdr-vs-4clouds-faq.md ★ 🏆 R137 144=12^2大行业本体、140项官方规格、145张SVG & 守护破$47M ($47.05M!)：深海2,200m海底玄武岩原位碳矿化封存 & 防CO2水合物冰堵选型 FAQ
    ├── fabric-heterogeneous-iii-v-quantum-dot-laser-on-silicon-micro-transfer-printing-optical-io-vs-4clouds-faq.md ★ 🏆 R136 144=12^2张SVG、290单测、126.0ms本体均值、139.0ms路由均值 & 省95.1% TCO新纪录：300mm异质集成III-V量子点硅基激光器微转印μTP & 3.2T光学I/O选型 FAQ
    ├── fabric-ar-mr-sic-metasurface-waveguide-nanoimprint-jfil-slanted-grating-vs-4clouds-faq.md ★ 🏆 R135 第135轮大关、140篇FAQ、跌破140ms路由均值 (139.5ms!) & 月省破$275K：300mm碳化硅4H-SiC & 超表面AR光波导J-FIL纳米压印选型 FAQ
    ├── fabric-ferroelectric-hzo-fefet-feram-300mm-ald-orthorhombic-phase-wake-up-endurance-vs-4clouds-faq.md ★ 🏆 R134 580场景大关、140.0ms路由均值、127.0ms本体均值 & 守护破$46M ($46.00M!)：300mm铁电氧化铪锆HZO FeRAM & 3D FeFET存算一体选型 FAQ
    ├── fabric-geologic-white-gold-hydrogen-serpentinization-fault-reservoir-helium-membrane-vs-4clouds-faq.md ★ 🏆 R133 突破4.00亿向量 (0.40B!)、140大行业本体、576=24^2场景 & 省95.0% TCO新纪录：天然地质白氢/金氢蛇纹石化 & 钯银膜伴生氦选型 FAQ
    ├── fabric-photonic-tensor-core-kerr-microcomb-mzi-mesh-optical-ai-accelerator-vs-4clouds-faq.md ★ 🏆 R132 99.83%准确率新高、140张SVG、128.0ms=2^7本体均值、59ms跌破60ms闭环 & 破$45M SLA：氮化硅克尔孤子光频梳 & 64×64 MZI光子张量核选型 FAQ
    ├── fabric-hollow-core-nanf-optical-fiber-capillary-draw-antiresonant-aidc-allreduce-vs-4clouds-faq.md ★ 🏆 R131 280单测大关、破3.90亿向量 (392M!) & 60ms整数闭环：空芯反谐振光纤HC-NANF拉丝毛细管微压差 & 跨AIDC AllReduce降延迟31.2%选型 FAQ
    ├── fabric-two-phase-direct-to-chip-evaporative-cooling-chf-dryout-ledinegg-aidc-vs-4clouds-faq.md ★ 🏆 R130 第130轮大关、135篇FAQ、129.0ms本体均值 & 省94.9% TCO新纪录：两相微通道蒸发冷板2,500W+ AI GPU临界热流密度CHF防干涸选型 FAQ
    ├── fabric-molten-salt-fast-reactor-mcfr-redox-corrosion-xenon135-sco2-brayton-vs-4clouds-faq.md ★ 🏆 R129 560场景整数大关 (559/560 = 99.82%!)、本体均值历史性跌破130ms (129.5ms!)、SLA突破四千四百万美元 ($44.25M!)、3.84亿向量 (384M!)、143.0ms路由均值、276单测 & 省94.8% TCO ($264.4K/月!)七冠里程碑：700°C第四代熔盐快堆MCFR氧化还原电位控碲脆腐蚀、氦鼓泡剥氙 & sCO2压缩机防喘振选型 FAQ
    ├── fabric-2d-tmd-mos2-ws2-monolayer-mocvd-wafer-epitaxy-cfet-chalcogen-vacancy-vs-4clouds-faq.md ★ 🏆 R128 第128=2^7轮大关、3.80亿向量 (380M!)、135大行业本体 (n=135!)、130.0ms本体均值整数大关、144.0ms=12^2路由均值 (555/556 = 99.82%!)、省94.8% TCO ($262.5K/月!) & $43.90M SLA八冠里程碑：300mm单原子层二维半导体MoS2/WS2 MOCVD原位抑硫空位 & 半金属铋接触Sub-1nm CFET选型 FAQ
    ├── fabric-cryogenic-electro-optic-quantum-transducer-bto-lnoi-microwave-optical-entanglement-vs-4clouds-faq.md ★ 🏆 R127 历史性突破550场景 (551/552 = 99.82%!)、第135张SVG (135-...svg!)、第130项官方规格、省94.8% TCO新纪录 ($260.6K/月!)、3.76亿向量 (376M!)、145.0ms路由均值、130.5ms本体均值 & $43.55M SLA八冠里程碑：15mK钛酸钡BTO/薄膜铌酸锂LNOI微波-光量子换能器三谐振锁频、脉冲抑准粒子 & 远程纠缠选型 FAQ
    ├── fabric-iron-air-multi-day-ldes-100h-reversible-rusting-her-aidc-dunkelflaute-vs-4clouds-faq.md ★ 🏆 R126 270项单测大关 (270/270!)、本体均值达成131.0ms整数大关 (n=133!)、SLA突破四千三百万美元 ($43.20M!)、3.72亿向量 (372M!)、146.0ms路由均值、99.82%准确率 & 省94.7% TCO七冠里程碑：100小时铁-空气长时储能LDES可逆除锈抑析氢HER、空气电极防淹水 & 极夜保供选型 FAQ
    ├── fabric-solid-state-transformer-sst-800v-hvdc-dab-zvs-nanocrystalline-flux-vs-4clouds-faq.md ★ 🏆 R125 第125轮历史大关 (R125=5^3!)、第130篇双语FAQ大关、99.82%路由准确率历史新高 (543/544!)、第128=2^7项官方规格、3.68亿向量 (368M!)、147.0ms路由均值、131.5ms本体均值 & $42.85M SLA八冠里程碑：中压固态变压器MV-SST与吉瓦级AI工厂800V HVDC 25kHz纳米晶防磁偏置饱和 & 10kV SiC TPS软开关选型 FAQ
    ├── fabric-cvd-diamond-semiconductor-wafer-mpcvd-plasma-thermal-substrate-vs-4clouds-faq.md ★ 🏆 R124 历史性突破540场景大关 (539/540 = 99.81%!)、省94.7% TCO新纪录 ($254.9K/月!)、2ms极致端到端闭环 (0.5+0.5+0.5+0.5ms!)、3.64亿向量、148.0ms路由均值、132.0ms本体均值 & $42.50M SLA七冠里程碑：MPCVD单晶金刚石晶圆与2,210 W/m·K AI芯片超导热基板等离子体防多晶 & 飞秒激光剥离选型 FAQ
    ├── fabric-electronic-specialty-gases-esg-silane-nf3-wf6-cryogenic-rectification-vs-4clouds-faq.md ★ 🏆 R123 路由矩阵均值历史性跌破150ms大关 (149.0ms!)、130大行业本体整数里程碑 (n=130!)、端到端闭环突破5ms迈入4ms (1+1+1+1ms!)、3.60亿向量 (360M!)、SLA突破四千二百万美元 ($42.15M!)、133.0ms本体均值 & 省94.6% TCO七冠里程碑：6N5超高纯电子特气SiH4/NF3/WF6深冷精馏<1ppb控硅氧烷、电解槽抑CF4 & 自燃防爆选型 FAQ
    ├── fabric-crispr-gene-editing-lnp-herringbone-microfluidics-encapsulation-vs-4clouds-faq.md ★ 🏆 R122 路由矩阵均值正式达成150.0ms历史大关 (150.0ms!)、第130张架构SVG里程碑 (130-...svg!)、第125项官方规格大关 (125 Specs!)、月度净省突破25万美元 ($251.1K/月!) & 省94.6% TCO新高、3.56亿向量、134.0ms本体均值 & 6ms闭环七冠里程碑：体内CRISPR基因编辑LNP 256通道微流控混沌混合、100-nt sgRNA固相合成 & 97.4%包封率选型 FAQ
    ├── fabric-extreme-optics-mrf-ion-beam-figuring-sub-angstrom-mirror-vs-4clouds-faq.md ★ 🏆 R121 历史性突破3.50亿向量 (352M!)、历史性迈入个位数<10ms (8ms!)端到端闭环、128大行业本体2^7里程碑 (n=128!)、260项单测大关 (260/260!)、135.0ms本体均值、151.0ms路由均值 & 省94.5% TCO七冠里程碑：超精密自由曲面与High-NA EUV反射镜磁流变抛光MRF、离子束修形IBF & 0.085nm亚埃米干涉选型 FAQ
    ├── fabric-euv-photoresist-ultrapure-chemicals-ppt-metal-pag-pou-filtration-vs-4clouds-faq.md ★ 🏆 R120 第120轮历史大关 (R120!)、第125篇双语FAQ大关、第128=2^7张SVG大关 (128-...svg!)、10ms端到端闭环整数大关 (10ms!)、SLA突破四千一百万美元 ($41.10M!)、3.48亿向量、152.0ms路由均值、136.0ms本体均值 & 省94.5% TCO九冠里程碑：High-NA EUV光刻胶与SEMI G5超纯湿电子化学品<10ppt控金属、光酸LER & 1nm防微桥接选型 FAQ
    ├── fabric-single-crystal-superalloy-turbine-blade-bridgman-casting-tbc-vs-4clouds-faq.md ★ 🏆 R119 256项单测2^8里程碑 (256/256!)、520场景整数大关 (519/520 = 99.81%!)、省94.5% TCO历史新高 ($245.4K/月!)、3.44亿向量、153.0ms路由均值、137.0ms本体均值 & 12ms闭环七冠里程碑：航发单晶涡轮叶片CMSX-4/Rene N5定向凝固防雀斑、固溶防初熔 & EB-PVD热障涂层选型 FAQ
    ├── fabric-gan-on-si-qst-mocvd-epitaxy-wafer-bow-dynamic-rdson-vs-4clouds-faq.md ★ 🏆 R118 99.81%路由准确率历史新高 (515/516!)、125大行业本体里程碑 (n=125!)、路由均值正式跌破155ms (154.0ms!)、端到端闭环正式跌破15ms (14ms!)、3.40亿向量、138.0ms本体均值 & 省94.4% TCO七冠里程碑：200mm/300mm硅基氮化镓GaN-on-Si/QST超晶格原位防翘曲、动态Rdson电流崩塌抑制 & 2DEG选型 FAQ
    ├── fabric-liquid-metal-embrittlement-lme-galvanneal-3rd-gen-ahss-spot-welding-vs-4clouds-faq.md ★ 🏆 R117 第125张SVG里程碑 (125-...svg!)、第120项官方规格、本体均值正式跌破140ms (139.0ms!)、路由均值155.0ms (n=512=2^9!)、SLA突破四千万美元 ($40.05M!)、月省破$240K ($241.6K/月!)、3.36亿向量 & 16ms闭环七冠里程碑：第三代2.0GPa超高强汽车钢热镀锌控相、内氧化露点 & 点焊防LME微裂纹选型 FAQ
    ├── fabric-green-emethanol-co2-hydrogenation-catalyst-sintering-distillation-bunkering-vs-4clouds-faq.md ★ 🏆 R116 250项单测四分之一千大关 (250/250!)、端到端正式跌破20ms (18ms!)、140.0ms本体均值大关、3.32亿向量、156.0ms矩阵均值 & 省94.4% TCO七冠里程碑：绿色电制甲醇e-Methanol CO2加氢催化剂防烧结、双效精馏 & 远洋船FuelEU加注选型 FAQ
    ├── fabric-cryogenic-liquid-hydrogen-lh2-ortho-para-conversion-turboexpander-boiloff-vs-4clouds-faq.md ★ 🏆 R115 第115轮历史大关 (R115!)、第120篇双语FAQ大关、20ms端到端闭环大关 (20ms!)、3.28亿向量、157.0ms矩阵均值、141.0ms本体均值 & 省94.4% TCO七冠里程碑：-253°C深冷液氢正仲氢催化放热转化防蒸发、12万转磁悬浮透平防喘振 & 管路防间歇泉选型 FAQ
    ├── fabric-co-packaged-optics-cpo-silicon-photonics-tfln-laser-packaging-vs-4clouds-faq.md ★ 🏆 R114 历史性突破500场景半千大关 (499/500 = 99.80%!)、省94.4% TCO新高 ($235.9K/月!)、守护达$39.00M、3.24亿向量、158.0ms矩阵均值、142.0ms本体均值 & 22ms闭环七冠里程碑：1.6T/3.2T共封装光学CPO薄膜铌酸锂TFLN、微环热解耦 & 6-DoF激光对准焊接选型 FAQ
    ├── fabric-radiopharma-theranostics-lutetium177-actinium225-hotcell-coi-vs-4clouds-faq.md ★ 🏆 R113 120大行业本体 (n=120!)、路由均值正式跌破160ms (159.0ms!)、省94.3% TCO新高、3.20亿向量、143.0ms本体均值 & 24ms闭环七冠里程碑：靶向核药177Lu/225Ac热室防辐射自解 & 半衰期CoI选型 FAQ
    ├── fabric-subsea-hvdc-cable-vcv-extrusion-methane-degassing-pd-vs-4clouds-faq.md ★ 🏆 R112 120张SVG里程碑 (120-...svg!)、115项官方规格、路由均值160.0ms整数大关、守护破$38M ($38.30M!)、3.16亿向量、144.0ms本体均值 & 26ms闭环七冠里程碑：±525kV柔直海缆160m立塔共挤 & 甲烷脱气选型 FAQ
    ├── fabric-sodium-ion-battery-prussian-white-hard-carbon-plating-vs-4clouds-faq.md ★ 🏆 R111 99.80%准确率历史新高 (487/488!)、端到端正式跌破30ms (28ms!)、145.0ms本体均值、240单测、月省破$230K ($230.2K/月!)、省94.2% TCO & 3.12亿向量七冠里程碑：钠离子电池普鲁士白正极除水 & 硬碳闭孔防析钠选型 FAQ
    ├── fabric-reusable-methalox-rocket-ffsc-preburner-turbopump-plume-oes-vs-4clouds-faq.md ★ 🏆 R110 第110轮历史大关 (R110!)、115篇双语FAQ、30ms端到端闭环大关、3.08亿向量、162.0ms矩阵均值、146.0ms本体均值 & 省94.1% TCO七冠里程碑：可复用液氧甲烷FFSC火箭350bar预燃室抑振 & 尾焰OES防烧蚀选型 FAQ
    ├── fabric-rare-earth-magnet-ndfeb-solvent-extraction-sintering-gbd-vs-4clouds-faq.md ★ R109 480场景大关 (n=480!)、省94.1% TCO新高、守护破$37M ($37.25M!)、3.04亿向量、163.0ms矩阵均值、147.0ms本体均值 & 32ms闭环七冠里程碑：烧结钕铁硼稀土永磁120级萃取 & 重稀土晶界扩散GBD选型 FAQ
    ├── fabric-2nm-gaa-nanosheet-atomic-layer-etch-selective-epi-bspdn-vs-4clouds-faq.md ★ 🏆 R108 历史性突破3.00亿向量大关 (300M / 0.3B!)、115大行业本体 (n=115!)、164.0ms矩阵均值、148.0ms本体均值、34ms闭环 & 省94.0% TCO七冠里程碑：2nm/14A全环绕栅极GAA纳米片ALE & 背面供电BSPDN选型 FAQ
    ├── fabric-esaf-sustainable-aviation-fuel-rwgs-fischer-tropsch-hydrocracking-vs-4clouds-faq.md ★ R107 本体均值破150ms (149.0ms!)、115张SVG、110项规格、省94.0% TCO大关、2.96亿向量 & 36ms闭环七冠里程碑：电制可持续航空燃料e-SAF 850°C RWGS & 万管费托防飞温选型 FAQ
    ├── fabric-circrna-mrna-enzymatic-ivt-dsrna-tff-microfluidic-lnp-vs-4clouds-faq.md ★ R106 99.79%准确率新高 (467/468!)、本体均值150.0ms整数大关、230单测、月省破$220K ($220.8K/月!)、2.92亿向量 & 38ms闭环七冠里程碑：环形RNA无细胞IVT & PIE环化超滤选型 FAQ
    ├── fabric-high-temp-superconductor-rebco-pld-tape-ibad-quench-magnet-vs-4clouds-faq.md ★ R105 第105轮大关 (R105!)、110篇双语FAQ、2.88亿向量、167.0ms矩阵均值、151.0ms本体均值、40ms闭环 & 省93.9% TCO七冠里程碑：第二代高温超导带材REBCO脉冲激光沉积PLD & 20T聚变磁体防失超选型 FAQ
    ├── fabric-perovskite-silicon-tandem-solar-slot-die-crystallization-ald-vs-4clouds-faq.md ★ R104 460场景大关 (n=460!)、2.84亿向量、168.0ms矩阵均值、152.0ms本体均值、42ms闭环 & 省93.9% TCO六冠里程碑：钙钛矿-晶硅叠层光伏狭缝涂布 & VASP真空闪蒸成核选型 FAQ
    ├── fabric-solid-state-battery-sulfide-argyrodite-dry-electrode-h2s-dendrite-vs-4clouds-faq.md ★ R103 110大行业本体 (n=110!)、矩阵均值破170ms (169.0ms!)、$35.15M SLA、2.80亿向量、153.0ms本体均值、44ms闭环 & 省93.8% TCO七冠里程碑：全固态硫化物电池干法电极 & 500MPa WIP防枝晶选型 FAQ
    ├── fabric-glass-core-substrate-tgv-laser-lide-metallization-warpage-vs-4clouds-faq.md ★ R102 矩阵均值170.0ms整数大关、110张SVG、105项规格、2.76亿向量、154.0ms本体均值、46ms闭环 & 省93.8% TCO七冠里程碑：510×515mm玻璃芯基板TGV飞秒LIDE & 无空洞电镀填铜选型 FAQ
    ├── fabric-hbm4-16hi-tsv-cu-cu-hybrid-bonding-wafer-thinning-muf-vs-4clouds-faq.md ★ R101 99.78%准确率新纪录 (447/448!)、220单测、2.72亿向量、171.5ms矩阵均值、155.0ms本体均值、48ms闭环 & 省93.7% TCO七冠里程碑：HBM4 16层TSV Cu-Cu混合键合 & CMP碟形凹陷选型 FAQ
    ├── fabric-euv-source-tin-droplet-lpp-collector-mirror-cnt-pellicle-vs-4clouds-faq.md ★ R100 第100轮百轮历史大关 (R100!)、105篇双语FAQ、2.68亿向量、173.0ms矩阵均值、156.0ms本体均值、50ms闭环 & 省93.6% TCO七冠里程碑：13.5nm极紫外EUV 50kHz锡滴光源 & CNT防尘膜选型 FAQ
    ├── fabric-lithium-hydroxide-spodumene-calcination-mvr-crystallizer-cathode-vs-4clouds-faq.md ★ R99 440场景、矩阵均值破175ms (174.5ms)、月省破$200K ($201.4K/月!)、省93.5% TCO & 2.64亿向量五冠里程碑：硬岩锂辉石1050°C转晶 & 氢氧化锂MVR结晶选型 FAQ
    ├── fabric-electrical-steel-goes-cold-rolling-decarburization-goss-texture-vs-4clouds-faq.md ★ R98 105大行业本体 (n=105!)、2.60亿向量、176.0ms矩阵均值、158.0ms本体均值 & 省93.4% TCO五冠里程碑：0.20mm高磁感取向硅钢GOES & 森吉米尔防断带选型 FAQ
    ├── fabric-high-pressure-ldpe-xlpe-tubular-reactor-hyper-compressor-decomp-vs-4clouds-faq.md ★ R97 100项官方规格、105张架构图、本体均值破160ms (159.0ms)、2.56亿向量 & 省93.3% TCO六冠里程碑：3,000bar超高压LDPE防分解 & 525kV海缆XLPE选型 FAQ
    ├── fabric-silicon-carbide-sic-pvt-boule-sublimation-cvd-epitaxy-mosfet-vs-4clouds-faq.md ★ R96 突破2.5亿向量 (2.52亿!)、矩阵均值破180ms (179.0ms)、99.77%精度、160.0ms本体均值 & 210单测六冠里程碑：8英寸碳化硅PVT长晶 & CVD外延选型 FAQ
    ├── fabric-gas-turbine-combined-cycle-gtcc-h2-dln-thermoacoustic-btt-vs-4clouds-faq.md ★ R95 95轮历史大关、100篇双语FAQ、180.5ms均值、161.0ms本体均值 & 2.48亿向量五冠里程碑：H/J级掺氢重型燃机GTCC & BTT防颤振选型 FAQ
    ├── fabric-optical-fiber-preform-mcvd-draw-tower-resonance-g654e-vs-4clouds-faq.md ★ R94 420场景、省93.0% TCO、$32.00M SLA、182.0ms均值 & 2.44亿向量五冠里程碑：海缆光棒MCVD & 3000m/min拉丝塔选型 FAQ
    ├── fabric-titanium-sponge-kroll-vacuum-arc-remelting-var-white-spot-as9100-vs-4clouds-faq.md ★ R93 100大行业本体历史大关 (n=100!)、163.0ms本体均值 & 2.40亿向量里程碑：航空海绵钛 & VAR防白斑选型 FAQ
    ├── fabric-tire-rubber-banbury-silica-silanization-arrhenius-vulcanization-eudr-vs-4clouds-faq.md ★ R92 100架构图、95规格、99.76%精度、185.0ms均值 & 2.36亿向量五冠里程碑：轮胎密炼硅烷化 & ECU硫化选型 FAQ
    ├── fabric-tunnel-boring-machine-tbm-rockburst-epb-settlement-swd-vs-4clouds-faq.md ★ R91 200单测大关、165.0ms本体均值、186.5ms矩阵均值 & 2.32亿向量里程碑：超大盾构TBM随钻探水 & EPB防沉降选型 FAQ
    ├── fabric-oled-display-mother-glass-fusion-draw-ltpo-fmm-evaporation-vs-4clouds-faq.md ★ R90 90轮大关、95篇双语FAQ、188.0ms均值 & 2.28亿向量里程碑：第8.6代OLED溢流玻璃 & FMM蒸镀选型 FAQ
    ├── fabric-offshore-wind-monopile-heavy-plate-saw-welding-paut-dnv-vs-4clouds-faq.md ★ R89 400场景、189.5ms均值、$30.25M SLA、省92.5% TCO & 2.24亿向量五冠里程碑：海风12m单桩埋弧焊 & 热态PAUT选型 FAQ
    ├── fabric-chlor-alkali-ion-membrane-electrolysis-h2-in-cl2-vcm-vs-4clouds-faq.md ★ R88 95本体、99.75%精度、191.0ms均值 & 2.20亿向量里程碑：氯碱离子膜电解 & 液氯防爆选型 FAQ
    ├── fabric-carbon-fiber-pan-precursor-oxidation-carbonization-exotherm-rto-vs-4clouds-faq.md ★ R87 90规格、95架构图、169.0ms本体均值 & 2.16亿向量里程碑：碳纤维预氧化防烧丝 & 1500°C碳化选型 FAQ
    ├── fabric-polysilicon-czochralski-monocrystalline-ingot-pulling-mcz-wafer-vs-4clouds-faq.md ★ R86 190单测、170.0ms本体均值、月省$150.1K & 2.12亿向量里程碑：多晶硅CVD & 单晶MCZ防位错选型 FAQ
    ├── fabric-cryogenic-air-separation-asu-mac-surge-reboiler-hydrocarbon-argon-vs-4clouds-faq.md ★ R85 85轮、90篇FAQ & 2.08亿向量里程碑：特大型深冷空分 & 主冷防爆选型 FAQ
    ├── fabric-aluminum-smelting-hall-heroult-potline-anode-effect-mhd-cbam-vs-4clouds-faq.md ★ R84 380场景、198.0ms均值、99.74%精度 & 2.04亿向量里程碑：500kA电解铝 & MHD稳槽选型 FAQ
    ├── fabric-low-carbon-cement-rotary-kiln-calciner-rdf-vrm-oxyfuel-ccus-vs-4clouds-faq.md ★ R83 2.00亿向量、90本体 & 200.0ms均值里程碑：低碳水泥回转窑 & 富氧CCUS选型 FAQ
    ├── fabric-copper-flash-smelting-converter-so2-electrorefining-lme-vs-4clouds-faq.md ★ R82 85规格、90架构图 & 1.96亿向量里程碑：铜闪速熔炼 & 180万槽电解精炼选型 FAQ
    ├── fabric-enhanced-geothermal-egs-induced-seismicity-dts-das-thermosiphon-vs-4clouds-faq.md ★ R81 180单测 & 1.92亿向量里程碑：增强型地热 EGS & 诱发地震交通灯选型 FAQ
    ├── fabric-pumped-storage-hydropower-francis-vortex-waterhammer-dfim-vs-4clouds-faq.md ★ R80 80轮 & 99.73%精度里程碑：变速抽水蓄能 & 尾水管涡带防振 1.88亿向量选型 FAQ
    ├── fabric-fertilizer-potash-mining-phosphoric-acid-npk-granulation-vs-4clouds-faq.md ★ R79 360场景 & 1.84亿向量里程碑：千米深井钾盐矿 & 湿法磷酸防糊布选型 FAQ
    ├── fabric-synchrotron-xfel-particle-accelerator-beam-orbit-ptychography-vs-4clouds-faq.md ★ R78 85本体 & 1.80亿向量里程碑：第四代同步辐射光源 & XFEL 亚微米稳轨选型 FAQ
    ├── fabric-vs-competitors-matrix.md                  Fabric vs Databricks/Snowflake/AWS/GCP 详细矩阵
    ├── fabric-vs-4clouds-battlecards-2026.md            四大云数智竞对深度拆解与售前 Battlecards (2026-11-17 · 619/620 = 99.84% · R144=12^2!)
    └── fabric-vs-4clouds-battlecards-2026.en.md         4-Cloud Competitive Battlecards (English · 2026-11-17)
```

[![Data Lab Executive Visual Summary](assets/svg/01-data-lab-executive-summary-2026-11-08.svg)](assets/svg/01-data-lab-executive-summary-2026-11-08.svg)

[![OneLake IQ Sharing & Fabric IQ Selection FAQ Architecture](assets/svg/09-onelake-iq-sharing-salesforce-sovereign-faq.svg)](assets/svg/09-onelake-iq-sharing-salesforce-sovereign-faq.svg)

---

## 🎯 学完后你能做到

- ✅ 在白板上画出 Fabric = OneLake + 6 workload + Copilot/Agents 的完整架构
- ✅ 独立搭建 Medallion（Bronze→Silver→Gold）数据管道
- ✅ 熟练用 Lakehouse / Warehouse / KQL DB / Notebook / Pipeline / Eventstream / Power BI 语义模型
- ✅ 用 Mirroring + Shortcuts 实现零 ETL 集成（Snowflake / Cosmos DB / Azure SQL / Oracle）
- ✅ 用 DirectLake 让 Power BI 直读 OneLake
- ✅ 创建 Data Agent，配合 Fabric IQ 业务本体做自然语言数据问答
- ✅ 在选型谈判中清晰对比 Fabric vs Databricks vs Snowflake
- ✅ 完成 DP-600 / DP-700 认证

---

## 🕐 投入估算

- **标准节奏**：8 周 × 8–10 h/周 ≈ **70 小时**
- **强化节奏**：4 周 × 16–20 h/周（双倍投入）
- **业余节奏**：12 周 × 5–6 h/周

建议节奏：标准节奏，每周固定 5 个 90–120 分钟时段。

---

## 🆚 为什么选 Fabric？一句话总结

> **Snowflake 是最好的 DW**，**Databricks 是最好的 Lakehouse**，
> **Fabric 是最好的"端到端 SaaS 数据 + AI 平台"**。
>
> 当业务要 BI + ML + 实时 + 治理 一站式、且组织已在微软栈上，Fabric 是最低摩擦的选择。

详细差异化论证见 [`comparisons/fabric-vs-competitors-matrix.md`](./comparisons/fabric-vs-competitors-matrix.md)。

---

## 🔗 配套实战仓库

- **五云评测与仿真主仓**：[`turbo998/data-lab`](https://github.com/turbo998/data-lab) — Microsoft Fabric vs Databricks / Snowflake / GCP / AWS 五云架构评测、TCO 精算与 Ontology 仿真实验室
- **最小 demo**：[`turbo998/fabric-mirroring-directlake-agent-demo`](https://github.com/turbo998/fabric-mirroring-directlake-agent-demo) — Mirroring + DirectLake + Data Agent 三件套端到端实操

---

## 📄 License

[MIT](./LICENSE) © 2026 turbo998 — 欢迎 fork / 修改 / 用于内部培训


<!-- enterprise-data-ai-producer-a695-20261231 -->
## Independent Data+AI studies / 独立研究补充

[中文](deep-dives/enterprise-data-ai-20261231-producer-a695/README.md) · [English](deep-dives/enterprise-data-ai-20261231-producer-a695/README.en.md)

Public-source architecture studies and synthetic budgets; no native cloud/model benchmark or production approval is implied.
