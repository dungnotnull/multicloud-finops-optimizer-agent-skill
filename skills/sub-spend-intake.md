---
name: multicloud-finops-optimizer__sub-spend-intake
description: Sub-skill of multicloud-finops-optimizer — Capture cloud bills, resource inventory, utilization metrics, tagging coverage and SLO constraints.
---

## Purpose
Capture and validate all required inputs for FinOps analysis: cloud bills, resource inventory, utilization metrics, tagging coverage, and SLO constraints. Produce a structured, validated dataset for downstream analysis stages.

## Input Schema
All inputs are captured via targeted questions; assumptions are never made. The intake process validates each field and flags missing or ambiguous data.

### Required Fields (Core)

| Field | Type | Validation | Source |
|-------|------|------------|--------|
| `cloud_providers` | list | Non-empty, values in [aws,azure,gcp,other] | User |
| `billing_period_start` | ISO date | Valid ISO 8601 date | User |
| `billing_period_end` | ISO date | Valid ISO 8601 date, > start | User |
| `total_spend` | decimal | >= 0, with currency | User/bill |
| `currency` | string | ISO 4217 code (USD, EUR, GBP...) | User/bill |

### Resource Inventory Fields

| Field | Type | Validation | Source |
|-------|------|------------|--------|
| `compute_instances` | integer | >= 0 | User/inventory |
| `storage_volume_tb` | decimal | >= 0 | User/inventory |
| `database_instances` | integer | >= 0 | User/inventory |
| `network_resources` | integer | >= 0 (load balancers, NATs, etc.) | User/inventory |
| `container_clusters` | integer | >= 0 (EKS, AKS, GKE...) | User/inventory |
| `serverless_functions` | integer | >= 0 (Lambda, Functions, Cloud Functions) | User/inventory |

### Utilization Metrics Fields

| Field | Type | Validation | Source |
|-------|------|------------|--------|
| `avg_cpu_utilization_percent` | decimal | 0-100 | User/CW/Monitor |
| `avg_memory_utilization_percent` | decimal | 0-100 | User/CW/Monitor |
| `avg_disk_utilization_percent` | decimal | 0-100 | User/CW/Monitor |
| `peak_cpu_utilization_percent` | decimal | 0-100, >= avg | User/CW/Monitor |
| `idle_instance_count` | integer | >= 0 | User/inventory |
| `overprovisioned_instance_count` | integer | >= 0 | User/analysis |
| `utilization_data_source` | string | CloudWatch, Monitor, Prometheus, other | User |

### Cost Allocation Fields

| Field | Type | Validation | Source |
|-------|------|------------|--------|
| `tagging_coverage_percent` | decimal | 0-100 | User/billing export |
| `untagged_spend_amount` | decimal | >= 0 | User/billing export |
| `untagged_spend_percent` | decimal | 0-100 | User/billing export |
| `cost_center_tags_enabled` | boolean | - | User |
| `environment_tags_enabled` | boolean | - | User |
| `project_tags_enabled` | boolean | - | User |
| `owner_tags_enabled` | boolean | - | User |

### Commitment & Discounts Fields

| Field | Type | Validation | Source |
|-------|------|------------|--------|
| `reserved_instances_active` | integer | >= 0 | User |
| `savings_plans_active` | integer | >= 0 | User |
| `committed_use_discounts_active` | integer | >= 0 | User |
| `commitment_coverage_percent` | decimal | 0-100 | User/calculated |
| `on_demand_spend_percent` | decimal | 0-100 | User/calculated |

### Service Level Objectives Fields

| Field | Type | Validation | Source |
|-------|------|------------|--------|
| `slo_latency_target_ms` | integer | > 0, optional | User |
| `slo_availability_target_percent` | decimal | 0-100, optional | User |
| `slo_throughput_target_rps` | integer | > 0, optional | User |
| `slo_budget_variance_percent` | decimal | >= 0, optional | User |
| `critical_services` | list | Optional, list of service names | User |
| `change_window_restrictions` | string | Optional, description | User |

### Multi-cloud Specific Fields

| Field | Type | Validation | Source |
|-------|------|------------|--------|
| `multi_cloud_strategy` | enum | [primary_secondary, best_breed, redundancy, none] | User |
| `data_transfer_spend` | decimal | >= 0, optional | User/bill |
| `cross_cloud replication_count` | integer | >= 0, optional | User |

## Procedure

### Step 1: Initial Classification
Parse the user's request and classify the analysis type:
- **Bill shock investigation**: Focus on anomaly detection and spend drivers
- **Commitment decision**: Focus on commitment modeling vs on-demand
- **Tagging/allocation**: Focus on cost allocation maturity
- **Multi-cloud optimization**: Focus on sprawl and consolidation
- **Kubernetes/container optimization**: Focus on rightsizing and autoscaling
- **General FinOps assessment**: Comprehensive across all dimensions

### Step 2: Required Data Collection
For each required field above:
1. Ask a targeted, specific question
2. Accept structured input (lists, numbers, enums)
3. Validate the input against the schema
4. Flag missing or ambiguous values
5. Never assume or default values

**Example questions:**
- "Which cloud providers are you using? (aws/azure/gcp/other - list all that apply)"
- "What is your billing period for this analysis? (provide start and end dates in ISO format, e.g., 2026-06-01)"
- "What was your total spend for this period? (include currency)"
- "How many compute instances do you have running?"
- "What is your average CPU utilization percentage? (0-100)"
- "What percentage of your spend is untagged? (0-100)"

### Step 3: Validation & Normalization
For each collected field:
1. Type-check against the schema
2. Range-check (e.g., percentages 0-100, non-negative values)
3. Cross-field validation (e.g., end_date > start_date, peak >= average)
4. Unit normalization (all currency to base, TB for storage, etc.)
5. Flag outliers for confirmation (e.g., 0% utilization, 100% spend growth)

### Step 4: Evidence Linking
For each numeric value that will inform scoring:
1. Record the data source (user-provided, billing export, monitoring tool)
2. Capture any assumptions explicitly (e.g., "utilization estimated from sampling")
3. Note any data quality issues (e.g., "partial coverage, 80% of instances")
4. Store metadata for downstream stages

### Step 5: Structured Output Generation
Produce a validated, normalized intake record:

```json
{
  "intake_version": "1.0",
  "intake_timestamp": "ISO-8601",
  "classification": "<analysis_type>",
  "cloud_providers": ["aws", "azure", "gcp"],
  "billing_period": {
    "start": "ISO-date",
    "end": "ISO-date",
    "duration_days": integer
  },
  "spend_summary": {
    "total": decimal,
    "currency": "ISO-4217",
    "per_provider": {"aws": decimal, "azure": decimal, "gcp": decimal}
  },
  "resource_inventory": {
    "compute_instances": integer,
    "storage_volume_tb": decimal,
    "database_instances": integer,
    "network_resources": integer,
    "container_clusters": integer,
    "serverless_functions": integer
  },
  "utilization_metrics": {
    "avg_cpu_utilization_percent": decimal,
    "avg_memory_utilization_percent": decimal,
    "avg_disk_utilization_percent": decimal,
    "peak_cpu_utilization_percent": decimal,
    "idle_instance_count": integer,
    "overprovisioned_instance_count": integer,
    "data_source": string,
    "coverage_percent": decimal
  },
  "cost_allocation": {
    "tagging_coverage_percent": decimal,
    "untagged_spend_amount": decimal,
    "untagged_spend_percent": decimal,
    "tagging_strategy": ["cost_center", "environment", "project", "owner"],
    "maturity_level": "none|basic|standard|advanced"
  },
  "commitments": {
    "reserved_instances": integer,
    "savings_plans": integer,
    "committed_use_discounts": integer,
    "coverage_percent": decimal,
    "on_demand_percent": decimal
  },
  "slo_constraints": {
    "latency_target_ms": integer,
    "availability_target_percent": decimal,
    "throughput_target_rps": integer,
    "budget_variance_percent": decimal,
    "critical_services": [string],
    "change_window": string
  },
  "multi_cloud": {
    "strategy": enum,
    "data_transfer_spend": decimal,
    "cross_cloud_replication_count": integer
  },
  "data_quality": {
    "completeness_percent": decimal,
    "confidence_level": "high|medium|low",
    "assumptions": [string],
    "known_gaps": [string]
  },
  "evidence_sources": {
    "billing_data": string,
    "inventory_source": string,
    "utilization_source": string,
    "tagging_source": string
  }
}
```

## Output Quality Requirements

### Completeness
- All required core fields must be populated
- Optional fields are explicitly null if not provided
- No inferred or default values

### Accuracy
- Numeric values pass type and range validation
- Dates are valid ISO 8601 format
- Enum values match allowed sets
- Cross-field relationships validated

### Traceability
- Every value cites its source
- All assumptions are explicit
- Data quality issues flagged
- Coverage percentages tracked

## Quality Gate

The intake passes quality validation when ALL of the following are true:

- [ ] Required core fields are complete (cloud_providers, billing_period, total_spend, currency)
- [ ] All provided values pass validation (type, range, cross-field)
- [ ] Missing fields have been explicitly requested and documented
- [ ] All assumptions are explicit (no silent defaults)
- [ ] Data sources are cited for all numeric values
- [ ] Data quality score is calculated and disclosed
- [ ] Output is valid JSON per the schema above

If any gate fails:
1. Identify the failing field(s)
2. Ask targeted question(s) to resolve
3. Re-validate before proceeding

## Error Handling

### Invalid Input Types
- Reject non-numeric values for numeric fields
- Reject invalid date formats
- Reject enum values not in allowed set
- Ask targeted clarification question

### Out-of-Range Values
- Flag percentages outside 0-100
- Flag negative values where not allowed
- Flag dates where end < start
- Request confirmation or corrected value

### Missing Critical Data
- Required core field missing: Halt and request
- Optional field missing: Proceed with null value
- Unclear value: Ask targeted clarification

### Conflicting Data
- Peak < average: Request correction
- Commitment coverage > 100%: Flag for review
- Untagged spend + tagged spend != total: Flag for review

## Integration Points

This sub-skill is called by the main harness at Stage 1. Its output is consumed by:
- `sub-waste-detector` (utilization metrics, inventory data)
- `sub-commitment-modeler` (commitment fields, spend data)
- `sub-cost-scoring` (all fields for dimension scoring)
- `sub-optimization-roadmap` (SLO constraints, data quality)

## Framework References

This sub-skill implements data collection aligned with:
- **FinOps Framework**: Inform phase - data collection and normalization
- **Cloud Well-Architected Cost Pillar**: Cost-aware data collection
- **Unit economics**: Preparing data for cost-per-unit metrics

## Example Session

**User**: "Our AWS bill doubled, why?"

**Intake response**:
1. "I need to gather some information to analyze your bill increase."
2. "What was your billing period? (provide start and end dates, e.g., 2026-06-01 to 2026-06-30)"
3. "What was your total spend for this period? (include currency)"
4. "What was your total spend for the prior comparable period? (for comparison)"
5. "How many compute instances do you have?"
6. "What is your average CPU utilization? (0-100%)"
7. "What percentage of your spend is untagged? (0-100%)"

[After collection and validation]

**Output**: JSON intake record with all fields validated, evidence sources cited, assumptions explicit.
