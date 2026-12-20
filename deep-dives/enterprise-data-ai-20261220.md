# 企业 Data+AI 架构选型学习路径：从指标口径到权限与成本

> [English](enterprise-data-ai-20261220.en.md) · 夜班：2026-12-20 · 核验至：2026-12-21

本路径面向 Cloud & AI Solution Architect，不训练底层存储引擎源码，
也不使用脱离商业客户的物理/化学场景。专题源码、FAQ、H5、SVG 与七卡
统一维护在 [Data Lab 新研究目录](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261220)。

## 建议学习顺序

1. **零售智能问数**：[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-governed-data-agents-selection-faq.md)。
   解释净销售额、退款日期、门店 RLS 与中文支持边界。
2. **制造库存 CDC**：[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/inventory-cdc-contracts-selection-faq.md)。
   区分数据库复制、元数据 shortcut、删除/DDL 契约与源事务预留。
3. **保险财报混合 RAG**：[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/insurance-financial-hybrid-rag-selection-faq.md)。
   指标由 SQL 计算，解释有文档引用；SQL 与检索权限不能互证。
4. **SaaS 嵌入式分析**：[FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-embedded-tenant-isolation-selection-faq.md)。
   分开客户身份、token、数据隔离、计算配额、缓存与导出。
5. **业务闭环与用途**：从完整目录选择零售推荐、Customer 360、制造维护、
   需求到采购或车联网专题。解释分析结果为何不能自动批准业务动作。
6. **跨云与证据**：学习
   [迁移经济性](https://github.com/turbo998/data-lab/blob/main/docs/multi-cloud-migration-economics-selection-faq.md)、
   [供应商共享](https://github.com/turbo998/data-lab/blob/main/docs/supplier-data-sharing-contracts-selection-faq.md)与
   [报送档案](https://github.com/turbo998/data-lab/blob/main/docs/regulatory-report-evidence-selection-faq.md)。
   分开数据副本、访问控制、审批和长期保留。
7. **组件、成本与连续性**：比较
   [混合检索底座](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-hybrid-retrieval-substrates-selection-faq.md)、
   [多租户对账](https://github.com/turbo998/data-lab/blob/main/docs/tenant-analytics-chargeback-selection-faq.md)与
   [Data+AI 恢复](https://github.com/turbo998/data-lab/blob/main/docs/multi-cloud-data-ai-recovery-contract-selection-faq.md)。
   权限、价格范围、版本和依赖比单一低延迟数字更重要。

完整目录是唯一专题清单；这里的学习阶段不等于研究轮数。所有入口有中英
FAQ、H5、SVG 与七卡，新增专题沿用同一目录，不维护第二份源码副本。

## 当前产品边界要点

Fabric Data Agent GA 不等于 Microsoft Foundry 的 Fabric IQ 接入工具 GA；
Foundry IQ（Azure AI Search）检索服务是另一条产品/权限路径。旧 Foundry 工具的
弃用通知不等于产品弃用。中文学习文档也不等于原生中文产品支持。
Mirroring 目标权限不应默认继承来源数据库权限。Power BI service principal
profiles 不是独立 Entra 身份，也不支持 Fabric REST APIs；新方案的 dedicated
customer principals 与 profiles 各有生命周期/信任边界。

这些结论的当前公开来源与发布日期保存在各专题 FAQ，部署前重新核验。

## 离线练习

使用 H5 选择现有平台与首要约束，再改变合成固定费、单位费和月度用量。
解释预算交点为何不是性能拐点，以及未包含的许可、网络、人员和质量成本。
七卡中 `null` 表示尚未测量，不允许读成零毫秒或零失败。
在合成对账示例中保留负调整和未定价记录，说明为何剩余金额不能自动叫
idle。该示例只执行本地整数分算术，不验证身份、税费或真实云账单。
练习不连接客户账户、不签发真实 token、不上传内部课件。

## Capstone 交付

- [ ] 一页业务问题、用户与指标口径
- [ ] 一张 OLTP/OLAP、检索与控制平面的端到端图
- [ ] 五平台 shortlist 与至少一个不适用边界
- [ ] 真实身份/撤权/删除/导出的 PoC 验收计划
- [ ] 同区域报价表与显式假设，不使用历史模拟性能
- [ ] 说明每个生产操作由谁审批、在哪个事务系统执行
