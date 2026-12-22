# 企业 Data+AI 学习路径：粒度、变更、权限与计费

> [English](enterprise-data-ai-20261222.en.md) · 夜班：2026-12-22

所有 FAQ、H5、SVG、七卡与离线示例的主实现均在
[Data Lab 双语专题包](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261222)。
本路径维护学习顺序，不复刻另一套实验，也不引用旧仓库的模拟时延、准确率或节省数字。

## 学习顺序与验收

| 阶段 | 真实客户问题与阅读 | 学完应能解释 |
| --- | --- | --- |
| 1 · 业务粒度 | [零售订单与促销触点](https://github.com/turbo998/data-lab/blob/main/docs/retail-order-grain-fanout-selection-faq.md) | 为什么关联、COUNT DISTINCT 与 SUM DISTINCT 产生不同结果；何时用桥接、独立聚合或 Gold |
| 2 · 数据变更 | [制造库存 CDC schema 与恢复](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-cdc-schema-reseed-selection-faq.md) | Azure SQL/PG、Lakeflow/Openflow/Datastream/DMS 各自的 DDL、历史回填和重灌责任 |
| 3 · 混合问答 | [投研检索与撤权](https://github.com/turbo998/data-lab/blob/main/docs/financial-research-retrieval-revocation-selection-faq.md) | SQL 调用者、检索服务身份、原生 ACL 与旧会话受众为何要分别验收 |
| 4 · 架构经济性 | [SaaS 扫描与容量计费](https://github.com/turbo998/data-lab/blob/main/docs/saas-analytics-scan-capacity-pricing-selection-faq.md) | 为什么 serverless 不是计费单位，公开率不能直接生成平台性价比榜 |

四阶段是学习编排，不是最终研究轮数；后续主题通过主包目录进入。

## 动手：只验证本地合成反例

在 Data Lab checkout 运行：

```powershell
node --test docs\enterprise-data-ai-20261222\order-grain.test.cjs docs\enterprise-data-ai-20261222\reseed-budget.test.cjs docs\enterprise-data-ai-20261222\territory-history.test.cjs docs\enterprise-data-ai-20261222\result-coverage.test.cjs docs\enterprise-data-ai-20261222\source-budget.test.cjs docs\enterprise-data-ai-20261222\fx-translation.test.cjs
```

第一个练习用两个各 100 美元订单展示正确总额 200、错误关联 300、错误金额去重 100。
第二个练习明确快照期间积压、持续到达与净处理余量；没有正余量时不填虚构恢复时间。
这些数字来自公开合成输入，不是 Fabric 或其他平台的真实执行结果。

进阶阅读：[门店历史与双时态](https://github.com/turbo998/data-lab/blob/main/docs/retail-territory-history-bitemporal-selection-faq.md)
对应历史版本选择练习；[问数应用结果完整性](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-agent-result-completeness-selection-faq.md)
对应声明计数/分页元数据练习。它们不实现原生 CDC、provider SDK、SQL 或权限认证。

[ERP 联邦源预算](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-erp-federation-source-budget-selection-faq.md)
对应缓存变化与假设 CPU 余量工作表，不预测事务 SLO；
[金融 FX 政策与粒度](https://github.com/turbo998/data-lab/blob/main/docs/finance-fx-rate-grain-reporting-policy-selection-faq.md)
对应显式 rate key、缺率/歧义与整数舍入练习，不判断会计政策或批准行情。

## 平台与应用选型扩展

| 客户问题 | 学习入口 | 学完应能解释 |
| --- | --- | --- |
| 五平台如何按客户画像和退出路径选？ | [开放表与迁移期限](https://github.com/turbo998/data-lab/blob/main/docs/retail-five-platform-open-table-migration-selection-faq.md) | 可读、可写、策略/应用可移植与期限 TCO 为什么不同 |
| 原生 Data Agent 还是受控自建？ | [财务语义与执行选型](https://github.com/turbo998/data-lab/blob/main/docs/finance-data-agent-semantic-execution-selection-selection-faq.md) | base GA/Preview 子能力、模板/VQR、import 与调用者执行边界 |
| 选 Mirror、CDC 组件还是事件总线？ | [制造变更交付](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-cdc-replica-event-bus-selection-selection-faq.md) | source/method、当前状态/历史、领域事件与恢复/消费职责 |
| Azure Search、pgvector、平台检索或 Milvus/Qdrant？ | [零售混合检索](https://github.com/turbo998/data-lab/blob/main/docs/retail-hybrid-retrieval-filter-budget-selection-faq.md) | 过滤/候选、模型/版本与受众相同才可比较 |
| 多租户数据安全后还要隔离计算吗？ | [SaaS 嵌入式分析](https://github.com/turbo998/data-lab/blob/main/docs/saas-embedded-analytics-workload-isolation-selection-faq.md) | RLS、workspace、capacity/warehouse/reservation 与端到端 SLO 不是同一轴 |

## 带着这五个问题做客户评审

1. 指标的对象、粒度、时间、币种与版本由谁批准？
2. 数据复制、语义上下文、查询执行与业务事务分别在哪个边界？
3. 来源权限、索引服务权限和最终用户权限是否有明确证据？
4. 哪些属于 GA，哪些是具体源/API/运行时的 Preview 或 Beta？
5. 完整 TCO 是否包含重灌、权限同步、最低计费、闲置、网络、许可、AI 与值班？

## 学习完成 Checklist

- [ ] 能从业务问题画出决策树、架构与时序，而不是只列产品名称
- [ ] 能在相同数据、身份、负载下解释五平台取舍
- [ ] 能把未知、部分结果、旧版本与业务批准分开
- [ ] 不把公开单价或本地合成算术当云实测性能
- [ ] 为获准 PoC 列出值、拒绝、P95、并发与恢复验收合同
