# CLAUDE.md — Multi-cloud Cost Optimization (FinOps)

**Skill name:** `multicloud-finops-optimizer`
**Source idea:** #201 (ideas.md)
**Cluster:** Software, Code & Infra (`software-devops`)
**Tagline:** Analyzes multi-cloud spend and recommends rightsizing, commitment and architecture changes scored against the FinOps Framework.
**Current phase:** Phase 4 — Testing & Validation (initial build complete)

## Problem This Skill Solves
Organizations overspend on cloud due to idle resources, wrong instance types, missed commitment discounts and cross-cloud sprawl. This skill audits multi-cloud usage, identifies savings, and produces a prioritized optimization plan aligned to the FinOps Foundation framework.

## Harness Flow Summary
1. **Intake** → `sub-spend-intake` gathers structured inputs.
2. **Research / evidence sync** → consult `SECOND-KNOWLEDGE-BRAIN.md`; refresh via WebSearch/WebFetch when available.
3. **Gate** → requirement validation runs before analysis.
4. **Analysis / scoring** → `sub-waste-detector` scores against the named frameworks.
5. **Challenge** → devil's-advocate review stress-tests assumptions and evidence.
6. **Synthesize** → `sub-optimization-roadmap` produces the scored deliverable + prioritized roadmap.

**Quality gate:** the devil's-advocate review (`sub` quality step) MUST pass before output; every scored claim must trace to a cited source or stated assumption.

## Sub-skills
- `skills/sub-spend-intake.md` — Capture cloud bills, resource inventory, utilization metrics, tagging coverage and SLO constraints.
- `skills/sub-waste-detector.md` — Identify idle/oversized resources, untagged spend and anomalies.
- `skills/sub-commitment-modeler.md` — Model reserved/committed-use and savings-plan scenarios vs flexibility risk.
- `skills/sub-cost-scoring.md` — Score the estate against the FinOps Framework maturity and cost pillar.
- `skills/sub-optimization-roadmap.md` — Prioritize actions by savings vs effort/risk with owner assignment.

## Evaluation Frameworks (world-renowned, citable)
- **FinOps Framework (FinOps Foundation)** — Industry-standard Inform-Optimize-Operate phases and capabilities for cloud financial management.
- **AWS/Azure/GCP Well-Architected Cost Pillar** — Cloud-vendor cost-optimization best practices (rightsizing, elasticity, purchasing options).
- **Unit economics / cost-per-unit metrics** — Tying spend to business value (cost per request/customer) rather than raw spend.
- **Commitment discount modeling (RIs/Savings Plans/CUDs)** — Quantitative modeling of reserved/committed-use discounts vs flexibility.
- **Rightsizing & autoscaling principles** — Matching capacity to demand to eliminate waste while protecting SLOs.

## Tools Required
- `WebSearch`, `WebFetch` — live evidence and trend updates (graceful degradation to the knowledge brain when unavailable).
- `Read`, `Write` — load the knowledge brain; emit the deliverable.
- `Bash` — run `tools/knowledge_updater.py` (crawl4ai pipeline).

## Knowledge Sources
- **ArXiv / academic categories:** cs.DC, cs.SE
- [FinOps Foundation](https://www.finops.org/) — Framework, capabilities and benchmarks.
- [AWS Well-Architected Cost pillar](https://docs.aws.amazon.com/wellarchitected/) — Cost best practices and pricing.
- [Azure / GCP pricing & cost docs](https://cloud.google.com/cost-management) — Vendor cost guidance and price lists.
- [CNCF / cloud cost research](https://www.cncf.io/) — Cloud-native cost reports.
- [Vendor pricing APIs](https://aws.amazon.com/pricing/) — Live price and discount data.

## Supporting Tools
- `tools/knowledge_updater.py` — crawl4ai + WebSearch pipeline that grows `SECOND-KNOWLEDGE-BRAIN.md` (recommended weekly cron).

## Active Development Tasks
- [x] Scaffold all required deliverables
- [x] Define frameworks, sub-skills and scoring dimensions
- [x] Author knowledge brain v1 and crawl pipeline
- [ ] Expand knowledge brain via first scheduled crawl
- [ ] Add adversarial/edge-case test scenarios beyond the initial 5

## Related Root Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap
- `SECOND-KNOWLEDGE-BRAIN.md` — living domain knowledge base
