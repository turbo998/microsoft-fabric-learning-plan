# 企业 Data+AI 学习路径 · 2026-12-23

[English](enterprise-data-ai-20261223.en.md) · [Data Lab 双语主包与完整后续专题](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261223)

本仓维护学习编排，FAQ、SVG、交互 H5、七卡、输入与可运行示例统一在 Data Lab。不复制底层实现，也不沿用历史模拟指标作为厂商表现。

## 先从客户问题进入

| 问题 | 主包 | 需要能解释的区别 |
| --- | --- | --- |
| 存储在本区，Agent 是否全链路本区？ | [驻留/推理路由](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-residency-inference-routing-selection-faq.md) | storage、processing、history、consumer 与 processor 分开 |
| Reset 后订单为什么重复？ | [补数/更正](https://github.com/turbo998/data-lab/blob/main/docs/retail-order-correction-idempotent-ingestion-selection-faq.md) | event、file、batch、offset 和业务 revision 的去重单位不同 |
| 抽取 JSON 能写 PIM 吗？ | [目录 taxonomy](https://github.com/turbo998/data-lab/blob/main/docs/retail-catalog-taxonomy-review-selection-faq.md) | schema、字面证据、真实语义与发布权不同 |
| Warehouse 的 PRIMARY KEY 会拒绝违规吗？ | [主数据完整性](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-master-data-key-enforcement-selection-faq.md) | 引擎/表类/约束类型、RELY 信任与实际校验不同 |
| 共享子件的 BOM 需求怎么算？ | [多层毛需求](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-multilevel-bom-demand-contract-selection-faq.md) | 可达集合与逐路径数量不同；nested 不等于 recursive |
| 门店“昨天”按哪版政策？ | [营业日合同](https://github.com/turbo998/data-lab/blob/main/docs/retail-business-calendar-close-selection-faq.md) | UTC、时区、cutoff、入仓分区、日历和批准版本不同 |
| DAU 相加能得到 MAU 吗？ | [原生可合并聚合](https://github.com/turbo998/data-lab/blob/main/docs/saas-active-users-merge-contract-selection-faq.md) | 精确集合、估计标量与可合并状态不同 |
| Async job 完成是否可发布全部 AI 结果？ | [批处理准入/队列](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-multitenant-ai-batch-admission-budget-selection-faq.md) | 提交、job、逐请求、业务批准与账单口径不同 |

## 延伸学习

输入质量与版本：[数值展示](https://github.com/turbo998/data-lab/blob/main/docs/finance-number-presentation-selection-faq.md)、[财报发布集](https://github.com/turbo998/data-lab/blob/main/docs/financial-research-reporting-release-history-selection-faq.md)、[embedding 迁移](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-rag-embedding-space-migration-selection-faq.md)。

应用与治理：[多轮问数](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-agent-followup-selection-faq.md)、[业务写回](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-transactional-writeback-authority-selection-faq.md)、[联合分析](https://github.com/turbo998/data-lab/blob/main/docs/retail-clean-room-contract-selection-faq.md)。

运营指标：[有序漏斗](https://github.com/turbo998/data-lab/blob/main/docs/saas-onboarding-funnel-order-selection-faq.md)、[累计计数](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-counter-quantity-selection-faq.md)、[租户/请求 P95](https://github.com/turbo998/data-lab/blob/main/docs/saas-tenant-latency-percentile-aggregation-selection-faq.md)、[窗口终版](https://github.com/turbo998/data-lab/blob/main/docs/retail-stream-window-finality-selection-faq.md)。后续专题看主包索引；静态网站仅镜像其批准快照，不代表源仓全部主题。

## Fabric 架构师的五平台对照任务

先写客户需要的业务单位、身份/用途、地域、版本/时间、完整结果及恢复 SLO，再比较 Microsoft Fabric、Databricks、Snowflake、Google BigQuery 与 AWS 的合格路径。

Fabric 需区分 Warehouse、SQL analytics endpoint、SQL database、Eventhouse、Notebook/AI Functions 与外部消费者；不能把某个组件的语法、授权或地域合同推广到整个平台。其他平台也按具体引擎、表类、模型/API、GA/Preview 与实际部署核对。

当班独立复核了 12 月 23 日 Zerobus persistent streams **Beta** 和 12 月 22 日 AI Functions Asynchronous API **GA**，但相关任务、SDK、区域和账户 rollout 另有范围。不把访问日期或一条发布说明当客户已部署，也不把 ingestion exactly-once 当业务指标正确性。

## 离线学习，不接云

在 Data Lab 中执行：

```powershell
node --test docs\enterprise-data-ai-20261223\declared-route.test.cjs docs\enterprise-data-ai-20261223\order-replay.test.cjs docs\enterprise-data-ai-20261223\catalog-review.test.cjs docs\enterprise-data-ai-20261223\master-keys.test.cjs docs\enterprise-data-ai-20261223\bom-demand.test.cjs docs\enterprise-data-ai-20261223\business-calendar.test.cjs docs\enterprise-data-ai-20261223\active-union.test.cjs docs\enterprise-data-ai-20261223\batch-results.test.cjs docs\enterprise-data-ai-20261223\onboarding-funnel.test.cjs docs\enterprise-data-ai-20261223\financial-number.test.cjs docs\enterprise-data-ai-20261223\production-counter.test.cjs
```

切换各 H5 手写案例，说明为什么结果是待审、冲突或仅已知范围。每个模块都只核其声明合同：不运行模型、sketch、原生 DST、云路由或真实事务，也不批准 PIM、采购、计费或日结。

## 交付一页方案评审

- [ ] 明确业务事实、数据路径与最终执行责任。
- [ ] 列出实际原生组件/模型/API、版本、状态与当前配置证据。
- [ ] 解释未知、空值、重复、冲突和部分失败，不静默补零。
- [ ] 将 TCO 的合成假设、正式报价、usage 和业务收益分开。
- [ ] 先淘汰不满足合同的路线，再比较相同范围的完整成本。
- [ ] 把源正确性、权限、功能、性能、恢复与业务批准分别验收。

**范围**：公开来源与 synthetic 教学数据；不是云端性能/模型报告、真实客户指标或合规认证。
