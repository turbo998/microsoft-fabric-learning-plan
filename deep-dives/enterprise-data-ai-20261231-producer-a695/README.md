# 独立企业 Data+AI 架构选型研究 · 2026-12-31

[English](README.en.md) · [Data Lab source](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261231-producer-a695)

> 公开资料架构判断与合成支持预算，不是云端/模型基准、厂商报价或生产批准。主包使用独立 producer 命名空间，不覆盖其他本班成果。

## 1. 银行反欺诈架构 FAQ：交易决策、特征新鲜度与调查队列分开验收

**A｜保留现有决策，异步调查**：适合已有支付风控、希望改进调查和报表的团队；湖仓不进入交易同步依赖。[S1][S2]

交易决定、在线特征、调查读模型与人工案件是四个合同；五条数据路径均不能自动继承支付授权。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/banking-fraud-decision-analytics-separation-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/banking-fraud-decision-analytics-separation/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/banking-fraud-decision-analytics-separation/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/banking-fraud-decision-analytics-separation/architecture.zh-CN.svg)

## 2. 企业 Data Agent 发布 FAQ：答案正确、当前授权与证据可追溯必须分别过门

**A：单一治理域内的问数**，优先使用已有平台的原生 Data Agent，但业务口径、当前读权、查询结果与证据必须分别验收；原生体验不是发布证明。[S1][S3][S6][S8]

发布同时要求语义、结果、当前权限与溯源；回归总分不能覆盖任何硬性门禁失败。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/data-agent-release-evidence-gates-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/data-agent-release-evidence-gates/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/data-agent-release-evidence-gates/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/data-agent-release-evidence-gates/architecture.zh-CN.svg)

## 3. 企业数据新鲜度 SLO：源提交到 Agent 证据，不能只看连接器绿色

**A：周期经营分析。** 已有 SQL/BI 团队、业务容许定期发布，复用批次与既有语义层；明确每个答案的业务截止点，不因“实时”新增流平台。

端到端新鲜度、完整性、语义版本和当前读权必须同时成立；产品可用性不能替代这些门禁。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-business-freshness-slo-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-business-freshness-slo/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-business-freshness-slo/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-business-freshness-slo/architecture.zh-CN.svg)

## 4. 企业五平台 TCO 选型 FAQ：先对齐工作负载，再比较完整方案

**路径 A：间歇 BI**。先评估按需扫描或可暂停计算；已有 Power BI、SQL 仓库或云治理团队时优先复用。启动、保留、BI 许可和后台任务不能漏算。[S1–S3][S7][S10][S12]

先验证业务等价，再核全链路 TCO；A/B 支持预算不代表厂商账单或等价算力。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-five-platform-workload-tco-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-five-platform-workload-tco/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-five-platform-workload-tco/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-five-platform-workload-tco/architecture.zh-CN.svg)

## 5. 企业制度 RAG 选型 FAQ：索引刷新不等于撤权与缓存失效

**A：已有 PostgreSQL 团队**，可先验证 pgvector + SQL/RLS；权限与内容尽量同事务维护，但外部制度库的授权同步和答案缓存仍须另做。[S6][S7]

内容刷新、撤权生效、在线删除和答案缓存失效必须分别验收；湖仓治理不自动覆盖所有检索副本。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-vector-permissions-refresh-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-vector-permissions-refresh/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-vector-permissions-refresh/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/enterprise-vector-permissions-refresh/architecture.zh-CN.svg)

## 6. ERP 迟到更正 FAQ：铜银金分层不能替代更正与关账合同

**A｜批处理优先**：日报、月结可等待约定刷新，且源系统只提供获准快照/批量导出时，用可重跑批次修复受影响期间；不是只重算最近几天。[S1]

先定义更正与关账合同，再选择A批、B单逻辑流或C双合同双路径；分析层无总账改写权。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/erp-medallion-corrections-batch-stream-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/erp-medallion-corrections-batch-stream/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/erp-medallion-corrections-batch-stream/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/erp-medallion-corrections-batch-stream/architecture.zh-CN.svg)

## 7. 金融监管报送 FAQ：批准的数据发布，不能由当前 BI 重算结果替代

**A｜只看当前经营或风险 BI**：复用现有平台与时间旅行排障，但明确标为当前视图；它不是已批准的报送版本。[S2][S4][S6][S13]

当前 BI、可复算发布、锁定证据与外部接收是四个合同；五个平台都不能用一个时间戳替代它们。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/financial-regulatory-release-reproducibility-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/financial-regulatory-release-reproducibility/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/financial-regulatory-release-reproducibility/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/financial-regulatory-release-reproducibility/architecture.zh-CN.svg)

## 8. 财报研究选型 FAQ：先对齐财期与重述，再合并指标和引文

**已有 Fabric/Power BI 指标体系**：Data Agent 负责受治理表与语义模型问数；原始财报走独立文档检索，应用按财期、版本和当前读权合并证据。不能把 PDF 放进 OneLake 就宣称 Data Agent 已能直接问文档。[S1–S3]

必须同时匹配发行人、期间、口径、修订、单位和当前读权；指标与文档任一不满足就显示缺口，不生成确定性结论。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/financial-report-evidence-periods-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/financial-report-evidence-periods/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/financial-report-evidence-periods/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/financial-report-evidence-periods/architecture.zh-CN.svg)

## 9. 游戏与 SaaS 留存选型 FAQ：迟到事件不仅改变分子，也会重开分母

**A：日级经营决策，先选批处理。** 从保留的原始事件重算已成熟 cohort，公开截止时间和修订号；SaaS 小团队不必为留存日报新增全天流平台。

事件时间决定 D1 归属，as_of 决定当时可知内容；watermark 不冻结业务分母。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/gaming-retention-late-event-cohorts-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/gaming-retention-late-event-cohorts/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/gaming-retention-late-event-cohorts/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/gaming-retention-late-event-cohorts/architecture.zh-CN.svg)

## 10. 制造供应链库存选型 FAQ：共享可见不等于可并发分配

**A：跨工厂成品与关键物料可见、缺料分析**，允许明确的数据年龄、只读查询且已有 SQL/Power BI 团队时，先验证受支持的托管镜像。镜像减轻采集工程，不把分析副本变成可预留库存。[S3][S4]

五条是候选分析组合，不是五个交易库存引擎。任何写动作必须回到获准的共同预留与 ERP/WMS 流程。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/manufacturing-inventory-allocation-freshness-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-inventory-allocation-freshness/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-inventory-allocation-freshness/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-inventory-allocation-freshness/architecture.zh-CN.svg)

## 11. 制造业预测性维护 FAQ：模型告警先评审，工单权威留在 EAM

**A｜计划性评审**：已有湖仓和计划员、业务允许定时批次时，先用版本固定的批量评分与候选队列，不为“实时”新增常驻流平台。[S3][S14]

遥测接入、分析就绪、候选评审和 EAM 状态转换是四份独立合同；任何湖仓都不自动获得操作权。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/manufacturing-maintenance-workorder-loop-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-maintenance-workorder-loop/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-maintenance-workorder-loop/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-maintenance-workorder-loop/architecture.zh-CN.svg)

## 12. 制造业库存口径 FAQ：产品、包装单位与 BOM 必须按业务时点关联

**A：单一 ERP 已发布可靠基础单位快照**：复用既有平台做日终只读数据集；保留原数量、单位、源基础数量及快照时点。适合少量工厂和 SQL/BI 团队，不必先上 MDM。

产品身份、单位换算、BOM 选择和事实可加粒度是四份独立合同；湖仓不自动解决任何一份。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/manufacturing-product-units-master-data-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-product-units-master-data/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-product-units-master-data/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/manufacturing-product-units-master-data/architecture.zh-CN.svg)

## 13. 药企经销合同分析 FAQ：指标权限与条款引用必须分别验收

**A：只问获准销售指标**，优先使用现有 BI 与已批准口径；不为每个数字引入文档检索。指标需携带期间、币种、口径版本和可读范围。[S1][S2]

批准指标、有效条款、当前读权和业务审批是四个独立合同；引用和 Agent 回答都不授权返利或对外宣传。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/pharma-commercial-contract-analytics-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/pharma-commercial-contract-analytics/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/pharma-commercial-contract-analytics/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/pharma-commercial-contract-analytics/architecture.zh-CN.svg)

## 14. 零售导购检索 FAQ：精确 SKU、混合召回与当前可售资格分开验收

**A：已有 PostgreSQL 且团队希望减少组件**，先验证 SKU 等值查询、PostgreSQL 全文检索与 pgvector 的组合。融合排序由应用/SQL 负责；过滤后的 ANN 召回和数据库资源隔离必须实测。[S5]

精确 SKU 不是语义相似；索引有库存字段不等于当前可买；删除与重建必须阻止旧版本复活。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/retail-catalog-hybrid-retrieval-lifecycle-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-catalog-hybrid-retrieval-lifecycle/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-catalog-hybrid-retrieval-lifecycle/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-catalog-hybrid-retrieval-lifecycle/architecture.zh-CN.svg)

## 15. 零售问数选型 FAQ：先锁定指标与语言合同，再选 Data Agent

**A｜已有认证经营指标**：优先让问数调用原有可执行度量。Fabric semantic model/DAX、Genie 的 metric view 或受审 SQL、Snowflake Semantic View 都比重新猜测“销售额”口径更合适；三者不是相同对象。[S2][S5–S8]

指标语义、语言支持、上下文绑定、执行权限与实际结果是五个不同验收对象。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/retail-data-agent-metric-language-contract-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-data-agent-metric-language-contract/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-data-agent-metric-language-contract/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-data-agent-metric-language-contract/architecture.zh-CN.svg)

## 16. 零售会员数据产品 FAQ：统一身份不等于用途同意或当前访问权

**A：只做获准会员分析**，复用现有湖仓和受治理快照；记录身份映射版本、允许用途与各源水位，不把 customer360 表当成“随处可用”。

身份关联、处理用途、当前读者权限和会员业务权益分开建模；每条派生与导出路径重新验权。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/retail-membership-consent-data-products-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-membership-consent-data-products/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-membership-consent-data-products/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-membership-consent-data-products/architecture.zh-CN.svg)

## 17. 零售湖仓迁移 FAQ：开放表格式不等于可退出的目录、指标和 BI

**A｜保留权威、只读共存**：现有销售看板不能中断，只需新引擎访问数据时，保留原目录与语义层，先验证只读桥接。开放文件不自动迁走指标、权限或报表。[S1–S3]

文件、目录提交、业务指标、当前权限和 BI 路由分别通过，才允许批准退出旧平台。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/retail-open-table-migration-semantic-exit-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-open-table-migration-semantic-exit/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-open-table-migration-semantic-exit/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-open-table-migration-semantic-exit/architecture.zh-CN.svg)

## 18. 零售订单取消选型 FAQ：当前状态镜像不能替代业务事件回放

**只问“当前还有多少待发货订单”**：已有 Fabric/Power BI 且来源受支持，优先验证 Mirroring；无需先建 Kafka 平台。副本、权限和 Gold 可读时效要分别验收。[S1–S4]

镜像、事件账本、业务语义、当前身份和支付权威是五个不同的验收对象。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/retail-order-cancellation-state-events-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-order-cancellation-state-events/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-order-cancellation-state-events/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/retail-order-cancellation-state-events/architecture.zh-CN.svg)

## 19. SaaS 分析导出治理 FAQ：看得见报表，不代表可以交付任意明细文件

**A：允许普通文件、偶发自助分析**。已使用成熟 BI、接受文件落地后无法由原报表撤回，可选原生可视化导出；分别核验查看、明细、导出格式与目标设备权限。[S1][S12][S13]

查看、明细、缓存、任务、文件五类权限分别验收；A 原生、B 代理、C 禁明细按合同选，不按最低假设成本选。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/saas-analytics-export-governance-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-analytics-export-governance/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-analytics-export-governance/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-analytics-export-governance/architecture.zh-CN.svg)

## 20. SaaS BI+AI 隔离 FAQ：计算上限不能替代预算与服务等级边界

**A：共享计算加准入和错峰**适合可接受等待的内部报表、试点或低风险租户；必须先约定数据年龄和排队策略，不承诺付费 SaaS 的严格交互时延。

计算、共同预算、数据权限和依赖可用性分别验收；专池不自动提供租户隔离或端到端 SLO。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/saas-bi-ai-workload-isolation-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-bi-ai-workload-isolation/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-bi-ai-workload-isolation/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-bi-ai-workload-isolation/architecture.zh-CN.svg)

## 21. SaaS 嵌入式分析选型 FAQ：看板用户不等于数仓查询身份

**A：面向外部客户、统一产品体验**，优先评估应用持有 BI 访问权、后端绑定租户上下文的嵌入路径。应用必须负责客户认证与授权；语义层 RLS 不等于数仓识别了真实用户。[S1][S4][S16][S17]

RLS、源端委派、客户独立内容和独立计算是四个不同合同；任一 AI 问数入口都必须重新确认身份链。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/saas-tenant-embedded-query-identity-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-tenant-embedded-query-identity/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-tenant-embedded-query-identity/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/saas-tenant-embedded-query-identity/architecture.zh-CN.svg)

## 22. 供应商库存共享 FAQ：撤销未来读取，不等于收回已交付副本

**A｜原生只读共享**：双方已有兼容平台、接受源端可用性依赖，且能把发布对象收敛到该伙伴可见范围时优先。先发布伙伴专属最小数据产品，再授权；不要把“只读”误当“不能复制”。[S1][S5][S7][S9][S11]

发布范围、消费者身份、源到端新鲜度、未来撤权与历史副本处置必须分别验收。

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/supplychain-partner-inventory-sharing-selection-faq.md) · [H5 source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/supplychain-partner-inventory-sharing/workbench.zh-CN.html) · [7-Card source](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/supplychain-partner-inventory-sharing/cards.zh-CN.html) · [SVG](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-20261231-producer-a695/enterprise-data-ai-20261231/supplychain-partner-inventory-sharing/architecture.zh-CN.svg)

## 评审练习

- [ ] 冻结业务合同、身份、历史与时效要求。
- [ ] 解释真实选型分界，不按功能数量排名。
- [ ] 填齐报价项或保留未知，设计获准 PoC。

AI-assisted public-source synthesis. No internal decks or customer data.
