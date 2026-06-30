---
name: multicloud-finops-optimizer__sub-cost-scoring
description: Sub-skill of multicloud-finops-optimizer — Score the estate against the FinOps Framework maturity and cost pillar.
---

## Purpose
Score the cloud estate against the FinOps Framework maturity model and the Cloud Well-Architected Cost Pillar. Produce a comprehensive, multi-dimensional maturity assessment with evidence-linked scores and improvement recommendations.

## Input Schema
Consumes validated intake record, waste assessment, and commitment analysis:

```json
{
  "intake_record": <from sub-spend-intake>,
  "waste_assessment": <from sub-waste-detector>,
  "commitment_analysis": <from sub-commitment-modeler>,
  "knowledge_base": <relevant entries from SECOND-KNOWLEDGE-BRAIN.md>
}
```

## Scoring Framework

### FinOps Framework Maturity Model
Based on FinOps Foundation maturity levels across three phases:

**Inform Phase** (Visibility and Allocation)
- Maturity 1 (Ad Hoc): No visibility, manual billing reviews
- Maturity 2 (Basic): Billing exports, basic tagging, some allocation
- Maturity 3 (Intermediate): Automated reporting, good tagging, showback
- Maturity 4 (Advanced): Real-time visibility, full allocation, unit economics

**Optimize Phase** (Rate and Resource Efficiency)
- Maturity 1 (Ad Hoc): Manual reviews, no commitments
- Maturity 2 (Basic): Some commitments, basic rightsizing
- Maturity 3 (Intermediate): Automated optimization, good commitment coverage
- Maturity 4 (Advanced): Continuous optimization, ML-driven, automated actions

**Operate Phase** (Governance and Business Alignment)
- Maturity 1 (Ad Hoc): No governance, reactive cost management
- Maturity 2 (Basic): Basic budgets, alerts, some policies
- Maturity 3 (Intermediate): Proactive governance, chargeback, executive dashboards
- Maturity 4 (Advanced): Full governance, automated policies, continuous improvement

### Cloud Well-Architected Cost Pillar
Six principles scored individually:

1. **Cost-Effective Resources**: Right-sized, appropriate choice of on-demand vs. commitment
2. **Match Supply and Demand**: Auto-scaling, serverless, spot instances
3. **Maximize Usage of Commitment Discounts**: High commitment coverage, active management
4. **Data Transfer Optimization**: Minimized egress, regional data placement
5. **Track and Attribute Spend**: Tagging, allocation, unit economics
6. **Optimize Over Time**: Continuous improvement, regular reviews

## Scoring Dimensions

### Dimension 1: Waste & Idle Spend (0-100)
**Definition**: Degree to which cloud resources are utilized efficiently; absence of idle/oversized resources.

**Scoring Formula**:
```
Waste_Score = 100 - (Total_Waste_Percent * 2)
Capped at 0-100 range
```

**Benchmarks**:
- 90-100: Excellent (<5% waste)
- 70-89: Good (5-15% waste)
- 50-69: Fair (15-25% waste)
- 0-49: Poor (>25% waste)

**Evidence Sources**:
- FinOps Foundation 2024 State of FinOps: Typical waste = 20-35%
- Industry benchmark: Best-in-class <5% waste

### Dimension 2: Rightsizing Maturity (0-100)
**Definition**: Degree to which resources are correctly sized to actual demand.

**Scoring Formula**:
```
Rightsizing_Score = 50 + (Right_Sized_Percent * 0.5)
Where Right_Sized_Percent = (Right_Sized_Resources / Total_Resources) * 100
Adjusted by utilization consistency: +10 if stable, -10 if highly variable
```

**Benchmarks**:
- 90-100: Excellent (>80% rightsized)
- 70-89: Good (60-80% rightsized)
- 50-69: Fair (40-60% rightsized)
- 0-49: Poor (<40% rightsized)

### Dimension 3: Commitment Coverage (0-100)
**Definition**: Degree to which steady-state spend is covered by commitments.

**Scoring Formula**:
```
Commitment_Score = (Coverage_Percent * 0.8) + (Commitment_Diversity_Score * 0.2)
Where Coverage_Percent = (Commitment_Spend / Steady_State_Spend) * 100
Commitment_Diversity_Score = (Commitment_Types_Used / 3) * 100
```

**Benchmarks**:
- 90-100: Excellent (>70% of steady-state covered, mixed commitment types)
- 70-89: Good (50-70% covered, some diversity)
- 50-69: Fair (30-50% covered, limited diversity)
- 0-49: Poor (<30% covered or single commitment type)

### Dimension 4: Tagging & Allocation Maturity (0-100)
**Definition**: Degree to which cloud spend can be allocated to business units and initiatives.

**Scoring Formula**:
```
Tagging_Score = (Coverage_Percent * 0.5) + (Quality_Score * 0.3) + (Automation_Score * 0.2)

Coverage_Percent = (Tagged_Spend / Total_Spend) * 100

Quality_Score = (Tag_Category_Count / 4) * 100
Tag categories: cost_center, environment, project, owner

Automation_Score = 0 if manual
                 50 if automated via IaC
                 100 if enforced via policy
```

**Benchmarks**:
- 90-100: Excellent (>90% tagged, all categories, enforced)
- 70-89: Good (70-90% tagged, 3 categories, automated)
- 50-69: Fair (50-70% tagged, 2 categories, some automation)
- 0-49: Poor (<50% tagged, 1 category, manual)

### Dimension 5: Unit Economics Visibility (0-100)
**Definition**: Degree to which cloud spend is tied to business value metrics.

**Scoring Formula**:
```
Unit_Econ_Score = (Metric_Count_Score * 0.6) + (Automation_Score * 0.4)

Metric_Count_Score = min(100, (Unit_Metric_Count / 5) * 100)
Unit metrics: cost_per_user, cost_per_transaction, cost_per_customer, cost_per_gb, etc.

Automation_Score = 0 if manual calculations
                 50 if automated dashboards
                 100 if integrated with product telemetry
```

**Benchmarks**:
- 90-100: Excellent (4-5 unit metrics, automated and integrated)
- 70-89: Good (2-3 metrics, automated dashboards)
- 50-69: Fair (1-2 metrics, some automation)
- 0-49: Poor (0-1 metrics, manual)

### Dimension 6: Architecture Efficiency (0-100)
**Definition**: Degree to which the architecture leverages cloud-native efficiency mechanisms.

**Scoring Formula**:
```
Arch_Efficiency_Score = (Auto_Scaling_Score * 0.25) + (Serverless_Adoption * 0.2) +
                       (Data_Transfer_Score * 0.15) + (Multi_Cloud_Score * 0.2) +
                       (Storage_Efficiency_Score * 0.2)

Auto_Scaling_Score = (Auto_Scaled_Resources / Total_Scaleable_Resources) * 100
Serverless_Adoption = (Serverless_Spend / Total_Spend) * 100
Data_Transfer_Score = 100 - ((Data_Transfer_Spend / Total_Spend) * 100)
Multi_Cloud_Score = 100 if optimal single-cloud or justified multi-cloud
                   50 if some multi-cloud waste
                   0 if significant sprawl
Storage_Efficiency_Score = (Tiered_Storage_Percent * 0.5) + (Lifecycle_Policy_Percent * 0.5)
```

**Benchmarks**:
- 90-100: Excellent (auto-scaling enabled, minimal data transfer, optimal storage)
- 70-89: Good (auto-scaling on most, reasonable data transfer)
- 50-69: Fair (limited auto-scaling, some data transfer waste)
- 0-49: Poor (no auto-scaling, high data transfer, inefficient storage)

### Composite Score (0-100)
Weighted aggregate of all dimensions:

```
Composite_Score = (Waste_Score * 0.25) + (Rightsizing_Score * 0.15) +
                  (Commitment_Score * 0.15) + (Tagging_Score * 0.15) +
                  (Unit_Econ_Score * 0.15) + (Arch_Efficiency_Score * 0.15)
```

**Composite Benchmarks**:
- 90-100: Excellent - Leading FinOps maturity
- 70-89: Good - Above average maturity
- 50-69: Fair - Average maturity with room for improvement
- 0-49: Poor - Significant improvement opportunities

## Procedure

### Step 1: Validate Input Data
1. Confirm intake, waste assessment, and commitment analysis are available
2. Validate data quality flags from prior stages
3. Note any limitations or gaps that affect scoring confidence

### Step 2: Calculate Dimension Scores
For each of the 6 dimensions:
1. **Gather metrics** from intake and prior assessments
2. **Apply scoring formula** as documented above
3. **Normalize to 0-100 range**
4. **Assign maturity level** based on benchmark ranges
5. **Document evidence**:
   - Framework reference (FinOps Framework, Well-Architected)
   - Industry benchmark for comparison
   - Data source (billing export, monitoring, etc.)
   - Assumptions (if any)

### Step 3: Calculate Composite Score
1. Apply weighted aggregate formula
2. Assign overall maturity level
3. Compare to industry benchmark (typically 50-60 for average orgs)

### Step 4: Gap Analysis
Identify gaps between current and target maturity (typically next level):

```
For each dimension:
  Current_Score = calculated
  Target_Score = next maturity threshold
  Gap = Target_Score - Current_Score
  Priority = Gap * Dimension_Weight
```

### Step 5: Framework Alignment
Map scores to FinOps Framework capabilities:

**Inform Phase Capabilities**:
- Visibility: Linked to Waste_Score + Tagging_Score
- Allocation: Linked to Tagging_Score + Unit_Econ_Score

**Optimize Phase Capabilities**:
- Rate Optimization: Linked to Commitment_Score
- Resource Efficiency: Linked to Rightsizing_Score + Waste_Score

**Operate Phase Capabilities**:
- Governance: Linked to Tagging_Score + Unit_Econ_Score
- Business Alignment: Linked to Unit_Econ_Score + Composite_Score

### Step 6: Generate Structured Output

```json
{
  "cost_scoring_version": "1.0",
  "scoring_timestamp": "ISO-8601",
  "scoring_period": {
    "start": "ISO-date",
    "end": "ISO-date"
  },
  "dimension_scores": {
    "waste_idle_spend": {
      "score": decimal,
      "weight": 0.25,
      "maturity_level": "excellent|good|fair|poor",
      "metrics": {
        "total_waste_percent": decimal,
        "total_waste_amount": decimal
      },
      "benchmark_comparison": string,
      "evidence": [],
      "gaps": []
    },
    "rightsizing_maturity": {
      "score": decimal,
      "weight": 0.15,
      "maturity_level": "excellent|good|fair|poor",
      "metrics": {
        "right_sized_percent": decimal,
        "oversized_count": integer,
        "utilization_stability": "stable|variable"
      },
      "benchmark_comparison": string,
      "evidence": [],
      "gaps": []
    },
    "commitment_coverage": {
      "score": decimal,
      "weight": 0.15,
      "maturity_level": "excellent|good|fair|poor",
      "metrics": {
        "coverage_percent": decimal,
        "commitment_types_used": integer,
        "diversity_score": decimal
      },
      "benchmark_comparison": string,
      "evidence": [],
      "gaps": []
    },
    "tagging_allocation_maturity": {
      "score": decimal,
      "weight": 0.15,
      "maturity_level": "excellent|good|fair|poor",
      "metrics": {
        "coverage_percent": decimal,
        "tag_categories_present": [string],
        "automation_level": "manual|automated|enforced"
      },
      "benchmark_comparison": string,
      "evidence": [],
      "gaps": []
    },
    "unit_economics_visibility": {
      "score": decimal,
      "weight": 0.15,
      "maturity_level": "excellent|good|fair|poor",
      "metrics": {
        "unit_metrics_defined": [string],
        "automation_level": "manual|dashboard|integrated"
      },
      "benchmark_comparison": string,
      "evidence": [],
      "gaps": []
    },
    "architecture_efficiency": {
      "score": decimal,
      "weight": 0.15,
      "maturity_level": "excellent|good|fair|poor",
      "metrics": {
        "auto_scaling_percent": decimal,
        "serverless_adoption_percent": decimal,
        "data_transfer_percent": decimal,
        "storage_tiering_percent": decimal
      },
      "benchmark_comparison": string,
      "evidence": [],
      "gaps": []
    }
  },
  "composite_score": {
    "score": decimal,
    "maturity_level": "excellent|good|fair|poor",
    "percentile_rank": "top_10%|top_25%|average|below_average",
    "industry_comparison": string
  },
  "finops_framework_alignment": {
    "inform_phase": {
      "visibility": {
        "maturity_level": "1|2|3|4",
        "capabilities_achieved": [string],
        "capabilities_missing": [string]
      },
      "allocation": {
        "maturity_level": "1|2|3|4",
        "capabilities_achieved": [string],
        "capabilities_missing": [string]
      }
    },
    "optimize_phase": {
      "rate_optimization": {
        "maturity_level": "1|2|3|4",
        "capabilities_achieved": [string],
        "capabilities_missing": [string]
      },
      "resource_efficiency": {
        "maturity_level": "1|2|3|4",
        "capabilities_achieved": [string],
        "capabilities_missing": [string]
      }
    },
    "operate_phase": {
      "governance": {
        "maturity_level": "1|2|3|4",
        "capabilities_achieved": [string],
        "capabilities_missing": [string]
      },
      "business_alignment": {
        "maturity_level": "1|2|3|4",
        "capabilities_achieved": [string],
        "capabilities_missing": [string]
      }
    }
  },
  "well_architected_alignment": {
    "cost_effective_resources": {
      "score": decimal,
      "assessment": string
    },
    "match_supply_and_demand": {
      "score": decimal,
      "assessment": string
    },
    "maximize_commitment_discounts": {
      "score": decimal,
      "assessment": string
    },
    "data_transfer_optimization": {
      "score": decimal,
      "assessment": string
    },
    "track_and_attribute_spend": {
      "score": decimal,
      "assessment": string
    },
    "optimize_over_time": {
      "score": decimal,
      "assessment": string
    }
  },
  "improvement_roadmap_priorities": [
    {
      "dimension": string,
      "current_score": decimal,
      "target_score": decimal,
      "gap": decimal,
      "priority": integer,
      "recommended_actions": [string],
      "expected_effort": "low|medium|high",
      "expected_impact": "low|medium|high",
      "evidence": []
    }
  ],
  "confidence_assessment": {
    "overall": "high|medium|low",
    "by_dimension": {},
    "data_limitations": []
  }
}
```

### Step 7: Devil's Advocate Review
Challenge scoring assumptions:
1. **Is the waste baseline accurate?** Verify data quality and coverage
2. **Are commitment scores inflated?** Check if commitments are effective or just purchased
3. **Is tagging quality overrated?** Ensure tags are actually used, not just applied
4. **Are unit metrics meaningful?** Confirm they drive decisions
5. **Is the composite weighting appropriate?** Consider organizational priorities

## Quality Gate

The cost scoring passes quality validation when ALL of the following are true:

- [ ] All 6 dimension scores have been calculated
- [ ] Each score cites a framework or states an assumption
- [ ] Benchmarks are provided for comparison
- [ ] Composite score uses documented weights
- [ ] FinOps Framework alignment is documented
- [ ] Well-Architected alignment is documented
- [ ] Improvement priorities are ranked by gap × weight
- [ ] Confidence levels are disclosed
- [ ] Devil's advocate challenges have been addressed
- [ ] Output is valid JSON per the schema above

## Framework References

### FinOps Foundation Maturity Model
- **Inform Phase Capabilities**: Visibility, Allocation, Benchmarking
- **Optimize Phase Capabilities**: Rate Optimization, Resource Efficiency, Demand Management
- **Operate Phase Capabilities**: Governance, Business Alignment, Continuous Improvement

### Cloud Well-Architected Cost Pillar
Six principles for cost optimization in the cloud.

## Industry Benchmarks (Evidence Sources)

- **Average FinOps maturity score**: 50-60/100 (FinOps Foundation 2024 survey)
- **Top quartile maturity score**: 75-85/100
- **Typical waste rate**: 20-35% (FinOps Foundation)
- **Best-in-class commitment coverage**: 70-80% (FinOps Foundation)
- **Average tagging coverage**: 60-70% (FinOps Foundation)

## Error Handling

### Missing Metrics
- Critical metric missing: Use conservative estimate, flag as medium/low confidence
- Multiple metrics missing: Dimension score = 0, flag as insufficient data

### Inconsistent Data
- Conflicting metrics from different sources: Flag discrepancy, use lower value
- Out-of-range values: Validate against physical limits (e.g., 100% tagging)

### Small Accounts
- Very small spend (<$1k/month): Benchmarks may not apply, note scale limitation

## Integration Points

This sub-skill is called by the main harness at Stage 4 (after waste detection and commitment modeling). Its output is consumed by:
- `sub-optimization-roadmap` (dimension scores and improvement priorities for roadmap)

## Example Session

**Input**: 30% waste, 50% rightsized, 60% commitment coverage, 70% tagged, 2 unit metrics, partial auto-scaling.

**Output highlights**:
- Waste Score: 40/100 (30% waste × 2 = 60 point deduction)
- Rightsizing Score: 75/100 (50% rightsized = 50 + 25 for stable utilization)
- Commitment Score: 68/100 (60% coverage, limited diversity)
- Tagging Score: 70/100 (70% coverage, 3 categories, automated)
- Unit Econ Score: 60/100 (2 metrics, dashboards)
- Arch Efficiency Score: 65/100 (partial auto-scaling, moderate serverless)
- Composite Score: 63/100 - Fair maturity, above average
- FinOps Alignment: Inform Maturity 3, Optimize Maturity 2, Operate Maturity 2
- Top Priority: Reduce waste from 30% to <15% (target: 70/100)
