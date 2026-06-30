# PROJECT-detail.md — Multi-cloud Cost Optimization (FinOps)

## Executive Summary
`multicloud-finops-optimizer` is a harness skill in the **Software, Code & Infra** cluster (idea #201). Analyzes multi-cloud spend and recommends rightsizing, commitment and architecture changes scored against the FinOps Framework. It executes a research-first, framework-grounded workflow that ends in a multi-dimensional score and a prioritized, effort/impact-ranked improvement roadmap.

> **Note:** Recommendations are evidence-based decision-support; validate against your specific context before acting.

## Problem Statement
Organizations overspend on cloud due to idle resources, wrong instance types, missed commitment discounts and cross-cloud sprawl. This skill audits multi-cloud usage, identifies savings, and produces a prioritized optimization plan aligned to the FinOps Foundation framework.

## Target Users & Use Cases
- Practitioners, learners and small teams who need an expert-grade, evidence-based analysis without hiring a specialist.
- Trigger examples:
  - "Our AWS bill doubled, why?" → the skill runs its full harness and returns a scored deliverable.
  - "Should we buy Savings Plans?" → the skill runs its full harness and returns a scored deliverable.
  - "Half our spend is untagged" → the skill runs its full harness and returns a scored deliverable.
  - "We use AWS+GCP inefficiently" → the skill runs its full harness and returns a scored deliverable.
  - "Our clusters are overprovisioned" → the skill runs its full harness and returns a scored deliverable.

## Harness Architecture
```
User input
   │
   ▼
[Stage 1 Intake]  sub-spend-intake
   │
   ▼
[Stage 2 Research]  SECOND-KNOWLEDGE-BRAIN.md + WebSearch/WebFetch
   │
   ▼
[Stage 3 Gate]  requirement validation
   │
   ▼
[Stage 4 Scoring]  sub-waste-detector  → score vs frameworks
   │
   ▼
[Stage 5 Challenge]  devil's-advocate review
   │
   ▼
[Stage 6 Synthesis]  sub-optimization-roadmap  → scored report + roadmap
```

## Full Sub-Skill Catalog
### `sub-spend-intake`
- **Purpose:** Capture cloud bills, resource inventory, utilization metrics, tagging coverage and SLO constraints.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.
### `sub-waste-detector`
- **Purpose:** Identify idle/oversized resources, untagged spend and anomalies.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.
### `sub-commitment-modeler`
- **Purpose:** Model reserved/committed-use and savings-plan scenarios vs flexibility risk.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.
### `sub-cost-scoring`
- **Purpose:** Score the estate against the FinOps Framework maturity and cost pillar.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.
### `sub-optimization-roadmap`
- **Purpose:** Prioritize actions by savings vs effort/risk with owner assignment.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.

## Evaluation Frameworks
1. **FinOps Framework (FinOps Foundation)** — Industry-standard Inform-Optimize-Operate phases and capabilities for cloud financial management.
2. **AWS/Azure/GCP Well-Architected Cost Pillar** — Cloud-vendor cost-optimization best practices (rightsizing, elasticity, purchasing options).
3. **Unit economics / cost-per-unit metrics** — Tying spend to business value (cost per request/customer) rather than raw spend.
4. **Commitment discount modeling (RIs/Savings Plans/CUDs)** — Quantitative modeling of reserved/committed-use discounts vs flexibility.
5. **Rightsizing & autoscaling principles** — Matching capacity to demand to eliminate waste while protecting SLOs.

## Scoring Dimensions
- Waste/idle spend
- Rightsizing opportunity
- Commitment coverage
- Tagging/allocation maturity
- Unit-economics visibility
- Architecture efficiency

Each dimension is scored 0–100 (or 1–5) with an explicit rationale and at least one cited source or stated assumption. The composite score is a transparent weighted aggregate; weights are disclosed.

## Skill File Format Specification
- Frontmatter: `name` (= `multicloud-finops-optimizer`), `description` (one line).
- Required sections: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse request; classify the task and detect missing inputs (ask targeted questions).
2. Run intake sub-skill → structured profile.
3. Sync evidence from the knowledge brain; refresh via WebSearch/WebFetch when available; otherwise signal degraded mode.
4. Run the validation gate — **halt and route out** on red flags.
5. Score against frameworks; record evidence per dimension.
6. Devil's-advocate pass: challenge weakest assumptions, seek disconfirming evidence.
7. Synthesize the deliverable: scored report + prioritized roadmap (effort × impact).
8. Run quality gates; only then present output.

## SECOND-KNOWLEDGE-BRAIN Integration
- Sources: ArXiv (cs.DC, cs.SE) + the authoritative domain sources listed in `CLAUDE.md`.
- Crawl config and append format are defined in `tools/knowledge_updater.py` and `SECOND-KNOWLEDGE-BRAIN.md`.

## Supporting Tools Spec — `knowledge_updater.py`
- **Inputs:** crawl query list (below), source URLs, last-run timestamp.
- **Outputs:** appended, de-duplicated, date-stamped entries in `SECOND-KNOWLEDGE-BRAIN.md`.
- **Schedule:** weekly cron.
- **Crawl queries:** `FinOps benchmark cloud waste 2026`, `savings plans vs reserved instances analysis`, `multicloud cost allocation tagging best practice`, `kubernetes cost optimization rightsizing`

## Quality Gates (must all pass before output)
- Every scored dimension cites a source or states an assumption.
- The applicable safety/compliance gate has passed.
- The devil's-advocate review has been performed and its objections addressed.
- The roadmap items are prioritized by effort × impact and are actionable.
- Evidence hierarchy respected (systematic review > meta-analysis > RCT/standard > expert opinion > blog).

## Test Scenarios
1. **Bill shock** — *User:* "Our AWS bill doubled, why?" → *Skill:* Runs anomaly + waste detection, identifies drivers. (**Gate:** Findings tied to billing/utilization data.)
2. **Commitment decision** — *User:* "Should we buy Savings Plans?" → *Skill:* Models commitment vs on-demand with flexibility risk. (**Gate:** Recommendation states break-even and risk.)
3. **Untagged spend** — *User:* "Half our spend is untagged" → *Skill:* Scores allocation maturity, recommends tagging policy. (**Gate:** Tagging maturity scored to FinOps.)
4. **Multi-cloud sprawl** — *User:* "We use AWS+GCP inefficiently" → *Skill:* Identifies duplication and consolidation options. (**Gate:** Recommendations respect SLOs.)
5. **Kubernetes waste** — *User:* "Our clusters are overprovisioned" → *Skill:* Recommends rightsizing/autoscaling for nodes/pods. (**Gate:** Savings estimate paired with reliability note.)

## Key Design Decisions
1. Research-first: no scored claim without a citation or explicit assumption.
2. Framework-grounded: scoring uses only the named world-renowned frameworks above.
3. Composable sub-skills (≥3) with explicit gates between stages.
4. Self-improving knowledge brain via the crawl pipeline.
5. Graceful degradation when WebSearch/WebFetch are unavailable.
