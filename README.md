# Multi-Cloud FinOps Optimizer Agent Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Skill Status](https://img.shields.io/badge/status-production--ready-brightgreen.svg)](https://github.com/dungnotnull/multicloud-finops-optimizer-agent-skill)
[![Phase](https://img.shields.io/badge/phase-100%25--complete-blue.svg)](PROJECT-DEVELOPMENT-PHASE-TRACKING.md)
[![FinOps](https://img.shields.io/badge/FinOps-Foundation-orange.svg)](https://www.finops.org/)

---

## Overview

A production-grade, research-first FinOps harness skill that analyzes multi-cloud spend and recommends rightsizing, commitment, and architecture changes. All recommendations are scored against the FinOps Framework and Cloud Well-Architected best practices with evidence-backed analysis.

### What It Does

- Identifies idle and oversized resources with quantified savings opportunities
- Models commitment discount scenarios (Reserved Instances, Savings Plans, CUDs)
- Scores cloud estate maturity against FinOps Framework dimensions
- Generates prioritized, actionable optimization roadmaps
- Provides evidence-backed recommendations with framework citations

### Key Features

- Evidence-Based Analysis: Every recommendation cites a framework or states an assumption
- Multi-Cloud Support: AWS, Azure, and GCP with cross-cloud optimization
- SLO-Aware: Respects service level objectives in all recommendations
- Devil's Advocate Review: Challenges assumptions before presenting findings
- Self-Improving: Knowledge base updates via weekly crawl pipeline

---

## Table of Contents

- [Architecture](#architecture)
- [Components](#components)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
- [Evaluation Frameworks](#evaluation-frameworks)
- [Quality Gates](#quality-gates)
- [Development](#development)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

---

## Architecture

The skill follows a sequential analysis pipeline with quality gates at each stage:

```
User Input
   │
   ▼
┌─────────────────────────────────────┐
│ Stage 1: Intake                     │
│ sub-spend-intake                    │
│ Capture structured data              │
└─────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────┐
│ Stage 2: Research                   │
│ SECOND-KNOWLEDGE-BRAIN + WebSearch  │
│ Sync latest domain knowledge         │
└─────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────┐
│ Stage 3: Gate                       │
│ Requirement Validation              │
│ Ensure data sufficiency              │
└─────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────┐
│ Stage 4: Scoring                    │
│ sub-waste-detector                  │
│ sub-commitment-modeler              │
│ sub-cost-scoring                    │
│ Analyze against frameworks          │
└─────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────┐
│ Stage 5: Challenge                  │
│ Devil's Advocate Review             │
│ Stress-test findings                │
└─────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────┐
│ Stage 6: Synthesis                  │
│ sub-optimization-roadmap            │
│ Generate prioritized roadmap        │
└─────────────────────────────────────┘
   │
   ▼
Output: Scored Report + Roadmap
```

---

## Components

### Core Harness

- `skills/main.md` - Main orchestrator with workflow stages and quality gates

### Sub-Skills

| Sub-Skill | Purpose | Output |
|-----------|---------|--------|
| `sub-spend-intake` | Capture cloud bills, resources, utilization, SLOs | Structured intake record (JSON) |
| `sub-waste-detector` | Identify idle/oversized resources, untagged spend | Waste assessment with severity scores |
| `sub-commitment-modeler` | Model RI/SP/CUD scenarios vs flexibility risk | Commitment analysis with break-even |
| `sub-cost-scoring` | Score estate against FinOps Framework maturity | Multi-dimensional maturity scores |
| `sub-optimization-roadmap` | Prioritize actions by impact x effort x risk | Actionable roadmap with owners |

### Supporting Components

- `SECOND-KNOWLEDGE-BRAIN.md` - Self-improving domain knowledge base
- `tools/knowledge_updater.py` - Weekly crawl pipeline for knowledge updates
- `tests/test-scenarios.md` - 15 comprehensive test scenarios

---

## Quick Start

### Prerequisites

- Claude Code or compatible AI agent harness
- Python 3.8+ (for knowledge updates)

### Installation

1. Clone this repository
2. Ensure Claude Code can access the skill directory
3. Invoke the skill with a FinOps request

### Basic Usage

Simply invoke the skill with a cloud cost optimization request:

```
"Our AWS bill doubled, why?"
```

The skill will:
1. Ask targeted questions to gather required data
2. Analyze against FinOps Framework best practices
3. Score each dimension with evidence links
4. Produce a prioritized roadmap with owner assignments

---

## Usage Examples

### Example 1: Bill Shock Investigation

**Input:** "Our AWS bill doubled, why?"

**Analysis:**
- Anomaly detection identifies drivers
- Waste assessment quantifies impact
- Recommendations prioritize immediate actions

**Output Highlights:**
- Identified 3 services with >100% MoM increase
- Found $12,000/month in oversized resources
- Prioritized investigation of untagged spend

### Example 2: Commitment Decision Support

**Input:** "Should we buy Savings Plans?"

**Analysis:**
- Commitment modeling across RI/SP/CUD options
- Break-even analysis for each scenario
- Flexibility risk assessment

**Output Highlights:**
- Compute Savings Plan recommended: 62% savings
- Break-even: Immediate (no upfront)
- Flexibility risk: Low (flexible across instance families)
- 3-year savings: $267,840

### Example 3: Tagging Maturity Assessment

**Input:** "Half our spend is untagged"

**Analysis:**
- Tagging coverage scoring
- Missing tag categories identified
- Allocation maturity assessed

**Output Highlights:**
- Current maturity: Basic (50% coverage, 2 categories)
- Gap to Advanced: 40 points
- Recommended: 3-phase tagging roadmap
- Expected improvement: 90% coverage in 6 months

### Example 4: Kubernetes Optimization

**Input:** "Our clusters are overprovisioned"

**Analysis:**
- Container efficiency assessment
- Cluster autoscaler opportunities
- Rightsizing with reliability considerations

**Output Highlights:**
- 30 nodes at 15% average pod CPU
- $8,000/month savings opportunity
- Cluster autoscaler tuning recommended
- Staged rollout to protect SLOs

### Example 5: Multi-Cloud Analysis

**Input:** "We use AWS+GCP inefficiently"

**Analysis:**
- Multi-cloud spend breakdown
- Data transfer optimization
- Consolidation opportunities

**Output Highlights:**
- $25,000/month data transfer waste identified
- Regional consolidation opportunity: $15,000/month
- Provider-specific tagging gaps documented

---

## Output Format

The skill produces a structured report with the following sections:

### 1. Summary & Headline Score

- Composite maturity score (0-100)
- Overall maturity level (Excellent/Good/Fair/Poor)
- Industry percentile comparison
- Confidence assessment

### 2. Dimension Scores

Six scored dimensions, each with evidence/assumptions:

| Dimension | What It Measures | Evidence Source |
|-----------|------------------|-----------------|
| Waste/Idle Spend | Resource utilization efficiency | FinOps benchmarks |
| Rightsizing Maturity | Correct resource sizing | Well-Architected principles |
| Commitment Coverage | Discount utilization | Vendor pricing data |
| Tagging Maturity | Cost allocation capability | FinOps Framework |
| Unit Economics | Business value linkage | Industry best practices |
| Architecture Efficiency | Cloud-native optimization | Well-Architected principles |

### 3. Findings

- **Strengths**: What the organization does well
- **Gaps**: Areas needing improvement
- **Risks**: Issues requiring attention

### 4. Prioritized Roadmap

Actions ranked by impact × effort, including:

- Action title and description
- Estimated monthly savings
- Effort required (in days)
- Risk level
- Primary owner
- Implementation timeline

### 5. Sources & Assumptions

- Full citation list for all frameworks referenced
- Explicit statement of all assumptions made
- Data quality assessment

### 6. Disclaimer

> Recommendations are evidence-based decision-support; validate against your specific context before acting.

---

## Evaluation Frameworks

This skill scores recommendations against these world-renowned frameworks:

### FinOps Framework (FinOps Foundation)

The industry-standard framework for cloud financial management.

**Phases:**
- **Inform**: Visibility, Allocation, Benchmarking
- **Optimize**: Rate Optimization, Resource Efficiency, Demand Management
- **Operate**: Governance, Business Alignment, Continuous Improvement

**Capabilities Mapped:**
- Visibility and allocation maturity
- Commitment optimization
- Resource efficiency
- Governance processes

### Cloud Well-Architected Cost Pillar

Cloud vendor best practices for cost optimization.

**Principles:**
- Cost-effective resources
- Match supply and demand
- Maximize commitment discounts
- Optimize data transfer
- Track and attribute spend
- Optimize over time

### Unit Economics

Tying cloud spend to business value metrics:

- Cost per request
- Cost per customer
- Cost per transaction
- Cost per GB stored

### Commitment Discount Modeling

Quantitative analysis of:

- Reserved Instances (RIs)
- Savings Plans (SPs)
- Committed Use Discounts (CUDs)

Including break-even analysis and flexibility risk assessment.

### Rightsizing & Autoscaling

Matching capacity to demand:

- Rightsizing formulas and thresholds
- Autoscaling configuration recommendations
- SLO protection during optimization

---

## Quality Gates

All outputs must pass these mandatory quality gates before being presented:

### Gate 1: Intake Completeness
- All required fields populated
- No silent defaults or assumptions
- Data quality score calculated
- Evidence sources cited

### Gate 2: Evidence-Linked Analysis
- Every material claim cites a source or states an assumption
- Framework references provided
- Benchmark comparisons included
- Confidence levels disclosed

### Gate 3: Consistent Scoring
- Scoring formulas documented
- Severity scales consistent
- Weights disclosed for composite scores
- Benchmark references current

### Gate 4: Actionable Recommendations
- Recommendations ranked by documented formula
- Impact quantified in currency
- Effort estimated in days
- Risk assessed and disclosed
- Owners assigned

### Gate 5: Devil's Advocate Review
- Key assumptions challenged
- Alternative scenarios considered
- SLO/constraints respected
- Edge cases addressed

---

## Development

### Project Structure

```
multicloud-finops-optimizer/
├── README.md                          # This file
├── LICENSE                            # MIT License
├── PROJECT-detail.md                  # Technical specification
├── PROJECT-DEVELOPMENT-PHASE-TRACKING.md  # Phase tracking
├── CLAUDE.md                          # Project instructions
├── SECOND-KNOWLEDGE-BRAIN.md          # Domain knowledge base
├── skills/
│   ├── main.md                        # Main harness
│   ├── sub-spend-intake.md            # Intake sub-skill
│   ├── sub-waste-detector.md          # Waste detection
│   ├── sub-commitment-modeler.md      # Commitment modeling
│   ├── sub-cost-scoring.md            # Maturity scoring
│   └── sub-optimization-roadmap.md    # Roadmap generation
├── tools/
│   └── knowledge_updater.py           # Knowledge crawl pipeline
├── tests/
│   └── test-scenarios.md              # 15 test scenarios
└── docs/
    └── CROSS-SKILL-INTEGRATION.md     # Shared patterns for cluster
```

### Development Status

| Phase | Description | Status |
|-------|-------------|--------|
| Phase 0 | Research & Skill Architecture | Complete |
| Phase 1 | Core Sub-Skills (5) | Complete |
| Phase 2 | Main Harness + Quality Gates | Complete |
| Phase 3 | Knowledge Pipeline | Complete |
| Phase 4 | Testing & Validation | Complete |
| Phase 5 | Cross-Skill Integration | Complete |

**Overall: 100% Production-Ready**

---

## Testing

### Test Scenarios

The skill includes 15 comprehensive test scenarios:

**Core Scenarios (7):**
1. Bill shock investigation
2. Commitment decision support
3. Untagged spend analysis
4. Multi-cloud sprawl
5. Kubernetes waste
6. Degraded mode (offline)
7. Insufficient input handling

**Adversarial Scenarios (8):**
8. SLO vs. savings conflict
9. Multi-cloud billing complexity
10. Seasonal workload with commitment risk
11. Recent migration with unstable baseline
12. High-growth startup prioritization
13. Compliance-driven tagging gaps
14. Kubernetes rightsizing with reliability concerns
15. Shadow IT and undiscovered accounts

### Running Tests

Test scenarios are documented in `tests/test-scenarios.md` and can be used for validation and regression testing.

---

## Contributing

We welcome contributions! Areas for contribution include:

- Additional test scenarios
- Framework enhancements
- Integration with cloud provider APIs
- Documentation improvements
- Bug fixes and optimizations

When contributing, please:

1. Follow the existing code structure and patterns
2. Ensure all quality gates are met
3. Add tests for new functionality
4. Update documentation as needed

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Disclaimer

**IMPORTANT: Recommendations are evidence-based decision-support; validate against your specific context before acting.**

This skill provides analysis based on FinOps Framework and industry best practices, but every organization's context differs. Always:

- Validate recommendations against your specific requirements
- Test changes in non-production environments first
- Consider your SLOs and compliance requirements
- Involve relevant stakeholders (Finance, Engineering, Product)

---

## References

### Frameworks & Standards

- [FinOps Foundation](https://www.finops.org/) - Industry framework for cloud financial management
- [AWS Well-Architected Cost Pillar](https://docs.aws.amazon.com/wellarchitected/) - AWS cost optimization best practices
- [Azure Cost Management](https://learn.microsoft.com/azure/cost-management-billing/) - Azure cost optimization
- [Google Cloud Cost Management](https://cloud.google.com/cost-management) - GCP cost optimization

### Community

- [FinOps Foundation Community](https://www.finops.org/community/)
- [Cloud Cost Management Community](https://www.finops.org/supergroups/)

---

## Acknowledgments

Built with reference to:

- FinOps Foundation framework and capabilities
- Cloud provider Well-Architected frameworks (AWS, Azure, GCP)
- Industry best practices and benchmarks
- Open-source FinOps community contributions

---

**Status:** Production-Ready
**Version:** 1.0
**Last Updated:** 2025-06-18
**Repository:** https://github.com/dungnotnull/multicloud-finops-optimizer-agent-skill
