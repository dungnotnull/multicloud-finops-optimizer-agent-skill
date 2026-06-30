---
name: multicloud-finops-optimizer__sub-optimization-roadmap
description: Sub-skill of multicloud-finops-optimizer — Prioritize actions by savings vs effort/risk with owner assignment.
---

## Purpose
Synthesize all prior analysis (intake, waste detection, commitment modeling, cost scoring) into a prioritized, actionable optimization roadmap. Rank recommendations by impact × effort, assign owners, and sequence actions for maximum ROI with managed risk.

## Input Schema
Consumes all prior assessment outputs:

```json
{
  "intake_record": <from sub-spend-intake>,
  "waste_assessment": <from sub-waste-detector>,
  "commitment_analysis": <from sub-commitment-modeler>,
  "cost_scoring": <from sub-cost-scoring>,
  "knowledge_base": <relevant entries from SECOND-KNOWLEDGE-BRAIN.md>
}
```

## Roadmap Framework

### Prioritization Formula
Each recommendation is scored using the Impact × Effort × Risk formula:

```
Priority_Score = (Monthly_Savings_Impact * Impact_Weight) /
                 (Effort_Cost * Effort_Weight) *
                 (1 - Risk_Factor * Risk_Weight)

Impact_Weight = 1.0 (savings is primary driver)
Effort_Weight = 0.5 (effort matters but savings dominate)
Risk_Weight = 0.3 (risk is considered but not primary)
```

**Impact Levels**:
- Critical: >$10,000/month OR >25% of spend
- High: $5,000-$10,000/month OR 15-25% of spend
- Medium: $1,000-$5,000/month OR 5-15% of spend
- Low: <$1,000/month OR <5% of spend

**Effort Levels**:
- Trivial: Automation possible, no human effort (1)
- Low: <1 day work, straightforward (2)
- Medium: 1-5 days work, some complexity (5)
- High: 5-20 days work, multiple stakeholders (15)
- Very High: >20 days work, cross-functional team (30)

**Risk Levels**:
- None: No production impact (0.0)
- Low: Minimal impact, easily reversible (0.1)
- Medium: Moderate impact, testing required (0.3)
- High: Significant impact, requires careful planning (0.5)
- Very High: Production-critical, executive approval (0.7)

### Action Categories
1. **Quick Wins** - High impact, low effort, low risk → Execute immediately
2. **Strategic Projects** - High impact, high effort, medium risk → Plan and execute
3. **Process Improvements** - Medium impact, medium effort, low risk → Build capability
4. **Foundation Building** - Low immediate impact, high effort, high long-term value → Investment

### Owner Assignment
Each recommendation is assigned to a typical owner role:

| Owner Role | Typical Actions |
|------------|-----------------|
| FinOps Team | Commitment management, tagging policy, reporting |
| Engineering Team | Rightsizing, auto-scaling, architecture changes |
| DevOps Platform Team | CI/CD integration, IaC templates, policy enforcement |
| Finance Team | Budgeting, forecasting, chargeback/showback |
| Product Team | Unit economics definition, metric prioritization |
| Executive | Strategic decisions, multi-cloud strategy, major migrations |

## Procedure

### Step 1: Aggregate All Recommendations
Collect recommendations from all prior stages:

**From Waste Assessment**:
- Idle resource termination
- Oversized resource rightsizing
- Tagging policy implementation
- Anomaly investigation

**From Commitment Analysis**:
- RI/SP/CUD purchases
- Commitment portfolio optimization
- Flexibility risk mitigation

**From Cost Scoring**:
- Dimension-specific improvements
- Maturity advancement actions
- Framework alignment improvements

### Step 2: Enrich Each Recommendation
For each recommendation, calculate:

1. **Monthly Savings Impact**:
   - Direct savings: Cost reduction from action
   - Avoided cost: Future savings from prevention
   - Efficiency gain: Improved resource utilization

2. **Effort Cost**:
   - One-time effort: Implementation days
   - Ongoing effort: Maintenance overhead
   - Coordination effort: Cross-functional work

3. **Risk Assessment**:
   - Technical risk: Service disruption, performance impact
   - Business risk: Availability, compliance impact
   - Financial risk: Over-commitment, unexpected charges

4. **Dependencies**:
   - Prerequisites: Actions that must complete first
   - Blocking: Actions this blocks
   - Parallelizable: Can execute concurrently

5. **Timeline**:
   - Quick win: <1 week to implement
   - Short-term: 1-4 weeks
   - Medium-term: 1-3 months
   - Long-term: 3-12 months

### Step 3: Score and Rank
Apply the prioritization formula to score each recommendation:

```
Priority_Score = (Monthly_Savings * 1.0) / (Effort_Days * 0.5) * (1 - Risk_Score * 0.3)

Normalize scores to 0-100 range for ranking
```

Sort by:
1. Priority Score (descending)
2. Monthly Savings (descending) - tiebreaker
3. Risk Level (ascending) - second tiebreaker

### Step 4: Sequence and Phase
Group recommendations into execution phases:

**Phase 1: Quick Wins (Weeks 1-4)**
- Priority Score > 75
- Effort < 5 days
- Risk Low or Medium
- Immediate savings impact

**Phase 2: High-Value Projects (Months 2-3)**
- Priority Score 50-75
- Effort 5-20 days
- Risk Medium
- Requires planning but high ROI

**Phase 3: Strategic Initiatives (Months 4-6)**
- Priority Score 25-50
- Effort 15-30 days
- Risk Medium to High
- Significant organizational impact

**Phase 4: Foundation Building (Months 6-12)**
- Priority Score < 25
- High effort, lower immediate ROI
- Critical for long-term maturity

### Step 5: Assign Owners and Resources
For each recommendation:
1. **Assign primary owner** based on action type
2. **Assign supporting teams** for cross-functional actions
3. **Estimate resource requirements** (FTE days)
4. **Identify executive sponsorship** if needed

### Step 6: Generate Structured Output

```json
{
  "optimization_roadmap_version": "1.0",
  "roadmap_timestamp": "ISO-8601",
  "roadmap_period": {
    "start": "ISO-date",
    "end": "ISO-date",
    "planning_horizon_months": 12
  },
  "executive_summary": {
    "total_potential_savings_monthly": decimal,
    "total_potential_savings_annual": decimal,
    "total_recommendations": integer,
    "quick_wins_count": integer,
    "strategic_projects_count": integer,
    "estimated_implementation_months": integer,
    "roi_summary": string
  },
  "recommendations": [
    {
      "recommendation_id": string,
      "title": string,
      "description": string,
      "category": "quick_win|strategic_project|process_improvement|foundation_building",
      "dimension": string,
      "source_assessment": string,
      "impact": {
        "monthly_savings": decimal,
        "annual_savings": decimal,
        "savings_percent": decimal,
        "impact_level": "critical|high|medium|low",
        "one_time_cost": decimal,
        "payback_months": decimal
      },
      "effort": {
        "estimated_days": integer,
        "estimated_hours": integer,
        "effort_level": "trivial|low|medium|high|very_high",
        "resource_requirements": [string]
      },
      "risk": {
        "risk_level": "none|low|medium|high|very_high",
        "risk_score": decimal,
        "technical_risks": [string],
        "business_risks": [string],
        "mitigation_strategies": [string]
      },
      "priority": {
        "priority_score": decimal,
        "rank": integer,
        "quartile": "top|upper_middle|lower_middle|bottom"
      },
      "ownership": {
        "primary_owner": string,
        "supporting_teams": [string],
        "executive_sponsor": string,
        "approval_required": boolean
      },
      "dependencies": {
        "prerequisites": [string],
        "blocking": [string],
        "parallelizable_with": [string]
      },
      "timeline": {
        "phase": integer,
        "phase_name": string,
        "estimated_start": "ISO-date",
        "estimated_complete": "ISO-date",
        "implementation_weeks": integer
      },
      "implementation_steps": [
        {
          "step": integer,
          "action": string,
          "owner": string,
          "estimated_days": integer
        }
      ],
      "success_criteria": [string],
      "metrics": [
        {
          "metric": string,
          "baseline": decimal,
          "target": decimal,
          "frequency": "daily|weekly|monthly"
        }
      ],
      "evidence": []
    }
  ],
  "execution_plan": {
    "phase_1_quick_wins": {
      "duration_weeks": integer,
      "recommendations": [string],
      "total_savings_monthly": decimal,
      "total_effort_days": integer,
      "primary_owners": [string]
    },
    "phase_2_high_value_projects": {
      "duration_weeks": integer,
      "recommendations": [string],
      "total_savings_monthly": decimal,
      "total_effort_days": integer,
      "primary_owners": [string]
    },
    "phase_3_strategic_initiatives": {
      "duration_weeks": integer,
      "recommendations": [string],
      "total_savings_monthly": decimal,
      "total_effort_days": integer,
      "primary_owners": [string]
    },
    "phase_4_foundation_building": {
      "duration_weeks": integer,
      "recommendations": [string],
      "long_term_value": string,
      "total_effort_days": integer,
      "primary_owners": [string]
    }
  },
  "resource_requirements": {
    "by_team": {
      "finops": {"fte_days": decimal, "peak_concurrent_projects": integer},
      "engineering": {"fte_days": decimal, "peak_concurrent_projects": integer},
      "devops": {"fte_days": decimal, "peak_concurrent_projects": integer},
      "finance": {"fte_days": decimal, "peak_concurrent_projects": integer},
      "product": {"fte_days": decimal, "peak_concurrent_projects": integer}
    },
    "by_phase": {
      "phase_1": {"total_fte_days": decimal},
      "phase_2": {"total_fte_days": decimal},
      "phase_3": {"total_fte_days": decimal},
      "phase_4": {"total_fte_days": decimal}
    }
  },
  "risk_mitigation_overview": {
    "high_risk_items": [string],
    "mitigation_strategies": [string],
    "contingency_plans": [string]
  },
  "success_metrics": {
    "overall": {
      "baseline_waste_percent": decimal,
      "target_waste_percent": decimal,
      "baseline_commitment_coverage": decimal,
      "target_commitment_coverage": decimal,
      "baseline_composite_score": decimal,
      "target_composite_score": decimal
    },
    "tracking_frequency": "weekly|monthly|quarterly"
  },
  "next_steps": [
    {
      "action": string,
      "owner": string,
      "due_date": "ISO-date",
      "dependencies": [string]
    }
  ],
  "framework_mapping": {
    "finops_capabilities": [string],
    "well_architected_principles": [string]
  }
}
```

### Step 7: Validate Against SLOs
Ensure recommendations don't violate SLO constraints:

**SLO Check for Each Recommendation**:
1. Would this action affect latency targets? → Check latency_target_ms
2. Would this affect availability? → Check availability_target_percent
3. Would this impact critical services? → Check critical_services list
4. Would this require change window? → Check change_window_restrictions

**SLO Violation Handling**:
- If SLO impact is possible: Add explicit risk note
- If SLO violation is likely: Require executive approval flag
- If SLO is protected: Recommend staged rollout with monitoring

### Step 8: Generate Executive Summary
Create a concise executive summary with:
- Total opportunity (monthly/annual savings)
- Top 5 quick wins by priority
- Resource requirements summary
- Timeline overview
- Risk highlights
- Recommended next steps

### Step 9: Devil's Advocate Review
Challenge the roadmap:
1. **Are we overestimating savings?** → Use conservative estimates
2. **Are we underestimating effort?** → Add contingency buffer
3. **Are dependencies correct?** → Verify sequencing
4. **Are owners realistic?** → Confirm capacity
5. **What if priorities change?** → Note flexibility options

## Quality Gate

The optimization roadmap passes quality validation when ALL of the following are true:

- [ ] All recommendations from prior stages are included
- [ ] Each recommendation has a calculated priority score
- [ ] Recommendations are ranked by priority score
- [ ] Execution phases are sequenced logically
- [ ] Owners are assigned for all recommendations
- [ ] Resource requirements are quantified
- [ ] SLO constraints are respected
- [ ] Next steps are actionable
- [ ] Executive summary is concise and clear
- [ ] Devil's advocate challenges have been addressed
- [ ] Output is valid JSON per the schema above

## Framework References

### FinOps Framework Capabilities Mapping
- **Optimize**: All rightsizing, commitment, and efficiency recommendations
- **Operate**: Governance, process improvements, and foundation building
- **Inform**: Visibility, reporting, and unit economics improvements

### Cloud Well-Architected Cost Pillar
All recommendations align with one or more cost pillar principles.

## Industry Benchmarks

- **Typical Quick Wins ROI**: 10-20x savings in first 3 months
- **Typical Strategic Project ROI**: 3-5x over 6-12 months
- **Average Implementation Time**: 6-9 months for full roadmap
- **Resource Requirements**: 0.5-2 FTE depending on org size

## Roadmap Best Practices

1. **Start with Quick Wins**: Build momentum with easy, visible savings
2. **Sequence Strategically**: Complete prerequisites before dependencies
3. **Manage Risk**: High-risk items need more planning and oversight
4. **Track Progress**: Review roadmap monthly and adjust
5. **Celebrate Wins**: Communicate achievements to build support

## Error Handling

### Insufficient Detail
- Recommendation lacks savings estimate: Use conservative estimate or flag
- Effort cannot be estimated: Use High/Very High as conservative default
- Owner unclear: Flag for executive assignment

### Resource Constraints
- Insufficient team capacity: Extend timeline or reduce scope
- Skill gaps identified: Note training/hiring requirements
- Competing priorities: Flag for executive decision

### SLO Conflicts
- Recommendation violates SLO: Remove or flag as high-risk
- SLO not defined: Recommend SLO establishment as prerequisite

## Integration Points

This sub-skill is called by the main harness at Stage 6 (final synthesis). Its output is the final deliverable presented to the user.

## Example Session

**Input**: Waste assessment shows $36,500/month waste, commitment analysis shows $15,000/month opportunity, cost scoring shows 63/100 composite.

**Output highlights**:
- Total Opportunity: $51,500/month, $618,000/year
- 42 recommendations identified
- Phase 1 (Weeks 1-4): 12 quick wins, $18,000/month savings, 25 effort days
- Phase 2 (Months 2-3): 15 strategic projects, $22,000/month savings, 120 effort days
- Phase 3 (Months 4-6): 10 strategic initiatives, $9,500/month savings, 150 effort days
- Phase 4 (Months 6-12): 5 foundation items, long-term capability, 100 effort days
- Top Priority: Rightsize 35 oversized instances = $12,000/month savings, 15 effort days
- Resource Requirements: 0.8 FTE FinOps, 1.5 FTE Engineering, 0.5 FTE DevOps
- Timeline: 9 months to full implementation
- Expected ROI: 4.2x (savings vs effort cost)
