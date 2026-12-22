# Enterprise Data+AI learning path: grain, changes, rights and billing

> [中文](enterprise-data-ai-20261222.md) · Shift: 2026-12-22

The [canonical bilingual Data Lab package](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261222)
owns FAQs, H5 workbenches, SVGs, seven-card briefs and executable examples.
This path sequences learning without duplicating implementations or inheriting historical simulated latency, accuracy or savings.

## Learning order and acceptance

| Stage | Customer problem and reading | Explain after study |
| --- | --- | --- |
| 1 · Grain | [Retail orders and campaign touches](https://github.com/turbo998/data-lab/blob/main/docs/retail-order-grain-fanout-selection-faq.en.md) | Why joins, distinct counts and distinct money differ; when to use bridges, independent aggregation or Gold |
| 2 · Changes | [Manufacturing CDC schema/recovery](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-cdc-schema-reseed-selection-faq.en.md) | Source-specific DDL/history/reseed duties across Azure SQL/PG, Lakeflow, Openflow, Datastream and DMS |
| 3 · Hybrid answers | [Financial retrieval/revocation](https://github.com/turbo998/data-lab/blob/main/docs/financial-research-retrieval-revocation-selection-faq.en.md) | Why SQL callers, retrieval services, native ACLs and saved audiences need separate acceptance |
| 4 · Economics | [SaaS scan/capacity billing](https://github.com/turbo998/data-lab/blob/main/docs/saas-analytics-scan-capacity-pricing-selection-faq.en.md) | Why serverless is not a unit and public rates cannot rank unmatched price/performance |

These are learning stages, not the final research-round count. Use the package index for later independent studies.

## Hands-on: local synthetic counterexamples only

Run in a Data Lab checkout:

```powershell
node --test docs\enterprise-data-ai-20261222\order-grain.test.cjs docs\enterprise-data-ai-20261222\reseed-budget.test.cjs docs\enterprise-data-ai-20261222\territory-history.test.cjs docs\enterprise-data-ai-20261222\result-coverage.test.cjs docs\enterprise-data-ai-20261222\source-budget.test.cjs docs\enterprise-data-ai-20261222\fx-translation.test.cjs
```

The first exercise uses two $100 orders to distinguish the $200 baseline, $300 naive join and $100 incorrect distinct-value sum.
The second models snapshot backlog, continuing arrivals and net processing headroom, without inventing recovery time when headroom is absent.
Values come from public synthetic inputs, not Fabric or another cloud execution.

Advanced reading: [territory/bitemporal history](https://github.com/turbo998/data-lab/blob/main/docs/retail-territory-history-bitemporal-selection-faq.en.md)
explains version selection; [query-result completeness](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-agent-result-completeness-selection-faq.en.md)
explains declared page/count evidence. These exercises implement neither native CDC/provider SDKs nor SQL/authorization verification.

[ERP federation source budgets](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-erp-federation-source-budget-selection-faq.en.md)
adds cache sensitivity and assumed CPU headroom, not transaction-SLO prediction.
[Financial FX policy/grain](https://github.com/turbo998/data-lab/blob/main/docs/finance-fx-rate-grain-reporting-policy-selection-faq.en.md)
adds assigned rate keys, missing/ambiguous coverage and integer rounding, not accounting-policy or market-quote approval.

## Five customer-review questions

1. Who approves metric objects, grain, time, currency and revisions?
2. Where do replication, semantic context, query execution and business transactions operate?
3. What evidence separates source, index-service and end-user permissions?
4. Which exact source/API/runtime features are GA, Preview or Beta?
5. Does TCO include reseeds, permission sync, billing minima, idle time, network, licenses, AI and operations?

## Completion checklist

- [ ] Draw decisions, architecture and sequences from business problems rather than product lists
- [ ] Compare five platforms under matched data, identity and load
- [ ] Separate unknowns, partial results, old revisions and business approval
- [ ] Never present list prices or synthetic arithmetic as measured cloud performance
- [ ] Specify value, denial, P95, concurrency and recovery contracts for an approved PoC
