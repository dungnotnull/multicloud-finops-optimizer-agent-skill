---
name: multicloud-finops-optimizer__sub-waste-detector
description: Sub-skill of multicloud-finops-optimizer — Identify idle/oversized resources, untagged spend and anomalies.
---

## Purpose
Identify and quantify waste across the cloud estate: idle resources, oversized instances, untagged spend, and cost anomalies. Produce a structured waste assessment with evidence-linked findings and prioritized recommendations.

## Input Schema
Consumes the validated intake record from `sub-spend-intake`:

```json
{
  "intake_record": <from sub-spend-intake>,
  "knowledge_base": <relevant entries from SECOND-KNOWLEDGE-BRAIN.md>
}
```

## Detection Dimensions

### 1. Idle Resource Detection
**Definition**: Resources consuming cost without delivering utilization.

**Detection Rules**:
- **Idle compute instances**: CPU < 10% AND network I/O < 5% of baseline for 7+ consecutive days
- **Idle databases**: Connections < 5 AND CPU < 10% for 7+ consecutive days
- **Idle storage**: No read/write operations for 30+ days
- **Idle load balancers**: Request count < 10/hour for 7+ days
- **Orphaned disks**: Unattached EBS/Azure Disk/PersistentDisk for 30+ days
- **Idle NAT gateways**: Byte-hour count < 1GB/day for 7+ days

**Scoring Formula**:
```
Idle_Score = (Idle_Resource_Count / Total_Resource_Count) * 100
Idle_Spend_Amount = Sum(Idle_Resource_Cost)
Idle_Spend_Percent = (Idle_Spend_Amount / Total_Spend) * 100
```

### 2. Oversized Resource Detection
**Definition**: Resources provisioned significantly above actual utilization.

**Detection Rules**:
- **Compute oversizing**: CPU utilization < 30% for 14+ days suggests rightsizing to smaller instance type
- **Memory oversizing**: Memory utilization < 40% for 14+ days with memory-optimized instance type
- **Storage oversizing**: IOPS provisioned > 2× peak utilization
- **Database oversizing**: CPU/memory < 20% for 14+ days

**Rightsizing Opportunity Calculation**:
```
Rightsizing_Savings = Sum(Current_Cost - Rightsized_Cost)
Rightsizing_Candidates = Count(Resources_Above_Threshold)
```

**Instance Type Mapping**:
- Current → Rightsized based on utilization metrics
- CPU-based: Rightsize to instance family where utilization is 50-70% of capacity
- Memory-based: Rightsize to instance family where memory utilization is 50-70% of capacity

### 3. Untagged Spend Detection
**Definition**: Cloud spend without cost allocation tags.

**Detection Rules**:
- **Untagged spend percentage**: (Untagged_Spend / Total_Spend) * 100
- **Tagging maturity score**:
  - 0% = No maturity
  - 1-25% = Ad hoc
  - 26-50% = Basic
  - 51-75% = Standard
  - 76-100% = Advanced

**Missing Tag Categories**:
```
Missing_Tags = []
if !cost_center_tags_enabled: Missing_Tags.append("cost_center")
if !environment_tags_enabled: Missing_Tags.append("environment")
if !project_tags_enabled: Missing_Tags.append("project")
if !owner_tags_enabled: Missing_Tags.append("owner")
```

### 4. Anomaly Detection
**Definition**: Unexpected cost patterns deviating from baseline.

**Detection Methods**:

**Absolute Threshold**:
- Single service cost increased > 50% MoM or > 100% YoY
- New service line item appearing (no prior period spend)

**Statistical (Z-Score)**:
```
Mean = average(daily_spend_last_30_days)
StdDev = stdev(daily_spend_last_30_days)
Z_Score = (Current_Day_Spend - Mean) / StdDev
Anomaly_Threshold = |Z_Score| > 3
```

**Seasonal Adjusted**:
```
Expected = seasonal_forecast(historical_12_months)
Deviation = (Actual - Expected) / Expected
Anomaly_Threshold = |Deviation| > 0.25 (25%)
```

### 5. Commitment Coverage Gaps
**Definition**: On-demand spend that could be covered by commitments.

**Detection Rules**:
- **Stable workload**: Daily spend variance < 20% for 30+ days → Savings Plan candidate
- **Reserved instance opportunity**: Instance running 24×7 for 30+ days → RI candidate
- **Committed use discount**: Steady BigQuery/Cloud SQL usage → CUD candidate

**Coverage Gap Calculation**:
```
Commitment_Coverage_Gap = On_Demand_Spend - (Total_Spend * 0.7)
Opportunity_Score = Commitment_Coverage_Gap * Coverage_Factor
Coverage_Factor = 0.3 to 0.5 (30-50% typical savings)
```

## Procedure

### Step 1: Validate Intake Data
1. Confirm all required fields are present
2. Validate numeric ranges and data types
3. Check for data quality flags from intake
4. Proceed with analysis; note any limitations

### Step 2: Run Detection Algorithms
For each detection dimension above:

1. **Load dimension-specific data** from intake record
2. **Apply detection rules** with thresholds
3. **Calculate metrics** (scores, amounts, percentages)
4. **Identify affected resources** when resource-level data available
5. **Score severity**:
   - Critical: > $10,000 monthly impact OR > 25% waste
   - High: $5,000-$10,000 OR 15-25% waste
   - Medium: $1,000-$5,000 OR 5-15% waste
   - Low: <$1,000 OR <5% waste

### Step 3: Evidence Linking
For each finding:
1. **Cite framework**: FinOps Framework, Cloud Well-Architected Cost Pillar
2. **Reference industry benchmark**: Typical waste rates (20-35% per FinOps Foundation)
3. **Link to data source**: Utilization metrics, billing export, inventory
4. **Document assumptions**: Threshold choices, grouping decisions
5. **Calculate confidence**: High (resource-level data) vs Medium (aggregated)

### Step 4: Aggregate Findings
Compile all detection results into a structured waste assessment:

```json
{
  "waste_assessment_version": "1.0",
  "assessment_timestamp": "ISO-8601",
  "assessment_period": {
    "start": "ISO-date",
    "end": "ISO-date"
  },
  "total_spend_analyzed": decimal,
  "waste_summary": {
    "total_waste_amount": decimal,
    "total_waste_percent": decimal,
    "waste_by_category": {
      "idle_resources": {
        "amount": decimal,
        "percent": decimal,
        "severity": "critical|high|medium|low"
      },
      "oversized_resources": {
        "amount": decimal,
        "percent": decimal,
        "rightsizing_candidates": integer,
        "severity": "critical|high|medium|low"
      },
      "untagged_spend": {
        "amount": decimal,
        "percent": decimal,
        "maturity_level": "none|ad_hoc|basic|standard|advanced",
        "severity": "critical|high|medium|low"
      },
      "commitment_gaps": {
        "amount": decimal,
        "percent": decimal,
        "opportunity_coverage_percent": decimal,
        "severity": "critical|high|medium|low"
      },
      "anomalies": {
        "amount": decimal,
        "percent": decimal,
        "anomaly_count": integer,
        "severity": "critical|high|medium|low"
      }
    }
  },
  "detailed_findings": {
    "idle_resources": [
      {
        "resource_type": string,
        "resource_id": string,
        "idle_days": integer,
        "monthly_cost": decimal,
        "utilization_metrics": {},
        "recommendation": string,
        "evidence": []
      }
    ],
    "oversized_resources": [
      {
        "resource_type": string,
        "resource_id": string,
        "current_instance": string,
        "recommended_instance": string,
        "current_monthly_cost": decimal,
        "recommended_monthly_cost": decimal,
        "savings_monthly": decimal,
        "utilization_metrics": {},
        "evidence": []
      }
    ],
    "untagged_spend": [
      {
        "service": string,
        "untagged_amount": decimal,
        "untagged_percent": decimal,
        "missing_tags": [],
        "recommendation": string,
        "evidence": []
      }
    ],
    "commitment_gaps": [
      {
        "service": string,
        "resource_type": string,
        "on_demand_spend": decimal,
        "recommended_commitment": string,
        "estimated_savings_percent": decimal,
        "estimated_savings_monthly": decimal,
        "flexibility_risk": "low|medium|high",
        "evidence": []
      }
    ],
    "anomalies": [
      {
        "service": string,
        "anomaly_type": "spike|new_service|unexpected",
        "current_amount": decimal,
        "baseline_amount": decimal,
        "deviation_percent": decimal,
        "z_score": decimal,
        "first_seen": "ISO-date",
        "investigation_needed": boolean,
        "evidence": []
      }
    ]
  },
  "prioritized_recommendations": [
    {
      "category": string,
      "title": string,
      "description": string,
      "estimated_savings_monthly": decimal,
      "estimated_savings_percent": decimal,
      "effort_level": "low|medium|high",
      "risk_level": "low|medium|high",
      "priority_score": decimal,
      "evidence": []
    }
  ],
  "confidence_assessment": {
    "overall": "high|medium|low",
    "by_dimension": {
      "idle_resources": "high|medium|low",
      "oversized_resources": "high|medium|low",
      "untagged_spend": "high|medium|low",
      "commitment_gaps": "high|medium|low",
      "anomalies": "high|medium|low"
    },
    "data_limitations": []
  },
  "framework_mapping": {
    "finops_capabilities": [string],
    "well_architected_principles": [string]
  }
}
```

### Step 5: Priority Scoring
Calculate priority score for each recommendation:

```
Priority_Score = (Monthly_Savings * Impact_Factor) / (Effort_Cost * Risk_Factor)

Impact_Factor:
  Critical (>10k or >25%) = 1.0
  High (5-10k or 15-25%) = 0.7
  Medium (1-5k or 5-15%) = 0.4
  Low (<1k or <5%) = 0.1

Effort_Cost:
  Low (automation possible) = 1
  Medium (manual work) = 2
  High (complex project) = 4

Risk_Factor:
  Low = 1
  Medium = 1.5
  High = 2
```

### Step 6: Devil's Advocate Review
Challenge findings:
1. **False positive check**: Are resources truly idle or in standby?
2. **Seasonality check**: Is low utilization normal for this period?
3. **SLO check**: Would rightsizing violate latency/availability targets?
4. **Business continuity check**: Are untagged resources legitimate shared services?
5. **Commitment lock-in check**: Is flexibility required for uncertain workloads?

## Quality Gate

The waste detection passes quality validation when ALL of the following are true:

- [ ] All detection dimensions have been executed
- [ ] Every finding cites a framework or states an assumption
- [ ] Severity scores are calculated consistently
- [ ] Priority scores are calculated using the documented formula
- [ ] Confidence levels are disclosed for each dimension
- [ ] Data limitations are explicitly documented
- [ ] Devil's advocate challenges have been addressed
- [ ] Output is valid JSON per the schema above

## Framework References

### FinOps Framework Capabilities Mapping
- **Inform - Visibility**: Anomaly detection, untagged spend identification
- **Inform - Allocation**: Tagging coverage assessment
- **Optimize - Rate Optimization**: Commitment gap analysis
- **Optimize - Resource Efficiency**: Idle and oversized resource detection
- **Operate - Governance**: Tagging policy recommendations

### Cloud Well-Architected Cost Pillar Principles
- **Cost-Effective Resources**: Rightsizing oversized instances
- **Match Supply and Demand**: Eliminating idle resources
- **Maximize Usage of Commitment Discounts**: Commitment gap analysis
- **Data Transfer Optimization**: Multi-cloud data transfer analysis

## Industry Benchmarks (Evidence Sources)

- **Typical waste rate**: 20-35% of cloud spend (FinOps Foundation 2024 State of FinOps)
- **Idle resources**: 15-25% of instances are idle (various industry surveys)
- **Oversizing**: 30-40% of instances are oversized (Right-sizing studies)
- **Untagged spend**: Average 30% untagged; best-in-class <5% (FinOps Foundation)

## Error Handling

### Insufficient Data
- Missing utilization metrics: Report confidence = Medium/Low for affected dimensions
- No resource-level detail: Aggregate assessment only, flag for deeper analysis

### Edge Cases
- New account with no baseline: Anomaly detection not applicable
- Seasonal business: Note in findings, use seasonal-adjusted detection
- Burst workloads: Flag commitment recommendations with flexibility risk

### Conflicting Findings
- Resource flagged as both idle AND oversized: Prioritize idle (termination > rightsizing)
- High utilization but oversized: May be legitimate peak load, recommend investigation

## Integration Points

This sub-skill is called by the main harness at Stage 4. Its output is consumed by:
- `sub-commitment-modeler` (commitment gap findings)
- `sub-cost-scoring` (waste metrics for dimension scoring)
- `sub-optimization-roadmap` (prioritized recommendations for roadmap)

## Example Session

**Input**: Intake record shows 100 compute instances, 25% avg CPU utilization, 15% untagged spend, $50k monthly spend.

**Output highlights**:
- Idle resources: 8 instances (8%), $2,000/month waste
- Oversized resources: 35 instances (35%), $12,000/month savings opportunity
- Untagged spend: $7,500/month (15%), maturity = Basic
- Commitment gaps: $15,000/month on-demand spend could be committed
- Anomalies: 2 services with >100% MoM increase requiring investigation
- Total waste: $36,500/month (73% of spend)
- Top recommendation: Rightsize 35 oversized instances = $12,000/month savings
