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

## 学习完成条件

- [ ] 不看产品宣传就能定义业务口径与数据/控制平面
- [ ] 能说明原生问数、文档 RAG 和在线推荐为什么分开
- [ ] 能区分 GA、Preview、未取到报价和未实测性能
- [ ] 能在七类报价之外加上迁移与双跑成本
- [ ] 能列出三条客户 PoC 不通过就不选便宜路径的门禁

本仓维护学习路径，不复制主包代码或内部课件。AI-assisted public-source synthesis。
