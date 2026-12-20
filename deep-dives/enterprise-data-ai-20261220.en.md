# Enterprise Data+AI selection learning path: metrics, access and cost

> [中文](enterprise-data-ai-20261220.md) · 2026-12-20

For Cloud & AI Solution Architects. Use mainstream customer scenarios, not
storage-engine internals or exotic physics/chemistry. Canonical FAQs, H5,
SVGs and seven-card studies live in the
[Data Lab research directory](https://github.com/turbo998/data-lab/tree/main/docs/enterprise-data-ai-20261220).

## Suggested sequence

1. **Retail Q&A**: [FAQ](https://github.com/turbo998/data-lab/blob/main/docs/retail-governed-data-agents-selection-faq.en.md).
   Explain net sales, refunds, store RLS and language prerequisites.
2. **Inventory CDC**: [FAQ](https://github.com/turbo998/data-lab/blob/main/docs/inventory-cdc-contracts-selection-faq.en.md).
   Separate replication, metadata shortcuts, deletes/DDL and transactional reservations.
3. **Insurance financial hybrid RAG**: [FAQ](https://github.com/turbo998/data-lab/blob/main/docs/insurance-financial-hybrid-rag-selection-faq.en.md).
   SQL computes metrics; citations explain them. Query and retrieval rights differ.
4. **SaaS embedded analytics**: [FAQ](https://github.com/turbo998/data-lab/blob/main/docs/saas-embedded-tenant-isolation-selection-faq.en.md).
   Separate identities, tokens, data isolation, compute quotas, caches and exports.

## Current implementation boundaries

GA Fabric Data Agent does not make the Foundry IQ connection GA. The legacy
Foundry tool notice does not deprecate the product. Bilingual teaching material
does not certify native language support. Mirrored data must not be assumed to
inherit source database permissions. Power BI profiles are not Entra identities
and do not support Fabric REST APIs. Dedicated customer principals and optional
profiles have distinct lifecycle/trust responsibilities.

Current public sources and dates are recorded in each FAQ; reverify before deployment.

## Offline exercise

Use each H5 to choose the existing platform and priority constraint, then change
synthetic fixed cost, unit cost and monthly volume. Explain why a budget crossing
is not a performance crossing and identify omitted licensing, network, labor and
quality costs. `null` in the cards means unmeasured, not zero milliseconds/failures.
Do not connect customer accounts, issue real tokens or upload internal slides.

## Capstone

- [ ] One-page business problem, users and approved metric definitions
- [ ] End-to-end OLTP/OLAP, retrieval and control-plane diagram
- [ ] Five-platform shortlist with an explicit not-for boundary
- [ ] Real identity/revocation/deletion/export PoC acceptance plan
- [ ] Comparable regional quotes and explicit assumptions, no historical simulation claims
- [ ] Owner/approval/transaction system for every production action
