# Enterprise Data+AI learning path · 2026-12-25

[中文](enterprise-data-ai-20261225.md) · [Canonical Data Lab package](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225) · [Azure workshop](https://github.com/turbo998/Azure-Infra-Lab/tree/main/workshops/enterprise-data-ai-20261225)

Learn to explain why a customer's existing data/team suggests one candidate, and which missing evidence blocks deployment. Public sources only; synthetic engineering budgets are not cloud quotations, model benchmarks or customer savings.

## 1. Retail member analytics: business metrics to governed questions

Read the [English six-section FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-member-analytics-governed-questions-selection-faq.en.md) and [中文](https://github.com/turbo998/data-lab/blob/main/docs/retail-member-analytics-governed-questions-selection-faq.md).
Open the workbench, five-platform SVG and seven cards from the [study assets](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-member-analytics-governed-questions).

**Draw:** POS/ecommerce/CRM → bronze/silver/gold → metric layer → read-only questions; approved features → independent online serving. Effective identity, store/column policies, metric versions, consent, audit and budgets form the control plane.

**Explain:** evaluate Fabric first for Power BI/OneLake, Genie for Unity Catalog, Cortex Analyst for Snowflake, and native paths for Google/AWS. This is asset-based candidate narrowing, not a fixed brand ranking.

**Qualify:** Fabric Data Agent concepts says GA, while ontology and selected source configurations/templates remain Preview. It does not directly support PDF, and its current guide states no non-English questions. Semantics and source access do not authorize marketing or transactions.

**Offline exercise:** leave compute blank and confirm that the worksheet cannot produce zero. Enter seven monthly categories at USD 0.01 each, USD 0.03 migration, USD 0.02 old monthly cost, a 12-month horizon and 2-month overlap: the result is USD 0.91. This verifies synthetic cent arithmetic only.

**Customer PoC:** ask the same net-sales questions as effective store/regional/group users. Record metric periods, generated queries, denied scope, source freshness, language and full-path P95. An interactive page does not prove native access enforcement.

## 2. Manufacturing CDC: replication, business versions and authoritative transactions

Read the [canonical inventory CDC FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-inventory-cdc-medallion-selection-faq.en.md) and use five offline declarations in the [study assets](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/manufacturing-inventory-cdc-medallion).

**Architecture:** draw ERP/WMS → snapshot+CDC → bronze/silver/gold → inventory/reservation watermarks → planning dashboard; authoritative OLTP handles reservations separately. Batch can support daily planning; Kappa suits one replayable stream, while Lambda needs genuinely separate low-latency and authoritative batch paths.

**Source contracts:** explain replication versus metadata shortcuts, source-policy propagation gaps, TTL versus explicit deletes, DDL/reseeding and log retention. Kafka topics, Snowflake Streams and ADF checkpoints are different objects.

**Offline acceptance:**120−35−10−15=60;45-second reservations under a synthetic30-second policy HOLD; unknown reservations give null quantity.50−45−10−15=−20, not zero. Every result denies business-write authority.

Reproduce in Data Lab: `node --test docs\enterprise-data-ai-20261225\inventory-review.test.cjs`. These test declarations/arithmetic, not CDC or native permissions.

## 3. Financial filings: structured metrics plus narrative evidence

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-earnings-mixed-rag-selection-faq.en.md) · [Two-branch SVG/H5/seven cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/financial-earnings-mixed-rag).

Draw metrics → gold → SQL/semantic queries and files → parsing/pages/releases → permission-aware retrieval. Before synthesis align company, period, GAAP, currency/unit and disclosure version. An original filing combined with restated metrics needs explicit explanation or HOLD.

Access exercise: distinguish Search caller and delegated document user. OneLake permission preservation is preview and excludes shortcut-derived content. Cortex Search owner's rights is not caller table RLS. Citations do not authorize financial actions.

Cost exercise: account for parsing, embeddings/indexes, SQL, retrieval/reranking, planning/generation and support separately. Native orchestration saves adapters without guaranteeing amounts or citations.

## 4. SaaS embedding: three tenant boundaries

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-embedded-tenant-analytics-selection-faq.en.md) · [SVG/H5/seven cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-embedded-tenant-analytics).

Explain routing, native data identities and compute pools; compare shared RLS/OLS models, customer models/workspaces and mixed capacity. Client tenant values are not authorization.

Distinguish F64 organizational reader eligibility from external app-owns-data capacity; profiles from Entra/Fabric REST identities; external Databricks embed from Ask Genie; anonymous Quick users from unauthenticated SaaS users.

Acceptance exercise: test two customer identities, changed filters, old caches and exports. Per-tenant P95 and data access are separate gates; an average does not approve release.

## 5. Insurance streaming investigation: leads versus financial decisions

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/insurance-streaming-investigation-selection-faq.en.md) · [SVG/H5/seven cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/insurance-streaming-investigation).

Draw event evidence → normalization → versioned leads → case documents → qualified review → authoritative claims. Distinguish quality, anomalies and fraud; do not automate denials or individual risk decisions.

Explain asynchronous Activator actions,5-minute Agent rule queries and creator delegation. Explain why Dataflow/Flink exactly-once/checkpoints do not cover every external side effect.

Review duplicates, corrections, late/missing fields and model outages, preserving approval versions and receipts. Accuracy is unmeasured; do not invent false-positive/negative denominators.

## 6. Enterprise hybrid retrieval: exact terms and document rights

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/enterprise-support-hybrid-retrieval-selection-faq.en.md) · [SVG/H5/seven cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/enterprise-support-hybrid-retrieval).

Explain keyword/vector/fusion without treating similarity as confidence or authorization. Draw documents → parsing/ACL references → keyword/vector indexes → allowed retrieval → applicable answer. Index/cache lifecycles differ.

Compare AI Search, pgvector, Databricks AI Search, Qdrant and Milvus by existing skills, rights and operations. Official icon hashes are in canonical assets; names do not prove maturity or row-policy propagation.

Test wrong-version manuals, forbidden customer documents, revocation and deleted chunks. Measure selective-filter recall/full P95. New embeddings need compatible re-generation, not dimension-only migration.

## 7. Five-platform TCO: contract rates, usage and migration horizon

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/five-platform-tco-migration-selection-faq.en.md) · [SVG/H5/seven cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/five-platform-tco-migration).

Explain incompatible CU/DBU/credit/slot/RPU units, F0/on-demand preview charges and non-hard spend limits, and why missing effective_cost is not zero.

Synthetic exercise: old20000, new16000, migration42000,3 months old overlap and18-month horizon give102000 transition,25.5-month payback and390000 migrated cost. Staying costs360000; the difference is30000, not an annual48000 saving.

Obtain same-service performance/access/recovery evidence and seven cost categories before coexistence/migration/exit decisions. One public query rate is not platform-wide benefit.

## 8. Healthcare commerce: purpose, contracts and derived paths

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/healthcare-commercial-data-governance-selection-faq.en.md) · [SVG/H5/seven cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/healthcare-commercial-data-governance).

Limit procurement/inventory/operations/channels, not clinical decisions. Classify actual fields/linkages and minimum data; restricted sources, approved gold and output/log/cache paths differ.

Explain BAA/in-scope services versus application compliance; qualify cloud/edition/feature/regions. US HIPAA is not a universal rule and badges/IDs do not approve sharing.

Synthetic exercise: effective roles, denied columns, granular aggregates, prompts/logs/exports/caches and revocation. Customers approve real data; this path provides no compliance/anonymity scores.

## 9. Gaming/SaaS cohorts: exact days, rolling and attribution

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/gaming-cohort-retention-attribution-selection-faq.en.md) · [SVG/H5/seven cards and synthetic summary](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/gaming-cohort-retention-attribution).

One4-player cohort yields25% exactD7 versus75% rollingD7–D10. Definitions explain the difference; duplicate events/outside players do not add members. Fix activity/identity/calendar/cutoff versions.

Switch immature/empty/incomplete and confirmnull/HOLD, not0%. Test duplicate/conflicting IDs: `node --test docs\enterprise-data-ai-20261225\cohort-retention.test.cjs`.

Explain exact/approx scalars versus states and why descriptive retention is not ad causality or activation authority. The function checks declarations, not actual players/timezones/completeness.

## 10. Manufacturing maintenance: model time and service lifecycle

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-maintenance-business-loop-selection-faq.en.md) · [SVG/H5/seven cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/manufacturing-maintenance-business-loop).

Draw asset/time quality → qualified labels/PIT/online features → versioned leads → reviewed work orders → actual CMMS/EAM outcomes, without field controls.

Distinguish retiring Detector items from KQL functions and recheck Lookout/Model Monitor customer eligibility. Old links/overviews do not establish current availability.

Use only label-time-available training features;DeltaTT/PIT/online latest/historical differ. Anomaly scores are not failure probabilities and untested models cannot claim downtime gains.

## 11. Retail partners: sharing, computation, questions and disclosure

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-partner-sharing-cleanrooms-selection-faq.en.md) · [SVG/H5/seven cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-partner-sharing-cleanrooms).

Decide readable raw scope, then distinguish sharing and clean-room templates/outputs. Consumer policies, region copies and result lifecycles are separate.

Explain prompt/download limitations, AWS list/aggregation/custom outputs and owner/provider/runner roles.

Test unapproved templates, updates, sync, revocation, exports. Matching/cohort thresholds do not prove anonymity;activation purpose/rights need review.

## 12. Peak analytics: budgets, blocks, invoices and independent OLTP

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-peak-analytics-cost-controls-selection-faq.en.md) · [SVG/H5/cards/sealed minima](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-peak-analytics-cost-controls).

Explain Azure alerts/F pause residue, Databricks All/Gateway and Snowflake warehouse/AI scopes. Bytes/RPU hours are not whole invoices.

Exercise: thirty independent twenty-second minima yield0.5/18 credits;unknown HOLDs. Not query counts, dollars or equal performance. Review cache/fallback, reset, current tiers and OLTP isolation.

## 13. Financial reporting: history, recovery and approved releases

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-report-release-retention-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/financial-report-release-retention).

Separate business close/completeness and UTC history.Fix SQL/schema/metric/model, approval/corrections;history days do not establish legal/reproduction qualification.

Explain warehouse/endpoint, log/data, edition/type, snapshot metadata/recovery differences.Old questions need exact releases/current access;WORM does not certify applications.

## 14. Retail recommendations: PIT, online and current eligibility

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-recommendation-online-features-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-recommendation-online-features).

Decide whether batch suffices.Separate training PIT, online latest/exact history, model versions and current stock/purpose;RAG does not validate eligibility.

Review DatabricksHA/CMK, SnowflakePostgres/regions/billing, AzureRedis migration, AWSdelayedTTL, Feastobjects/version qualification.No missing-zero or automatic orders.

## 15. SaaS recovery: replica, tenant and AI scopes differ

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-cross-region-data-ai-recovery-selection-faq.en.md) · [SVG/H5/cards/sealed declarations](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-cross-region-data-ai-recovery).

Separate HA/backup/DR/business recovery.Compare OneLakePIT/home, gatedmanaged DR/policypreview, Snowflakegroups, Enterprise Plus and AWSrestore.

Exercise synthetic15-minute boundary/missing policy/routing/fencing HOLDs.KeepRLS, no lag-derivedRTO or failover authority.Qualify secondary capacity/failback.

## 16. ERP/CRM: source contracts, reconciliation and fee units

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-erp-crm-ingestion-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/manufacturing-erp-crm-ingestion).

Separate DB/metadata mirrors, ODP, SaaS cursors and CDC. Define order/delivery/payment grain before medallion/current reads.

Review source-sink states, deletes/history/checkpoints/reseeds/MAR. AWS includes selected apps; no DB-only or inherited RLS assumptions. Separate write authority.

## 17. Insurance Agents: semantics, current reads and coverage

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/insurance-governed-data-agents-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/insurance-governed-data-agents).

Separate Fabric stages/Read/config Write/ontology lifecycle and Genie knowledge/trusted assets/evaluation-only benchmarks/modes.

Review Cortex accept/discovery/late failures/default versions, BigQuery scope and AWS RLS. No guessed partial amounts or automatic decisions;not native benchmarks.

## 18. OTIF: joint metrics and complete cohorts

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/manufacturing-delivery-otif-selection-faq.en.md) · [SVG/H5/cards/sealed orders](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/manufacturing-delivery-otif).

Explain80% timing/fullness but60% jointOTIF. Unknown/empty/immature/incomplete don't shrink cohorts or become zero;synthetic flags only.

Review closed/provisional paths, old rows/static joins/lag/boundaries/watermarks/corrections. No automatic penalties.

## 19. SaaS costs: native units, trusted mapping and residuals

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-data-ai-cost-attribution-selection-faq.en.md) · [SVG/H5/cards/synthetic ledger](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-data-ai-cost-attribution).

Explain100/45/55, signed refunds, unmapped/unpriced review;tags aren't identity, residual isn't idle or a real invoice.

Review native units, add-ons/corrections/parents/transactions/visibility. Separate trusted mappings/shared policy/showback/billing authority.

## 20. Retail across clouds: queries, catalogs, caches and copies

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-cross-cloud-federation-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-cross-cloud-federation).

Separate remote/local queries, catalog reads, mirrors, caches/temp results. Residence isn't no movement/egress or access passthrough.

Review OneLake modes, Horizon clients/storage/fallback, BigLake/temp regions and Athena Glue/Lambda. Test source load, current reads, regions and exit.

## 21. Pharma commerce: ERP, OCR, contracts and reviewed decisions

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/pharma-commercial-document-review-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/pharma-commercial-document-review).

No-PHI purpose still requires PII/audience minimization. Qualify parser/formats/versions/pages/regions/scores/errors versus ERP/contracts.

Preserve protection, do not treat partial as whole;review currency/current reads. HIPAA/BAA/components aren't application certification;separate payment/legal decisions.

## 22. SaaS metrics: schemas, semantics and Agent defaults

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-semantic-schema-release-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-semantic-schema-release).

Separate compatible/breaking meaning, NULL/history/backfill, metadata/data/roles/binding. OnlyVERSION$1 unversioned can use LIVE.

Review old/new contracts, canonical/current-tenant/canary, defaults/aliases/caches/exports. Config snapshots don't authorize single-writer/data rollback.

## 23. SaaS questions: current reads, derived memory and sharing

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-agent-memory-cache-privacy-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-agent-memory-cache-privacy).

Separate native user/thread and app tenancy. Query RLS doesn't certify retained caches/logs/exports, current access/retention/deletion differ.

Review platform caches/shares/summaries/retention/no-log/incognito/device scope. NIST is planning aid, not anonymity certification.

## 24. Retail membership: purpose, revocation and copy lifecycle

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-member-revocation-lifecycle-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-member-revocation-lifecycle).

Current eligibility, sourcechange, derived indexes/history/holds differ.Qualify Cosmos TTL/explicitdeletes, Search one-to-many andmetadata drops/physicalfiles.

Review scope/keys/receipts/residual/restore reappearance.Keep protections/qualified privacy-legal review, no real requests, all-copy erasure orlegal deadlines certified.

## 25. Global SaaS: regional targets, applications and exit differ

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-planned-region-migration-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/saas-planned-region-migration).

Separate plannedmigration/remotequery/DR andregionaldata/home metadata/AI/current tenants/copies.Native targets aren't automaticresidency.

Exercise:synthetic transition60000, monthlydelta4000,15-monthpayback and12-month12000 higher.Test current tenants/canonicals/consumers/fences/holds;cheap estimates cannot override contracts.

## 26. Financial streams: candidates, cases and authority

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/financial-stream-fraud-review-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/financial-stream-fraud-review).

Separate online payments andseconds/minutesreview.RT/directDelta/DT/CQ/checkpoints differ;state once isn't everyexternalbusiness writeonce.

Review IDs/time/updates/late/reversal/replay/current tenants, labels/PIT/case receipts.Keep AIreadonly, no untestedP95/FPR/recall orautonomousfinancial actions.

## 27. Retail masters: catalogs, semantics and authority

[Canonical FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-product-master-catalog-selection-faq.en.md) · [SVG/H5/cards](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261225/retail-product-master-catalog).

KeepERP/MDM/source keys;review packs/units/channels/validity/crosswalks beforegold.Richcatalogs are not equivalentMDM, matching/AI is not sourcewrite authority.

Review normalization/same-name different-packs/reusedkeys/conflicts/HOLD, roles/canonicals/source writes.Unmeasured precision/P95 staysunknown.

## Completion criteria

- [ ] Define the business contract and data/control planes without marketing slides
- [ ] Explain why analytical questions, document RAG and online serving differ
- [ ] Distinguish GA, Preview, unavailable quotes and unmeasured performance
- [ ] Add migration and overlap to seven quotation categories
- [ ] Name three failed PoC gates that override a cheap estimate

This repository curates learning without copying canonical code or internal slides. AI-assisted public-source synthesis.
