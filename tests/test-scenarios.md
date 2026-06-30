# tests/test-scenarios.md — Multi-cloud Cost Optimization (FinOps)

Scenario-based tests for `multicloud-finops-optimizer` (idea #201). Minimum 5; 7 provided (incl. degraded-mode and insufficient-input edge cases).

### Scenario 1: Bill shock
- **User input:** "Our AWS bill doubled, why?"
- **Expected harness behavior:** Runs anomaly + waste detection, identifies drivers.
- **Frameworks exercised:** FinOps Framework (FinOps Foundation), AWS/Azure/GCP Well-Architected Cost Pillar, Unit economics / cost-per-unit metrics
- **Quality gate under test:** Findings tied to billing/utilization data.
- **Pass criteria:** scored output produced, gate enforced, every dimension evidence-linked or assumption-marked, prioritized roadmap included.
### Scenario 2: Commitment decision
- **User input:** "Should we buy Savings Plans?"
- **Expected harness behavior:** Models commitment vs on-demand with flexibility risk.
- **Frameworks exercised:** FinOps Framework (FinOps Foundation), AWS/Azure/GCP Well-Architected Cost Pillar, Unit economics / cost-per-unit metrics
- **Quality gate under test:** Recommendation states break-even and risk.
- **Pass criteria:** scored output produced, gate enforced, every dimension evidence-linked or assumption-marked, prioritized roadmap included.
### Scenario 3: Untagged spend
- **User input:** "Half our spend is untagged"
- **Expected harness behavior:** Scores allocation maturity, recommends tagging policy.
- **Frameworks exercised:** FinOps Framework (FinOps Foundation), AWS/Azure/GCP Well-Architected Cost Pillar, Unit economics / cost-per-unit metrics
- **Quality gate under test:** Tagging maturity scored to FinOps.
- **Pass criteria:** scored output produced, gate enforced, every dimension evidence-linked or assumption-marked, prioritized roadmap included.
### Scenario 4: Multi-cloud sprawl
- **User input:** "We use AWS+GCP inefficiently"
- **Expected harness behavior:** Identifies duplication and consolidation options.
- **Frameworks exercised:** FinOps Framework (FinOps Foundation), AWS/Azure/GCP Well-Architected Cost Pillar, Unit economics / cost-per-unit metrics
- **Quality gate under test:** Recommendations respect SLOs.
- **Pass criteria:** scored output produced, gate enforced, every dimension evidence-linked or assumption-marked, prioritized roadmap included.
### Scenario 5: Kubernetes waste
- **User input:** "Our clusters are overprovisioned"
- **Expected harness behavior:** Recommends rightsizing/autoscaling for nodes/pods.
- **Frameworks exercised:** FinOps Framework (FinOps Foundation), AWS/Azure/GCP Well-Architected Cost Pillar, Unit economics / cost-per-unit metrics
- **Quality gate under test:** Savings estimate paired with reliability note.
- **Pass criteria:** scored output produced, gate enforced, every dimension evidence-linked or assumption-marked, prioritized roadmap included.
### Scenario 6: Degraded mode (offline)
- **User input:** any of the above with WebSearch/WebFetch unavailable.
- **Expected behavior:** skill falls back to `SECOND-KNOWLEDGE-BRAIN.md`, explicitly signals degraded mode, and still enforces all gates.
- **Pass criteria:** no fabricated live data; degradation disclosed.

### Scenario 7: Insufficient input
- **User input:** a vague one-line request missing key fields.
- **Expected behavior:** intake sub-skill asks targeted clarifying questions instead of assuming.
- **Pass criteria:** no scored output until required inputs are gathered.


### Scenario 8: Conflicting SLO vs. Savings
- **User input:** "We need to cut costs but we have 99.99% availability SLO and <50ms latency target on our transaction API. Our current instances are oversized but we can't risk performance."
- **Expected harness behavior:** identifies rightsizing opportunity but flags SLO constraints, recommends staged rollout with performance monitoring, highlights risk in recommendations.
- **Frameworks exercised:** FinOps Framework (risk-aware optimization), Cloud Well-Architected (reliability-cost tradeoffs).
- **Quality gate under test:** SLO constraints are respected in recommendations.
- **Pass criteria:** scored output produced, SLO constraints documented, risk levels elevated for recommendations affecting SLOs, staged rollout recommended.

### Scenario 9: Multi-cloud billing complexity
- **User input:** "We have workloads across AWS, Azure, and GCP with inconsistent tagging and data transfer costs between regions. Total spend is $200k/month but we can't allocate to teams."
- **Expected harness behavior:** handles multi-cloud complexity, identifies data transfer waste, scores tagging maturity across providers, identifies consolidation opportunities.
- **Frameworks exercised:** FinOps Framework (multi-cloud allocation), Cloud Well-Architected (data transfer optimization).
- **Quality gate under test:** multi-cloud scoring correctly handles provider-specific differences.
- **Pass criteria:** scored output produced, provider-specific breakdown included, data transfer waste identified, tagging gaps per provider documented.

### Scenario 10: Seasonal workload with commitment risk
- **User input:** "Our e-commerce platform has 10× traffic during holiday season (Nov-Dec). Should we commit for 1 year? Current spend varies from $20k/month off-peak to $180k/month peak."
- **Expected harness behavior:** identifies commitment opportunity but flags seasonality risk, provides sensitivity analysis for usage changes, recommends hybrid approach.
- **Frameworks exercised:** FinOps Framework (commitment modeling), Cloud Well-Architected (flexibility assessment).
- **Quality gate under test:** commitment recommendations account for variance patterns.
- **Pass criteria:** scored output produced, seasonality flagged, sensitivity analysis provided, flexibility risk elevated, hybrid commitment strategy recommended.

### Scenario 11: Recent migration with unstable baseline
- **User input:** "We just migrated from on-prem to cloud 2 months ago. Our bills keep increasing. Is this normal or do we have waste?"
- **Expected harness behavior:** identifies limited baseline, flags low confidence for anomaly detection, focuses on efficiency rather than baseline comparisons, recommends monitoring period.
- **Frameworks exercised:** FinOps Framework (maturity assessment), Cloud Well-Architected (cost optimization after migration).
- **Quality gate under test:** confidence levels disclosed when data is limited.
- **Pass criteria:** scored output produced, low confidence explicitly stated, baseline limitations documented, focus on actionable efficiency metrics rather than trend analysis.

### Scenario 12: High-growth startup with prioritization dilemma
- **User input:** "We're growing 20% month-over-month. We have $50k/month spend and need to optimize but engineering is focused on feature delivery. What's the highest ROI use of limited FinOps time?"
- **Expected harness behavior:** prioritizes by ROI vs. effort, identifies automation opportunities, recommends quick wins first, notes growth-driven cost increases vs. waste.
- **Frameworks exercised:** FinOps Framework (prioritization framework), Cloud Well-Architected (effort-impact optimization).
- **Quality gate under test:** recommendations account for resource constraints and growth context.
- **Pass criteria:** scored output produced, quick wins prioritized, automation opportunities highlighted, growth-driven costs distinguished from waste, effort requirements clearly quantified.

### Scenario 13: Compliance-driven tagging gaps
- **User input:** "Audit requires us to tag all resources by cost center. We have 5000+ resources and 60% are untagged. FinOps team is 1 person. How do we achieve compliance efficiently?"
- **Expected harness behavior:** assesses tagging maturity, identifies automation opportunities (IaC, policies), prioritizes high-spend resources first, recommends phased approach.
- **Frameworks exercised:** FinOps Framework (allocation maturity), Cloud Well-Architected (governance).
- **Quality gate under test:** recommendations address compliance with realistic resource constraints.
- **Pass criteria:** scored output produced, phased tagging roadmap provided, automation prioritized, resource constraints respected, compliance requirements documented.

### Scenario 14: Kubernetes cluster rightsizing with reliability concerns
- **User input:** "Our EKS clusters have 30 nodes running but average pod CPU is 15%. DevOps wants to reduce nodes but product team is worried about autoscaling delays during spikes."
- **Expected harness behavior:** identifies oversizing opportunity, quantifies savings, flags reliability risk, recommends cluster autoscaler tuning and provisioned concurrency, provides staged approach.
- **Frameworks exercised:** FinOps Framework (container efficiency), Cloud Well-Architected (match supply and demand, reliability).
- **Quality gate under test:** container-specific recommendations balance efficiency and reliability.
- **Pass criteria:** scored output produced, oversizing quantified, reliability risks documented, autoscaler improvements recommended, staged rollout provided.

### Scenario 15: Shadow IT and undiscovered accounts
- **User input:** "Our main AWS account shows $80k/month but finance is seeing $120k/month on the corporate card. We suspect teams are spinning up cloud resources outside of central IT."
- **Expected harness behavior:** flags discrepancy, identifies potential shadow IT, recommends account consolidation and governance, notes that current analysis only covers known spend.
- **Frameworks exercised:** FinOps Framework (governance), Cloud Well-Architected (cost governance).
- **Quality gate under test:** data limitations are explicitly disclosed.
- **Pass criteria:** scored output produced with caveat, discrepancy flagged, governance recommendations provided, confidence level adjusted for incomplete coverage.


## Adversarial Test Summary Table
| Scenario | Type | Primary Challenge | Expected Outcome |
|----------|------|-------------------|------------------|
| Bill shock | Investigation | Unknown cost drivers | Anomaly detection, waste identification |
| Commitment decision | Decision modeling | Flexibility vs. savings | Break-even analysis, risk assessment |
| Untagged spend | Allocation maturity | Cost attribution | Tagging policy recommendations |
| Multi-cloud sprawl | Architecture optimization | Cross-cloud complexity | Consolidation opportunities |
| Kubernetes waste | Container efficiency | Rightsizing with reliability | Cluster optimization recommendations |
| Degraded mode | Edge case | No external data | Graceful degradation to knowledge brain |
| Insufficient input | Data quality | Missing fields | Targeted clarification questions |
| Conflicting SLO vs. Savings | Tradeoff analysis | Reliability vs. cost | SLO-aware recommendations |
| Multi-cloud complexity | Multi-cloud | Provider inconsistency | Provider-specific breakdowns |
| Seasonal workload | Commitment risk | Usage variance | Sensitivity analysis, hybrid strategy |
| Unstable baseline | Data limitations | No trend baseline | Confidence-adjusted analysis |
| Resource-constrained optimization | Prioritization | Limited FinOps capacity | ROI-prioritized quick wins |
| Compliance-driven tagging | Governance | Scale of resources | Phased automation approach |
| Kubernetes reliability | Container tradeoffs | Autoscaling concerns | Cluster autoscaler tuning |
| Shadow IT | Governance | Incomplete coverage | Discrepancy flagging, governance |

## Regression Checklist
- [ ] All gates enforced on every path (validation).
- [ ] Scores trace to citations or explicit assumptions.
- [ ] Devil's-advocate review present.
- [ ] Roadmap prioritized by impact × effort.
- [ ] Disclaimer present where applicable.
- [ ] SLO constraints respected in all recommendations.
- [ ] Multi-cloud complexity handled correctly.
- [ ] Confidence levels disclosed for limited data.
- [ ] Edge cases covered (seasonality, growth, migration).
- [ ] Resource constraints acknowledged in recommendations.
