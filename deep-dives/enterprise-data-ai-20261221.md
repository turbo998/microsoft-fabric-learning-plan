# 企业 Data+AI 学习路径：事务、语义、证据与发布

> [English](enterprise-data-ai-20261221.en.md) · 夜班：2026-12-21 · 公开来源核验至：2026-12-22

从 [Data Lab 本班双语总览](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261221)选择真实客户问题。
本仓只维护学习顺序，FAQ、H5、SVG、七卡与代码由 Data Lab 单一来源维护。

## 四个学习阶段

1. **先弄清业务事实。** 学习理赔关账双时点、采购三方匹配和商品包装单位。
   解释为什么表历史、价格相同或语义同义词都不能代替完整业务合同。
2. **再画清数据路径。** 学习 SaaS 的事务端、分析副本和计量提交账本，
   区分数据库提交、只读 Gold、外部 API Accepted、发票与结算。
3. **把 AI 放回证据链。** 学习客服脱敏、合同页证据与零售曝光实验，
   区分解析/模型结果、真实展示、完整原文、权限和人工批准。
4. **最后设计共享与发布。** 学习 clean-room 输出合同、供应链 readiness 和应用版本切流，
   区分数据分享、受限计算、结果激活、质量观测与业务发布。

完整目录持续增加独立专题，阶段数不是研究轮数；上一班学习路径保持单独归档。

## Fabric 与竞品应怎样比较

先对照同一业务 scope、身份、时间、版本、输出与恢复目标。
不要把 Fabric SQL database、SQL analytics endpoint、Ontology context 和 Data Agent
当同一事务或权限端点；同样不能把 Databricks 的 Lakebase、Unity Ontology、
MLflow 或 Clean Rooms 各组件成熟度混为一谈。
Snowflake、BigQuery 与 AWS 的对应功能也需按具体路径和官方来源确认，
不以名字相似或未经测量的数字排名。

## 离线练习

在 Data Lab checkout 运行：

```powershell
node --test docs\enterprise-data-ai-20261221\close-reconciliation.test.cjs
node --test docs\enterprise-data-ai-20261221\document-page-coverage.test.cjs
node --test docs\enterprise-data-ai-20261221\release-promotion-gate.test.cjs
node --test docs\enterprise-data-ai-20261221\point-in-time-features.test.cjs
node --test docs\enterprise-data-ai-20261221\genie-response-events.test.cjs
```

解释晚到修订为何不能改写原 close，未知金额为何不能补零；
再解释选页完整为何不等于全合同完整、页覆盖为何不等于语义准确。
最后依据[零售发布合同](https://github.com/turbo998/data-lab/blob/main/docs/retail-data-ai-release-promotion-selection-faq.md)
解释 compile、SQL/data/权限验证与应用切流为何不同，旧环境证据为何不能复用为生产批准。
本地 reference 只检查给定合成证据的一致性，不执行云端 gate 或授权部署。
再用[特征可用时间合同](https://github.com/turbo998/data-lab/blob/main/docs/retail-feature-availability-online-offline-selection-faq.md)
解释为什么迟到修订不能倒灌旧 prediction，为什么 online latest、exact-time 与 historical as-of 不是同一种 lookup。
时间/键一致性检查不认证特征真实性、TTL、模型准确率或云上 serving。
依据[流式问数恢复合同](https://github.com/turbo998/data-lab/blob/main/docs/saas-data-agent-stream-recovery-selection-faq.md)
解释为什么完整 snapshot 要替换、HTTP200 也可能失败、接受未知不能盲目再 POST。
该 reference 只归约合成 JSON events，不处理网络字节、身份或实际云请求。
H5 中的固定费、单位费与规模可自行调整，但成本交点不是性能拐点。

## 方案评审作业

- [ ] 用一页说明客户痛点、对象粒度、权威来源与允许动作
- [ ] 画出端到端 OLTP/OLAP、检索与执行路径
- [ ] 给五平台各写一个适用条件与一个不适用边界
- [ ] 列出 Preview/Beta、语言、region、权限与源版本待验项
- [ ] 将失败、partial、unknown、stale 与发布状态分开
- [ ] 提交真实 PoC 计划，不把合成预算或本地引用测试称为云 benchmark

练习不访问客户账户、不上传内部课件、不转换受保护文件，也不执行支付、
库存、合同或广告业务动作。
