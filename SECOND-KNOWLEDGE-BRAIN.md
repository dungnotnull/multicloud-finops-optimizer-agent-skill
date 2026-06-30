# SECOND-KNOWLEDGE-BRAIN.md — Multi-cloud Cost Optimization (FinOps)

> Self-improving domain knowledge base for `multicloud-finops-optimizer` (idea #201). Grown by `tools/knowledge_updater.py`.

## Core Concepts & Frameworks
### FinOps Framework (FinOps Foundation)
Industry-standard Inform-Optimize-Operate phases and capabilities for cloud financial management.

### AWS/Azure/GCP Well-Architected Cost Pillar
Cloud-vendor cost-optimization best practices (rightsizing, elasticity, purchasing options).

### Unit economics / cost-per-unit metrics
Tying spend to business value (cost per request/customer) rather than raw spend.

### Commitment discount modeling (RIs/Savings Plans/CUDs)
Quantitative modeling of reserved/committed-use discounts vs flexibility.

### Rightsizing & autoscaling principles
Matching capacity to demand to eliminate waste while protecting SLOs.


## Key Research Papers
| Title | Authors | Year | Venue | Link | Relevance |
|-------|---------|------|-------|------|-----------|
| _(seed — populate via first crawl)_ | — | — | — | — | Foundational references for Software, Code & Infra |

The crawl pipeline will populate this table from the sources below, ranked by recency × relevance.

## State-of-the-Art Methods & Tools
- Apply the frameworks above as the scoring backbone.
- Prefer the highest available evidence tier (systematic review > meta-analysis > RCT/standard > expert opinion > blog).
- Refresh trend-sensitive figures (prices, thresholds, benchmarks) at analysis time via WebSearch.

## Authoritative Data Sources
| Source | Why it matters |
|--------|----------------|
| [FinOps Foundation](https://www.finops.org/) | Framework, capabilities and benchmarks. |
| [AWS Well-Architected Cost pillar](https://docs.aws.amazon.com/wellarchitected/) | Cost best practices and pricing. |
| [Azure / GCP pricing & cost docs](https://cloud.google.com/cost-management) | Vendor cost guidance and price lists. |
| [CNCF / cloud cost research](https://www.cncf.io/) | Cloud-native cost reports. |
| [Vendor pricing APIs](https://aws.amazon.com/pricing/) | Live price and discount data. |

## Analytical Frameworks (used for scoring)
- **FinOps Framework (FinOps Foundation)**
- **AWS/Azure/GCP Well-Architected Cost Pillar**
- **Unit economics / cost-per-unit metrics**
- **Commitment discount modeling (RIs/Savings Plans/CUDs)**
- **Rightsizing & autoscaling principles**

Scoring dimensions derived from these frameworks: Waste/idle spend, Rightsizing opportunity, Commitment coverage, Tagging/allocation maturity, Unit-economics visibility, Architecture efficiency.

## Self-Update Protocol
- **Crawl sources:** ArXiv (cs.DC, cs.SE) + the authoritative domain sources above.
- **Search queries:**
- `FinOps benchmark cloud waste 2026`
- `savings plans vs reserved instances analysis`
- `multicloud cost allocation tagging best practice`
- `kubernetes cost optimization rightsizing`
- **Frequency:** weekly (cron).
- **Append format:** `### [YYYY-MM-DD] <title>` with Authors, Venue, Link, Key finding, Relevance score (0–1), Source-hash (dedupe).
- **Dedupe:** skip entries whose DOI/URL hash already exists.

## Knowledge Update Log
- **2026-06-18** — Knowledge brain v1 seeded with core frameworks, sources and crawl config for idea #201. Awaiting first scheduled crawl.
