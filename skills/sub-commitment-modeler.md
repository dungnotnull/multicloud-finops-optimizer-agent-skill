---
name: multicloud-finops-optimizer__sub-commitment-modeler
description: Sub-skill of multicloud-finops-optimizer — Model reserved/committed-use and savings-plan scenarios vs flexibility risk.
---

## Purpose
Model commitment discount scenarios (Reserved Instances, Savings Plans, Committed Use Discounts) against on-demand pricing, quantify savings opportunities, and assess flexibility risk. Produce a structured commitment analysis with break-even analysis and risk-adjusted recommendations.

## Input Schema
Consumes validated intake record and waste assessment:

```json
{
  "intake_record": <from sub-spend-intake>,
  "waste_assessment": <from sub-waste-detector>,
  "knowledge_base": <relevant entries from SECOND-KNOWLEDGE-BRAIN.md>
}
```

## Commitment Types & Modeling

### 1. Reserved Instances (RIs) - AWS/Azure
**Definition**: Upfront commitment for specific instance type in specific region for 1 or 3 years.

**Pricing Model**:
```
RI_Price = (Upfront_Payment / Term_Months) + Hourly_Rate
On_Demand_Price = Standard_Hourly_Rate
Savings_Rate = 1 - (RI_Price / On_Demand_Price)
```

**Typical Savings**:
- 1-year Standard RI: 30-40% savings
- 3-year Standard RI: 50-60% savings
- Convertible RI: 20-30% savings (flexible)

**Modeling Formula**:
```
Monthly_Savings = (On_Demand_Price - RI_Price) * Hours_In_Month
Break_Even_Months = Upfront_Payment / Monthly_Savings
Total_Savings_Term = (Monthly_Savings * Term_Months) - Upfront_Payment
ROI = (Total_Savings_Term / Upfront_Payment) * 100
```

### 2. Savings Plans - AWS/Azure/GCP
**Definition**: Compute usage commitment across instance families, regions, or operating systems.

**Types**:
- **Compute Savings Plans (AWS)**: 1-3 year, 50-66% savings, flexible across instance families
- **EC2 Instance Savings Plans (AWS)**: 1-3 year, 50-72% savings, locked to instance family
- **Azure Savings Plans**: 1-3 year, 15-60% savings, flexible across regions

**Modeling Formula**:
```
Commitment_Amount = Hourly_Spend * Coverage_Percent
Savings_Percentage = f(Commitment_Term, Plan_Type)
Monthly_Savings = Commitment_Amount * Savings_Percentage
Break_Even_Months = 0 (no upfront, monthly billing)
Total_Savings_Term = Monthly_Savings * Term_Months
```

**Savings Percentage Lookup**:
```
Compute Savings Plans:
  1-year: 50-54%
  3-year: 62-66%

EC2 Instance Savings Plans:
  1-year: 50-54%
  3-year: 70-72%
```

### 3. Committed Use Discounts (CUDs) - GCP
**Definition**: Sustained use commitment for specific resources (BigQuery, Cloud SQL, etc.).

**Pricing Model**:
```
CUD_Discount = Commitment_Tier * Usage_Amount
Savings_Rate = 20-70% (varies by service and commitment level)
```

**Modeling Formula**:
```
Usage_Amount = Actual_Monthly_Usage
Commitment_Tier = Select_Based_On_Usage
Discounted_Price = List_Price * (1 - Savings_Rate)
Monthly_Savings = (List_Price - Discounted_Price) * Usage_Amount
Break_Even_Months = 0
Total_Savings_Term = Monthly_Savings * Term_Months
```

## Procedure

### Step 1: Identify Commitment Candidates
From intake and waste assessment, identify resources suitable for commitments:

**Steady State Criteria**:
- Instance running 24×7 or consistent daily schedule
- Daily spend variance < 20% over 30-day period
- No planned decommissioning within commitment term
- Not in auto-scaling group with frequent scaling

**Data Points Required**:
- Hourly/daily spend pattern per service/instance
- Utilization consistency metrics
- Growth trend (increasing, stable, declining)

### Step 2: Model Commitment Scenarios
For each candidate resource/service:

**Scenario A: Continue On-Demand**
```
Monthly_Cost_A = On_Demand_Price * Usage
Total_Cost_Term = Monthly_Cost_A * Term_Months
```

**Scenario B: Reserved Instance**
```
Monthly_Cost_B = (Upfront_Payment / Term_Months) + (Hourly_RI_Rate * Hours)
Total_Cost_Term = Upfront_Payment + (Hourly_RI_Rate * Hours * Term_Months)
Savings = Total_Cost_Term_A - Total_Cost_Term_B
Break_Even_Months = Upfront_Payment / Monthly_Savings
```

**Scenario C: Savings Plan**
```
Monthly_Cost_C = On_Demand_Price * Usage * (1 - Savings_Percentage)
Total_Cost_Term = Monthly_Cost_C * Term_Months
Savings = Total_Cost_Term_A - Total_Cost_Term_C
Break_Even_Months = 0
```

**Scenario D: Committed Use Discount**
```
Monthly_Cost_D = List_Price * Usage * (1 - CUD_Rate)
Total_Cost_Term = Monthly_Cost_D * Term_Months
Savings = Total_Cost_Term_A - Total_Cost_Term_D
Break_Even_Months = 0
```

### Step 3: Flexibility Risk Assessment
For each commitment type, assess flexibility risk:

**Risk Dimensions**:

1. **Instance Flexibility**:
   - RI: Locked to specific instance type/region/OS = High risk
   - Compute Savings Plan: Flexible across instance families = Low risk
   - Instance Savings Plan: Locked to family = Medium risk

2. **Term Flexibility**:
   - 1-year: Medium risk
   - 3-year: High risk (longer lock-in)

3. **Cancellation Policy**:
   - AWS RIs: Can be sold in marketplace (with fee) = Medium risk
   - Savings Plans: No cancellation, no resale = High risk
   - CUDs: Can be changed monthly = Low risk

4. **Workload Stability**:
   - Stable production workload: Low risk
   - Development/testing: High risk
   - Seasonal/sporadic: High risk

**Risk Scoring**:
```
Flexibility_Risk = (Lock_In_Factor + Term_Factor + Cancellation_Factor + Workload_Factor) / 4

Lock_In_Factor:
  Flexible (SP Compute) = 0
  Semi-flexible (SP Instance) = 0.5
  Locked (RI) = 1

Term_Factor:
  1-year = 0.5
  3-year = 1

Cancellation_Factor:
  Cancellable = 0
  Changeable monthly = 0.25
  Resellable = 0.5
  Non-cancellable = 1

Workload_Factor:
  Stable production = 0
  Seasonal = 0.5
  Variable/dev = 1
```

### Step 4: Break-Even Analysis
Calculate break-even for each scenario:

```
Break_Even_Months = Upfront_Cost / Monthly_Savings
Break_Even_Percent_Term = (Break_Even_Months / Term_Months) * 100
Risk_Adjusted_ROI = Total_Savings / (Upfront_Cost * Risk_Multiplier)

Risk_Multiplier:
  Low risk (0-0.33) = 1.0
  Medium risk (0.34-0.66) = 1.5
  High risk (0.67-1.0) = 2.0
```

### Step 5: Scenario Comparison
Compare scenarios using multiple metrics:

```
Scenario_Score = (Savings_Amount * 0.4) + (Savings_Percent * 0.3) + (Flexibility_Score * 0.2) + (Break_Even_Factor * 0.1)

Flexibility_Score = 1 - Flexibility_Risk
Break_Even_Factor = 1 - (Break_Even_Months / Term_Months)
```

Rank scenarios by Score and present top 3.

### Step 6: Generate Structured Output

```json
{
  "commitment_analysis_version": "1.0",
  "analysis_timestamp": "ISO-8601",
  "analysis_period": {
    "start": "ISO-date",
    "end": "ISO-date",
    "term_years": [1, 3]
  },
  "commitment_candidates": [
    {
      "candidate_id": string,
      "service": string,
      "resource_type": string,
      "current_spend_monthly": decimal,
      "usage_pattern": "stable|variable|seasonal",
      "daily_variance_percent": decimal,
      "suitability_score": decimal,
      "scenarios": [
        {
          "scenario_type": "on_demand|ri|savings_plan|cud",
          "term_months": integer,
          "upfront_cost": decimal,
          "monthly_cost": decimal,
          "total_cost_term": decimal,
          "savings_monthly": decimal,
          "savings_total_term": decimal,
          "savings_percent": decimal,
          "break_even_months": decimal,
          "break_even_percent_term": decimal,
          "flexibility_risk": "low|medium|high",
          "flexibility_risk_score": decimal,
          "cancellation_policy": string,
          "scenario_score": decimal
        }
      ],
      "recommended_scenario": string,
      "evidence": []
    }
  ],
  "aggregate_analysis": {
    "total_spend_monthly": decimal,
    "total_commitment_opportunity_monthly": decimal,
    "total_potential_savings_monthly": decimal,
    "total_potential_savings_percent": decimal,
    "recommended_commitment_mix": {
      "reserved_instances": decimal,
      "savings_plans": decimal,
      "cuds": decimal,
      "on_demand": decimal
    },
    "portfolio_risk_score": decimal
  },
  "recommendations": [
    {
      "priority": integer,
      "action": string,
      "resources": [string],
      "commitment_type": string,
      "term": string,
      "estimated_savings_monthly": decimal,
      "estimated_savings_percent": decimal,
      "break_even_months": decimal,
      "flexibility_risk": "low|medium|high",
      "confidence": "high|medium|low",
      "evidence": []
    }
  ],
  "sensitivity_analysis": {
    "usage_change_10_percent": {
      "impact_on_savings": decimal,
      "break_even_shift_months": decimal
    },
    "usage_change_20_percent": {
      "impact_on_savings": decimal,
      "break_even_shift_months": decimal
    },
    "early_termination_penalty": decimal,
    "recommendations_for_uncertainty": []
  },
  "framework_mapping": {
    "finops_capabilities": [string],
    "well_architected_principles": [string]
  }
}
```

### Step 7: Devil's Advocate Review
Challenge commitment recommendations:
1. **What if usage drops 20%?** → Sensitivity analysis above
2. **What if the instance type changes?** → Note flexibility constraints
3. **What if the workload moves regions?** → Note regional lock-in
4. **What if the service is deprecated?** → Consider technology risk
5. **Is the commitment worth the administrative overhead?** → Factor in effort

## Quality Gate

The commitment modeling passes quality validation when ALL of the following are true:

- [ ] All commitment types (RI, SP, CUD) have been evaluated
- [ ] Break-even analysis is calculated for upfront commitments
- [ ] Flexibility risk is scored for each scenario
- [ ] Sensitivity analysis includes usage change scenarios
- [ ] Recommendations cite framework (FinOps, Well-Architected)
- [ ] Assumptions are explicit (usage stability, growth rate)
- [ ] Devil's advocate challenges have been addressed
- [ ] Output is valid JSON per the schema above

## Framework References

### FinOps Framework Capabilities Mapping
- **Optimize - Rate Optimization**: Commitment discount recommendations
- **Optimize - Demand Management**: Usage pattern analysis for commitment suitability
- **Operate - Business Alignment**: Risk assessment for commitment lock-in

### Cloud Well-Architected Cost Pillar Principles
- **Maximize Usage of Commitment Discounts**: Core commitment analysis
- **Estimate Costs and Use Budgets**: Commitment modeling for budget accuracy

## Industry Benchmarks (Evidence Sources)

- **Typical commitment coverage**: Best-in-class = 70-80% of steady-state spend (FinOps Foundation)
- **Average organization**: 40-50% commitment coverage (FinOps Foundation 2024 survey)
- **Savings achieved**: 30-70% depending on commitment type and term
- **Break-even timeline**: 6-12 months for upfront commitments, immediate for monthly commitments

## Commitment Suitability Rules

**Recommended for Commitment**:
- Production workloads with 24×7 or consistent schedules
- Daily usage variance < 20% over 30-day period
- Known steady-state for at least commitment term
- Not in auto-scaling group with frequent scale changes
- No planned decommissioning or migration within term

**Not Recommended for Commitment**:
- Development/testing environments
- Seasonal or sporadic workloads
- Workloads with high daily/weekly variance (>50%)
- Instances in auto-scaling groups with frequent scaling
- Planned for decommissioning or migration

## Error Handling

### Insufficient Usage Data
- Less than 30 days of usage data: Flag as medium/low confidence
- No usage pattern data: Assume high variance, recommend monitoring first

### Edge Cases
- Highly seasonal workloads: Recommend shorter term or on-demand
- Migration planning: Note timing risk, may defer commitment
- Multi-region deployments: Evaluate regional commitment vs SP flexibility

## Integration Points

This sub-skill is called by the main harness at Stage 4 (parallel with waste detection). Its output is consumed by:
- `sub-cost-scoring` (commitment coverage metrics for dimension scoring)
- `sub-optimization-roadmap` (commitment recommendations for roadmap prioritization)

## Example Session

**Input**: $15,000 monthly compute spend, 50 instances running 24×7, stable usage.

**Output highlights**:
- Commitment opportunity: $12,000/month (80% of compute spend)
- Recommended: Compute Savings Plan 3-year
- Estimated savings: 62% = $7,440/month
- Break-even: Immediate (no upfront)
- Flexibility risk: Low (flexible across instance families)
- Total 3-year savings: $267,840

**Alternative**: RI same instances
- Estimated savings: 70% = $8,400/month
- Break-even: 8 months (with upfront)
- Flexibility risk: High (locked to instance type/region)
- Total 3-year savings: $302,400 (but higher risk)
