# 企业 Data+AI 学习路径 · 2026-12-26

[English](enterprise-data-ai-20261226.en.md) · [Data Lab主包](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226)

学习目标：用客户业务语言解释数据粒度、湖仓层次、当前权限、原生组件选型与完整成本，不用产品headline代生产验收。

## 1. 零售退款：事实、对账与authority

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-returns-refund-reconciliation-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-returns-refund-reconciliation)

画出OMS/WMS/支付→raw事件/快照→silver键/币种/version→gold对账→当前允许BI/Agent→人审case。解释CT/CDC/offset、Fabric目标权限和AWS Synced为何不是同一个合同。

作业：合成申请140、结算120、差额20；unknown/不完整/未成熟HOLD、partial/负冲正保留。源码只核声明，不认证source/payment或授权退款。

## 2. 财产保险受理：原文、字段与corefacts

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/insurance-property-claims-intake-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/insurance-property-claims-intake)

比较DI/CU、Databricks、Cortex、DocumentAI与Textract的实际API、页与schema/error合同；原文保护/currentrights、confidence、完整性与责任批准不同。

作业：页选范围/总页数、partial/NULL/缺字段、版本/币种冲突及A2I新客HOLD；不以confidence/引用代客户label准确率或真实理赔。

## 3. 供应商scorecard：规则、分母与authority

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-supplier-quality-scorecards-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/manufacturing-supplier-quality-scorecards)

比较Fabric NOT ENFORCED、Lakeflow actions、DMF/expectation、Knowledge DataScan与Glue DQDL作用对象；原始检验群体与技术DQ比例不同。

作业：合成75%已决合格/80%完成，pending/unknown、allpending/empty/incomplete HOLD；保留drop/quarantine分母与currentrole，采购/QMS动作独立。

## 4. 监管数据产品：source/release/receipt

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-regulatory-data-products-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/financial-regulatory-data-products)

解释业务截止/接收更正/platform版本，保存approvedrelease与parent/receipt；history/retention/Synced不认证关账或监管受理。

作业：counterparty/currency/schema/late/unknown/currentrole、原版修订与受保护archive；AI只读解释，不提交或伪填合规。

## 5. SaaS支持：可信身份、权益与RAG

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-support-entitlement-rag-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/saas-support-entitlement-rag)

分清currentplan authority、SQL/文档读权、nativeAgent/toolscope和保存回答；不能用prompt/docs指定authscope。

作业：Search2026-10-01列明ACLGA/两个identity、Geniewholevolume、Cortexwarning/omission、BQroles与ManagedKB；缺证据HOLD，业务动作独立。

## 6. 营销实验：unit、语义与因果review

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-campaign-experiment-metrics-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-campaign-experiment-metrics)

统一assignment/eligibleunit/window与conversion，区分endpoint rollout、语义指标、Approx、partner控制和真实统计因果。

作业：合成5%/6%、+1pp/+20% descriptive-only，unknown/不完整/未成熟HOLD、zero baseline相对未知；不报p值/CI/赢家或触达。

## 7. 医药渠道：商业purpose/合同与authority

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/pharma-channel-rebate-contracts-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/pharma-channel-rebate-contracts)

区分合同引用、净销量、候选计提、批准应付与结算。真实字段分类、currentread与cloud/featurecoverage分别核，不把商业标签或BAA认证全应用。

作业：合同version、pack/unit/currency/return、currentrole/保护/expiry/retention，法务财务人审与ERPauthority独立；无PHI/临床或真实付款。

## 8. 数据产品exit：read/copy/metadata/AI

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-data-product-exit-sharing-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/saas-data-product-exit-sharing)

对比OneLakeidentity、OpenSharingasset、Snowflakedirect/fulfillment、BQegress与LFlink/targetgrants。许可证/tenant/oldcopy独立，不从引用推全迁或全删。

作业：合成月差2000但24月多8000；metadata/SQL/RLS/AI、currentrights/cutover/hold逐项核，禁止绕保护或实际导出。

## 9. 订阅群体：normalizedMRR与NRR/GRR

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-subscription-retention-contracts-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/saas-subscription-retention-contracts)

区别customer/subscription/invoice/payment与currentfeatures，保留MRRconfig/period/UTC/sourceversions；采集/semantics不代财务确认。

作业：合成NRR110%/GRR80%、expansion60/contraction40、新50排除；GRR逐membercap，unknown/不完整HOLD，原生报告与企业合同单独核。

## 10. 订单积压：事实类型与批流/刷新

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-order-backlog-snapshots-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/manufacturing-order-backlog-snapshots)

Flow/balance/milestone不能混算，periodic余额跨日不加。Batch/Kappa/Lambda按合同选择，snapshot完整性/CDCsequence与native刷新不同。

作业：partial/缺key、late/replay、DT/MV依赖/AutoMV、semanticcache/currentrole/HOLD；AI不直接ERP/设备动作。

## 11. 商品hybrid：检索、读权与可售

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-product-hybrid-retrieval-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-product-hybrid-retrieval)

比较Search/AI Search/Cortex/BQ/KB与PG/独立stores，明确filter/tenant/source/embedding/stockgate，不能用partition或score认证全应用。

作业：exact/ANN/hybrid同scope、强filter/pack/版本/lookup/cache；sameDimension不同space要重建，currentcommerceauthority独立；无召回/模型bench。

## 12. 加盟portal：身份、数据、许可与AI

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-franchise-embedded-analytics-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-franchise-embedded-analytics)

五平台embedding model/data subject/license与AI接口不同，trustedserver核加盟scope，不从visualfilters或frame域认定隔离。

作业：PBI脚注/RLSidentity、publisher/SP、SIS service/viewer、Looker属性/edition与QuickSightmeter、expiry/cache/export负测；不mint真实URL/token。

## 13. 批量资料：expectedID与逐文档证据

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-document-batch-and-questions-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/financial-document-batch-and-questions)

区分Global/DataZone、AI Async、SQLrowerrors、Google/AWSnativepayload；job百分比不是modelquality，batch与online问数不同。

作业：合成5IDs/4results/error/missing/HOLD、complete但仍publish=false；schema/citations/currentrights与重跑/发布authority独立，不跑模型。

## 14. 指标与 Agent 上下文各有 owner

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/insurance-semantic-data-agents-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/insurance-semantic-data-agents)

练习：定义经营保费的期间/状态/币种/粒度及 canonical SQL/DAX，解释 IQ binding/optional Graph、PrepAI 导入、trusted/eval-only、Ontology drift、metadata/data 角色和 required tool 的不同门禁。缺来源/口径/权利就 HOLD，不做金融动作；本研究未跑 Agent。

## 15. 从 capture 到 gold 分别验收

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-oltp-cdc-platforms-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-oltp-cdc-platforms)

练习：固定会员订单的 keys/tenant/delete/TTL/schema/初始覆盖，再比较 managed 当前副本、可重放事件和 SaaS/ADF 编排。解释源日志保留、幂等、DDL/精度NULL、目标权限与完整报价；EOS/connector green 不代表业务一次或当前事实，不跑生产 CDC。

## 16. current reader 与 derived 数据分别验收

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-cross-engine-data-permissions-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-cross-engine-data-permissions)

练习：合成 a/b + b/c 的 union，不是 intersection 或重复计数；unknown/incomplete HOLD。解释 engine Member 不等 reader Member、source政策不自动保护index、refresh/EXCEPT与role/context差异；逐入口负测，未运行真实权限系统。

## 17. PIT、latest、exact 与业务资格分开

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-online-feature-store-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-online-feature-store)

练习：设计标签/event/available time、NULL/更正和版本合同，解释 materialization interval、CDF/publish、online refresh/target lag、TTL 与当前 catalog/consent。列出特征/模型/P95/lift 的独立验证，不跑模型或使用真实画像。

## 18. 归因、提醒、配置与对账

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-analytics-cost-controls-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/saas-analytics-cost-controls)

练习：设计可信 tenant tags、usage/price 时间、idle/residual 分类及 scope/SLA。解释 smoothing/consumer throttle、usage policy 非 hardcap、monitor遗漏、bytes/slots与RPU差异。不得用缺价格填0或自动停服务；预算算术不是账单验收。

## 19. 文档 lifecycle 不等 index green

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-rag-document-lifecycle-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/financial-rag-document-lifecycle)

练习：定义原文/parent/chunk/version/ACL、gold 指标及 cache/store/refs owners。解释 parsing 与 projection、内容/撤权/删除、source/direct/sync 的不同收据与失败门禁。无真实金融资料或删除/模型操作。

## 20. 实时看板不等 finalized cohort

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/gaming-lambda-kappa-analytics-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/gaming-lambda-kappa-analytics)

练习：设计 identity/day/late/final、Lambda替换口径或Kappa重放合同；解释 watermark、source duplicates、ACK/commit/log、sink副作用、snapshot与retained events。无实际玩家数据、stream任务或营销动作。

## 21. 供应商 scope、share 与 consumer 分开

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-supplier-data-sharing-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/manufacturing-supplier-data-sharing)

练习：定义最小产品/单位/as_of/owner，解释 tenant scope、provider/consumerpolicy、pointer/target、direct/SSAcopy、exports/cache/retention。共享读不代ATP/采购权，报价不全不能排名。

## 22. 开放格式不等全平台可搬

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-open-table-interoperability-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-open-table-interoperability)

练习：设计 catalog/currentversion、schema/drop、readerwriter/FGA/client 与升级兼容矩阵；解释 lastsuccess、metadata lag、V3单向升级与完整BI/AI/jobs/DR/许可迁移。未跑表或format升级，不展开存储引擎源码。

## 23. Commercial purpose 不等 provider badge

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/healthcare-procurement-controls-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/healthcare-procurement-controls)

练习：设计 non-sensitive 商业数据的 purpose/字段/机构/期间、gold SQL 与合同 RAG；解释 PHI join重新分类、BAA/profile/edition/feature/region、metadata/log/derived 与客户控制。不得用badge认证应用或处理患者数据。

## 24. 风险线索不等资金处置 authority

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/banking-risk-streams-and-review-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/banking-risk-streams-and-review)

练习：设计PIT/online/NULL/age/version、trustedcase/currentrights与policy/RAG出处；解释EOS/日志、timeout/fallback与legacyavailability。未验证模型/风险/收益，不运行金融动作。

## 25. 维护业务反馈不等设备控制

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-maintenance-operations-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/manufacturing-maintenance-operations)

练习：设计asset/workorder/context/as_of、模型签名/版本、batch-v-online、capture与closedlabels、planner/CMMS审批。未闭合工单不默认负例、服务green不认证设备安全；不写机械参数或运行设备。

## 26. Declared60不等fullATP/预留权

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/supplychain-stock-evidence-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/supplychain-stock-evidence)

练习合成quantity/age/完整性边界，解释HOLD/NULL/signeddeficit与false写权。比较keys/单位/sourceas_of、snapshot/targetlag/applywatermark/Synced和ERP正式authority。未跑真实库存/云或ERP。

## 27. SQL response、trusted 与 result 分开

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-question-to-sql-contract-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/saas-question-to-sql-contract)

练习：设计metric/source/tenant/period、canonicalquery、templates/currentidentity/result证据；解释PrepAI/Q&A、Genietrusted/evalonly、CortexSQLAPI、BQroles与Quickmodes。Openguard需独立PoC，未跑SQL/model。

## 28. Backupgreen不是fullSaaS恢复

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-analytics-recovery-contract-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/saas-analytics-recovery-contract)

练习依赖清单与RPO/RTO目标，解释HA/DR/corruption、data/runtime/currentrights、consumer/metrics与实际receipt。Nativegatedscope、regions/keys/history/roles和全价分别核；未演练不认证SLA。

## 29. 五平台按客户画像进PoC，不按logo评级

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-lakehouse-platform-fit-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/enterprise-lakehouse-platform-fit)

练习从business/source/identity/skills画五data/AI路径，解释zeroETL/zeroCopy、serverless/ops、openformat/fullapp出口和完整TCO。Source/rights/regionhardgates不能由便宜单价抵消；nativebench未执行。

## 30. ALM身份不代queryreader

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-data-agent-release-gates-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-data-agent-release-gates)

练习release/rollbackmanifest、draftpublished/stage、source/metric/roles与consumer，同问题集和roundtrip；解释ALMSPN限制、依赖/pairing/Preview文件差异。未部署不认证quality/rights。

## 31. 翻译不是metric/rights，history不是results

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-multilingual-question-routing-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-multilingual-question-routing)

练习original→approvedintent/metric/entity/period/currency→获准native或app语言→currentquery/ACL→versionedresult→review。解释FabricEnglishonly/chatcaps与Cortexpriorresults限制，未测中文quality不评分。

## 32. CleanRoom不是直接sharing或匿名证书

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-partner-cleanroom-boundaries-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/retail-partner-cleanroom-boundaries)

练习purpose/gold→roles/code/rules→outputs→consumer→独立activation，比较四cleanroom与Fabric分享替代。Google仅indexed；不造privacy/因果/性能数据。

## 33. Query金额与doc说明必须对齐期间/币种/版本/读权

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-hybrid-answer-evidence-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/financial-hybrid-answer-evidence)

练习Goldquery+DocRAG→双evidence→currentrights/coverage→conflictgate→review，不以quote/rank代canonical金额，不用owner/indexcache补被拒的reader。Nativequality未测，交易authority独立。

## 34. Chat与query/page成功不代全量报送

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-regulatory-report-delivery-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/financial-regulatory-report-delivery)

练习reportcontract→source/query→fullpages/chunks→artifact/hash/controls→approval→receipt，解释chatcap、truncation/expiry、API/resultstorage权限。Unknown/HOLD不0；未native运行或报送。

## 35. Readonly child不代parent actionauthority

[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-data-agent-tool-boundaries-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261226/saas-data-agent-tool-boundaries)

练习trustedtenant→currentreader/query→evidence→parentreview→独立actionapproval/target→receipt。ALM/query与consumer模式不混，拒绝/未知HOLD，无真实tool执行。

## 学习完成条件

- [ ] 清楚区分业务事件、当前快照和分析指标
- [ ] 能画数据平面与身份/权限/版本控制平面
- [ ] 能解释五平台不同native路径和失败边界
- [ ] 不把GA、Preview、未取到报价和未实测混为成功
- [ ] 能列出客户PoC门禁和含双跑的完整TCO

只维护学习编排，不复制内部课件或主包实现。AI-assisted public-source synthesis。
