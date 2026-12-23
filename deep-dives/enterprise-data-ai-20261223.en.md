# Enterprise Data+AI learning path · 2026-12-23

[中文](enterprise-data-ai-20261223.md) · [Canonical Data Lab package and subsequent topics](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261223)

This repository curates learning; Data Lab owns FAQs, SVGs, H5 workbenches, seven-card briefs, inputs and runnable examples. Implementations and historical simulation claims are not copied as vendor evidence.

## Start from a customer question

| Question | Guide | Distinction to explain |
| --- | --- | --- |
| Does local storage locate every agent stage? | [Residency/routing](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-ai-residency-inference-routing-selection-faq.en.md) | Storage, processing, history, consumers and processors differ |
| Why do resets duplicate orders? | [Backfill/corrections](https://github.com/turbo998/data-lab/blob/main/docs/retail-order-correction-idempotent-ingestion-selection-faq.en.md) | Event/file/batch/offset/business-revision units differ |
| Can extracted JSON update PIM? | [Catalog taxonomy](https://github.com/turbo998/data-lab/blob/main/docs/retail-catalog-taxonomy-review-selection-faq.en.md) | Shape, literal evidence, truth and publication authority differ |
| Does a warehouse PK reject violations? | [Master integrity](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-master-data-key-enforcement-selection-faq.en.md) | Engine/table/constraint, optimizer trust and validation differ |
| How do shared BOM parts contribute? | [Multilevel gross demand](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-multilevel-bom-demand-contract-selection-faq.en.md) | Reachability versus path quantity; nested versus recursive |
| Which policy defines a store's yesterday? | [Business-day contracts](https://github.com/turbo998/data-lab/blob/main/docs/retail-business-calendar-close-selection-faq.en.md) | UTC, time zones, cutoffs, partitions, calendars and approval differ |
| Can DAU sum to MAU? | [Mergeable aggregation](https://github.com/turbo998/data-lab/blob/main/docs/saas-active-users-merge-contract-selection-faq.en.md) | Exact sets, final estimates and mergeable states differ |
| Does completed async work publish all AI results? | [Batch admission/queues](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-multitenant-ai-batch-admission-budget-selection-faq.en.md) | Submission/job/request/business/billing units differ |

## Follow-on learning

Input quality and versions: [number presentation](https://github.com/turbo998/data-lab/blob/main/docs/finance-number-presentation-selection-faq.en.md), [reporting releases](https://github.com/turbo998/data-lab/blob/main/docs/financial-research-reporting-release-history-selection-faq.en.md) and [embedding migration](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-rag-embedding-space-migration-selection-faq.en.md).

Applications and governance: [follow-up questions](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-data-agent-followup-selection-faq.en.md), [business writeback](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-transactional-writeback-authority-selection-faq.en.md) and [joint analysis](https://github.com/turbo998/data-lab/blob/main/docs/retail-clean-room-contract-selection-faq.en.md).

Operational metrics: [ordered funnels](https://github.com/turbo998/data-lab/blob/main/docs/saas-onboarding-funnel-order-selection-faq.en.md), [cumulative counters](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-counter-quantity-selection-faq.en.md), [tenant/request P95](https://github.com/turbo998/data-lab/blob/main/docs/saas-tenant-latency-percentile-aggregation-selection-faq.en.md) and [window finality](https://github.com/turbo998/data-lab/blob/main/docs/retail-stream-window-finality-selection-faq.en.md). The canonical index includes subsequent topics; static website snapshots do not mirror every source topic.

## Five-platform assignment for Fabric architects

Define business units, identity/purpose, location, revisions/time, complete outcomes and recovery SLO before comparing qualified Microsoft Fabric, Databricks, Snowflake, Google BigQuery and AWS paths.

Distinguish Fabric Warehouse, SQL analytics endpoint, SQL database, Eventhouse, Notebook/AI Functions and external consumers. One component's syntax, rights or location contract cannot represent the whole platform. Apply the same discipline to other vendors' engines, table types, model/APIs, launch stages and deployed configurations.

This shift independently checked December 23 Zerobus persistent streams **Beta** and December 22 AI Functions Asynchronous API **GA**. Related tasks, SDKs, regions and account rollouts remain scoped. Documentation access/release dates do not prove customer deployment, and ingestion exactly-once does not certify business metrics.

## Offline learning, no cloud

Run in Data Lab:

```powershell
node --test docs\enterprise-data-ai-20261223\declared-route.test.cjs docs\enterprise-data-ai-20261223\order-replay.test.cjs docs\enterprise-data-ai-20261223\catalog-review.test.cjs docs\enterprise-data-ai-20261223\master-keys.test.cjs docs\enterprise-data-ai-20261223\bom-demand.test.cjs docs\enterprise-data-ai-20261223\business-calendar.test.cjs docs\enterprise-data-ai-20261223\active-union.test.cjs docs\enterprise-data-ai-20261223\batch-results.test.cjs docs\enterprise-data-ai-20261223\onboarding-funnel.test.cjs docs\enterprise-data-ai-20261223\financial-number.test.cjs docs\enterprise-data-ai-20261223\production-counter.test.cjs
```

Use the H5 hand-authored cases to explain review, conflicts and known-only scope. Modules do not execute models, sketches, native DST, cloud routing or transactions, nor approve products, purchases, billing or daily close.

## Produce a one-page design review

- [ ] Separate business facts, data paths and final action responsibility.
- [ ] Identify actual native components/model/APIs, versions, stages and effective configuration evidence.
- [ ] Preserve unknowns, nulls, duplicates, conflicts and partial failures.
- [ ] Separate synthetic assumptions, official quotes, usage and business benefits.
- [ ] Exclude ineligible paths before comparing matched complete TCO.
- [ ] Accept source correctness, rights, function, performance, recovery and business approval separately.

**Scope:** public sources and synthetic teaching data, not a cloud/model benchmark, actual customer metric or compliance certificate.
