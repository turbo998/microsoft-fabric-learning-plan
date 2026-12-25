# 企业 Data+AI 学习路径 · 2026-12-25

[English](enterprise-data-ai-20261225.en.md) · [Data Lab 主包](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225) · [Azure 工作坊](https://github.com/turbo998/Azure-Infra-Lab/tree/main/workshops/enterprise-data-ai-20261225)

目标不是背功能名，而是能解释“客户已有这些数据和团队，为什么先选这个候选，什么证据不足就不能上线”。本路径只引用公开来源；合成工程预算不是云报价、模型评测或客户收益。

## 1. 零售会员分析：从业务指标到受治理问数

阅读 [中文六段 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-member-analytics-governed-questions-selection-faq.md) 和 [English](https://github.com/turbo998/data-lab/blob/main/docs/retail-member-analytics-governed-questions-selection-faq.en.md)。
在 [专题资产](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-member-analytics-governed-questions) 打开工作台、五平台 SVG 和七卡。

**要能画出来**：POS/电商/CRM→铜银金→指标语义层→只读问数；推荐特征→独立在线服务。控制平面是有效身份、门店/列权限、指标版本、同意、审计与预算，不是再加一条数据流水线。

**要能讲清楚**：Power BI/OneLake 客户先评估 Fabric，Unity Catalog 客户先评估 Genie，Snowflake 客户先评估 Cortex Analyst，Google/AWS 客户先验证本云路径；不是同一问法下凭品牌固定排序。

**要能指出限制**：Fabric Data Agent 概念文档说 GA，但 Ontology 和部分源配置/模板是 Preview；不直接支持 PDF，当前文档不支持非英文问数。原生语义与门店权限不自动授权营销或交易。

**离线练习**：将报价工作表的计算项留空，确认不能得到零成本；填入七项每月 0.01 USD、迁移 0.03、旧平台月费 0.02、周期 12 个月、重叠 2 个月，应得到 0.91 USD。这里只验证合成分币算术，不代表厂商报价。

**客户 PoC 作业**：用同一净销售额定义，分别让门店、区域和集团有效身份提问；记录指标期间、生成查询、拒绝范围、数据水位、语言与完整 P95。禁止拿页面可交互证明原生权限生效。

## 2. 制造库存 CDC：复制、业务版本与权威事务

阅读 [库存 CDC 双语主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-inventory-cdc-medallion-selection-faq.md)，在 [专题资产](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/manufacturing-inventory-cdc-medallion) 运行五种离线库存声明。

**架构练习**：画出 ERP/WMS→快照+CDC→铜银金→库存与预留双水位→协同看板；权威 OLTP 订单预留独立。日计划可以批，重放同一流考虑 Kappa，确需独立低延迟路径与批量对账才考虑 Lambda。

**源合同练习**：说明数据库镜像与 metadata shortcut 为什么不同；指出源权限不自动传播、TTL/显式删除、DDL/reseeding 和源日志保留的差异。不要把 Kafka topic、Snowflake Stream 或 ADF checkpoint 当成同一对象。

**离线验收**：库存 120−预留35−待出10−安全15=60；预留45秒旧、教学最大30秒时HOLD；预留未知时quantity=null。库存50−45−10−15=−20，不截成0。所有情形都不授予业务写权。

本地复现：`node --test docs\enterprise-data-ai-20261225\inventory-review.test.cjs`（在 Data Lab）。这是声明算术测试，不是 CDC 或原生权限验收。

## 3. 金融财报：结构化指标 + 非结构化解释

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-earnings-mixed-rag-selection-faq.md) · [双分支 SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/financial-earnings-mixed-rag)。

画出指标→金层→SQL/语义查询，与文件→解析/页码/披露版本→权限检索两条路径。答案合成前对齐公司、报告期、GAAP、币种/单位和披露版本；原始财报与重述数据冲突时必须解释或 HOLD。

权限练习：区分 Search caller 与 delegated 文档用户；OneLake permission preservation 仍是 preview 且排除 shortcut-derived content。Cortex Search owner's rights 也不能当 caller table RLS。检索引用不授权金融行动。

成本练习：分别计入解析、embedding/index、SQL、retrieval/rerank、planning/generation 和支持；原生编排减少代码，不自动保证财报数值或引用正确。

## 4. SaaS 嵌入：三个租户边界

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-embedded-tenant-analytics-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-embedded-tenant-analytics)。

说明客户路由、原生数据身份、计算池为何不同；比较共享模型 RLS/OLS、客户 workspace/model 与混合容量。不得用前端 tenant 参数作授权事实。

辨析练习：F64 组织阅读资格不是外部 App owns data 的通用最低容量；profile 不是独立 Entra/Fabric REST 身份；external Databricks embed 无 Ask Genie；AWS anonymous 是 Quick 未注册而非 SaaS 未认证。

验收作业：同报表在两客户身份、改过滤、旧缓存和导出路径下检查资源范围；逐租户 P95 与数据授权分开，不以平均指标批准上线。

## 5. 保险流式调查：线索与金融决定分开

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/insurance-streaming-investigation-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/insurance-streaming-investigation)。

画出事件档案→规范化→版本化线索→案件证据→人审→权威赔付系统。区分数据质量、异常和欺诈事实；不设计自动拒赔或个人风险判断。

说明 Activator 异步动作、Operations Agent 5 分钟规则查询与 creator 委托权；说明 Dataflow/Flink 的 exactly-once/checkpoint 为什么不覆盖所有外部副作用。

验收作业：检查重复、更正、迟到、缺字段和模型不可用的案件路径，保留批准版本与真实业务回执。模型准确率未测，不填误报/漏报分母。

## 6. 企业客服 Hybrid Search：准确词与权利

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-support-hybrid-retrieval-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/enterprise-support-hybrid-retrieval)。

解释 keyword/vector/fusion 的职责，不把相似度当 confidence 或文档授权。画出权威文档→解析/ACL引用→关键词/向量索引→获准检索→适用答案；索引和缓存生命周期独立。

比较 Azure AI Search、Postgres pgvector、Databricks AI Search、Qdrant、Milvus 的现有团队、权限合同与运维责任。官方图标来源与哈希在主包 assets；不以产品名称推定成熟度或行级权限。

验收作业：同错误码不同版本、无权客户文档、撤权和已删 chunks；测强 filter 下的召回及整链 P95。换 embedding 要重算兼容空间，不因维度相同直接搬迁。

## 7. 五平台 TCO：合同价、真实 usage 与迁移期限

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/five-platform-tco-migration-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/five-platform-tco-migration)。

说清 CU/DBU/credit/slot/RPU 为什么不能当等价性能；F0/on-demand preview 为什么不是免费/硬账单 cap；effective_cost 缺失为什么不能补0。

合成作业：旧月费20000、新16000、迁移42000、旧重叠3月、周期18月，得到102000过渡、25.5月简单回本和390000迁移周期成本。与不迁移360000比较，多30000，不是“年省48000”。

客户 PoC 作业：补齐同服务合同的性能/权限/恢复证据和七类报价，再评估共存/迁移/退出。不从公开 query 单价推出全平台收益。

## 8. 医疗商业分析：用途、合同与派生路径

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/healthcare-commercial-data-governance-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/healthcare-commercial-data-governance)。

限定采购/库存/服务运营/渠道分析，不作临床判断。按实际字段/关联分类最小必要数据；受限铜银层、获准金层和输出/日志/缓存不同。

解释 BAA/in-scope service 与客户应用合规的区别；按具体cloud/edition/feature/region核范围。美国 HIPAA 不是全球统一规则，产品徽章或匿名ID不批准外部分享。

synthetic 作业：验证有效身份、受限列、细分汇总、prompt/log/export/cache和撤权；真实数据须客户隐私/法务批准。本路径不给合规/匿名化成绩。

## 9. 游戏/SaaS cohort：精确日、滚动与归因

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/gaming-cohort-retention-attribution-selection-faq.md) · [SVG/H5/七卡与合成 summary](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/gaming-cohort-retention-attribution)。

同一4人cohort：精确D7为25%，D7到D10滚动为75%。差异来自定义；重复event和cohort外用户不增加分子。固定active/identity/calendar/截止版本。

离线作业：切换 immature/empty/incomplete，确认rate=null/HOLD而非0%；测试重复与冲突ID。复现：`node --test docs\enterprise-data-ai-20261225\cohort-retention.test.cjs`。

解释 exact/approx标量与state区别；明确描述性留存不证明广告因果或授权触达。函数只核声明，不验证真实玩家/时区/来源。

## 10. 制造维护：模型时间与组件生命周期

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-maintenance-business-loop-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/manufacturing-maintenance-business-loop)。

画出资产/时间质量→获准标签/PIT/online 特征→版本化候选→人审工单→CMMS/EAM 实际结果反馈；不连接现场控制。

指出退役 Fabric Detector item 与仍可用 KQL 函数不同，Lookout/Model Monitor 新客资格须复核；不要从旧概览或链接推定现行能力。

时间练习：标签时点只能使用当时可用特征；DeltaTT、PIT、online latest/historical 不同。异常分数不是故障概率，未测模型不能填停机收益。

## 11. 零售伙伴协同：sharing、计算、问数与披露

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-partner-sharing-cleanrooms-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-partner-sharing-cleanrooms)。

先确定原始读取是否获准，区分 sharing 与 clean-room template/output 合同；consumer 政策、同区引用/跨区复制与结果 lifecycle 分开。

解释 Genie prompt limit/禁下载为什么不限制答案信息，AWS list/aggregation/custom 为什么不同，owner/provider/runner 为什么不是同一权限。

作业：未批准 template、源更新、agent sync、撤销与已导出结果；匹配/群组阈值不认证匿名化，activation 用途/权利另审。

## 12. 大促分析：budget、block、账单与交易独立

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-peak-analytics-cost-controls-selection-faq.md) · [SVG/H5/七卡与sealed最低计费](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-peak-analytics-cost-controls)。

解释Azure告警、F暂停结算余量、Databricks All/Gateway范围、Snowflake warehouse monitor与AI/serverless差别；bytes/RPU-hour不是整张账单。

作业：30次独立20秒最低计费得到0.5/18 credits，未知HOLD；不能当查询次数、美元或同性能。再核warm/cache/fallback、reset、current Tier与OLTP隔离。

## 13. 金融报表：历史、恢复与获准release分工

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-report-release-retention-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/financial-report-release-retention)。

区分业务关账/逐源完整性与UTC历史时点；固定SQL/schema/指标/model、审批和更正链，不从history天数推定法规/复现。

作业：解释Warehouse/endpoint、log/data、edition/object、snapshotmetadata与recoverypoint差异；旧版问数需确切release及当前read权限，WORM不认证整个应用。

## 14. 零售推荐：PIT、online与当前资格

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-recommendation-online-features-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-recommendation-online-features)。

判断batch是否足够；区分训练PIT、online latest/historicalexact、模型版本与当前SKU/库存/用途，RAG不验证资格。

作业：DatabricksHA/CMK、SnowflakePostgres/regions/billing、AzureRedis迁移、AWS延迟TTL、Feast对象/版本资格。缺失不补零，推荐不自动下单。

## 15. SaaS区域恢复：副本、tenant与AI不同scope

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-cross-region-data-ai-recovery-selection-faq.md) · [SVG/H5/七卡/封存声明](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-cross-region-data-ai-recovery)。

分HA/backup/regionDR/business recovery；比较OneLakePIT/home、gatedmanagedDR/policypreview、Snowflakegroups、EnterprisePlusslots与AWSbackuprestore。

作业：15min合成边界与缺metadata/policy/routing/fencing的HOLD；不撤RLS求green，不用lag推RTO，不授权failover。Secondarycapacity/failback另核。

## 16. 制造ERP/CRM：source合同、对账与费用单位

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-erp-crm-ingestion-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/manufacturing-erp-crm-ingestion)。

区分DBmirror、metadata、ODP、SaaScursor与CDC；先定订单/交付/回款grain，再建铜银金和当前read scope。

作业：source-sink状态、delete/history、checkpoint/reseed与MAR；AWS有selectedapps，不沿用DB-only判断。SourceRLS不假定传播，writeback另路。

## 17. 保险Data Agent：语义、当前read与coverage

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/insurance-governed-data-agents-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/insurance-governed-data-agents)。

分FabricGA/Preview、Read/configWrite、Ontologygraph与旧experience；Genieknowledge/trustedassets/benchmarks、Chat/Agent/files不同。

作业：Cortexaccept/discovery/latefailure/默认version，BigQueryscope与AWSRLS；期间/denominator/partial不猜金额，独立人审。本研究非nativebenchmark。

## 18. 制造OTIF：joint指标与完整cohort

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-delivery-otif-selection-faq.md) · [SVG/H5/七卡/封存5订单](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/manufacturing-delivery-otif)。

解释同5订单80%on-time/80%in-full却60%OTIF；unknown/empty/immature/incomplete不缩分母不补零，flags仅合成输入。

作业：闭期batch与provisionalstream、oldrows/staticjoin/targetlag/boundary/watermark、更正版本；指标/Agent不自动处罚。

## 19. SaaS成本：native单位、可信映射与残差

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-data-ai-cost-attribution-selection-faq.md) · [SVG/H5/七卡/合成账本](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-data-ai-cost-attribution)。

解释100/45/55、signed退款、unmapped/unpriced与review；tag不是身份，residual不自动等idle，不当真实invoice。

作业：CU/DBU/cost/credits/bytes/RPU、add-ons/corrections/parent/txn/visibility；可信tenant映射与sharepolicy/showback/收费权分开。

## 20. 多云零售：query、catalog、cache与副本

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-cross-cloud-federation-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-cross-cloud-federation)。

分remote/localquery、catalogobjectread、mirrorcopy、filecache/tempresults；source驻留不证明无移动/egress或consumerRLS透传。

作业：OneLakeuser/owner/delegation，Snowflakeclient/存储保护与fallback，BigLake/tempregion，AthenaGlue/Lambda；Sourcepressure与currentread/region/退出独立核。

## 21. 医药商业：ERP、OCR、合同与受审决定

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/pharma-commercial-document-review-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/pharma-commercial-document-review)。

NoPHI商业scope仍要最小PII/audience。Specificparser/format/version/page/region、score/citation/error与ERP/contract不同。

作业：保护不解除、partial不当全集、currency/版本/当前read核；HIPAA/BAA/组件标签不认证整个应用，付款/法务独立。

## 22. SaaS指标：schema、语义与默认Agent版本

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-semantic-schema-release-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-semantic-schema-release)。

区分compatible与meaning-breaking、NULL/history/backfill、metadata/data/role/binding；仅VERSION$1时unversioned可走LIVE。

作业：old/newcontract、canonicalquery/currenttenant/canary、实际default/alias与cache/exports；singlewriter/rollback不由config自动认证。

## 23. SaaS问数：currentread、派生记忆与共享

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-agent-memory-cache-privacy-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-agent-memory-cache-privacy)。

Nativeuser/thread与app tenant映射分开；queryRLS不认证oldcache/log/export，retention/deletion/currentaccess独立。

作业：PBIImportcache、Genie分享、Cortexsummary/180/365、BQprotectedsource no-log、Quickincognito与device/ownlogs；NIST仅planningaid，不认证匿名化。

## 24. 零售会员：purpose、撤权与副本生命周期

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-member-revocation-lifecycle-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-member-revocation-lifecycle)。

Currenteligibility/sourcechange/derivedindex/history/hold不同；CosmosTTL与explicitdelete、Searchone-to-many、metadata删列与physicalfiles分开。

作业：scope/keys/receipts/residuals/恢复再出现；保护与privacy/legalreview独立，不把结果不见或TTL认证全清除，不执行真实请求或给法律期限。

## 25. 全球SaaS：regionaltarget、应用与退出分开

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-planned-region-migration-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-planned-region-migration)。

区分计划迁移/remotequery/DR；data/home metadata/AI/currenttenant/copies按原生target核，不自动改region认证驻留。

作业：合成过渡60000、月差4000、15月回本，12月迁移多12000；currenttenant/canonical/consumer/fence/oldhold分开，不以便宜覆盖合同门禁。

## 26. 金融stream：候选、case与authority分工

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-stream-fraud-review-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/financial-stream-fraud-review)。

区分在线付款与秒/分钟复核，RT/directDelta/DT/CQ/checkpoint各核；stateonce不是外部付款/建案一次。

作业：ID/time/update/late/reversal/replay/currenttenant、labels/PIT/caseReceipt；DataAgent只读，不填未测P95/FPR/recall或自动处置。

## 27. 零售主档：catalog、语义与authority分开

[主 FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-product-master-catalog-selection-faq.md) · [SVG/H5/七卡](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-product-master-catalog)。

保留ERP/MDM/sourcekeys，受审pack/unit/channel/有效期/crosswalk→gold。五平台context/catalog丰富，不等五种同质MDM，matching/AI不自动改主档。

作业：normalization与同名不同pack、reusedkey/conflict/HOLD、currentrole/canonical/sourcewrites；未测precision/P95未知，不虚填准确率。

## 学习完成条件

- [ ] 不看产品宣传就能定义业务口径与数据/控制平面
- [ ] 能说明原生问数、文档 RAG 和在线推荐为什么分开
- [ ] 能区分 GA、Preview、未取到报价和未实测性能
- [ ] 能在七类报价之外加上迁移与双跑成本
- [ ] 能列出三条客户 PoC 不通过就不选便宜路径的门禁

本仓维护学习路径，不复制主包代码或内部课件。AI-assisted public-source synthesis。
