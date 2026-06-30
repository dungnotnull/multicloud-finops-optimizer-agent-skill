# CROSS-SKILL INTEGRATION — Multi-cloud Cost Optimization (FinOps)

## Shared Sub-Skill Interfaces for Software-DevOps Cluster

This document defines the shared interfaces and patterns for reusing `multicloud-finops-optimizer` sub-skills across the Software, Code & Infra cluster.

## Cluster Context

**Cluster**: Software, Code & Infra (`software-devops`)
**Parent Skill**: `multicloud-finops-optimizer` (idea #201)
**Sibling Skills**: Other cost optimization, infrastructure analysis, and DevOps skills

## Reusable Sub-Skill Contracts

### 1. Intake Pattern (`sub-spend-intake`)

**Interface Contract**:
```yaml
name: intake-pattern
version: 1.0
purpose: Capture structured inputs for analysis via targeted questions
input: User request + optional context
output: Validated, structured intake record (JSON)
quality_gate: All required fields populated, no assumptions made
```

**Applicable To**: Any analysis skill requiring structured data collection

**Reusable Elements**:
- Field-by-field validation schema
- Targeted question generation
- Missing field detection
- Evidence source tracking
- Data quality scoring

**Integration Pattern**:
1. Clone `sub-spend-intake.md` structure
2. Replace field definitions with domain-specific fields
3. Keep validation, question generation, and quality gate logic
4. Output standard JSON structure for downstream consumption

**Example Adaptations**:
- Security analysis intake: Capture asset inventory, threat models, compliance requirements
- Performance analysis intake: Capture SLIs/SLOs, load patterns, architecture overview
- Reliability analysis intake: Capture failure modes, recovery objectives, dependencies

### 2. Detection Pattern (`sub-waste-detector`)

**Interface Contract**:
```yaml
name: detection-pattern
version: 1.0
purpose: Identify anomalies, issues, or optimization opportunities
input: Intake record + knowledge base
output: Structured findings with severity scoring
quality_gate: All findings evidence-linked, severity consistently scored
```

**Applicable To**: Any analysis skill detecting issues or opportunities

**Reusable Elements**:
- Multi-dimensional detection framework
- Severity scoring (Critical/High/Medium/Low)
- Evidence linking to frameworks
- Confidence assessment
- Structured findings format

**Integration Pattern**:
1. Define detection dimensions (e.g., waste → security vulnerabilities, performance bottlenecks)
2. Specify detection rules per dimension
3. Apply severity scoring formula
4. Link to domain frameworks
5. Output structured findings

**Example Adaptations**:
- Security vulnerability detection: Dimensions = CVE severity, exposure, exploitability
- Performance bottleneck detection: Dimensions = latency, throughput, resource contention
- Reliability risk detection: Dimensions = SLO violations, single points of failure, cascade risks

### 3. Scoring Pattern (`sub-cost-scoring`)

**Interface Contract**:
```yaml
name: scoring-pattern
version: 1.0
purpose: Score estate against maturity models or frameworks
input: Intake + detection + domain analysis outputs
output: Multi-dimensional maturity scores with gap analysis
quality_gate: All scores framework-linked, benchmarks provided
```

**Applicable To**: Any maturity assessment or compliance scoring

**Reusable Elements**:
- Multi-dimensional scoring framework
- Weighted composite score calculation
- Framework alignment mapping
- Benchmark comparisons
- Gap analysis for improvement

**Integration Pattern**:
1. Define scoring dimensions (typically 4-8)
2. Define maturity levels per dimension
3. Apply scoring formula per dimension
4. Calculate weighted composite
5. Map to framework capabilities
6. Identify gaps and prioritize

**Example Adaptations**:
- Security maturity scoring: Dimensions = visibility, vulnerability management, threat detection, incident response
- DevOps maturity scoring: Dimensions = CI/CD, IaC, monitoring, SRE practices
- Data governance scoring: Dimensions = catalog, lineage, quality, privacy

### 4. Recommendation Pattern (`sub-optimization-roadmap`)

**Interface Contract**:
```yaml
name: recommendation-pattern
version: 1.0
purpose: Prioritize and sequence improvement actions
input: All prior analysis outputs
output: Prioritized, actionable roadmap with owner assignment
quality_gate: Recommendations ranked by impact×effort, owners assigned
```

**Applicable To**: Any skill producing actionable recommendations

**Reusable Elements**:
- Impact × Effort × Risk prioritization formula
- Action categorization (Quick Win, Strategic, Foundation)
- Execution phasing
- Owner assignment by action type
- Resource requirement estimation
- Timeline sequencing

**Integration Pattern**:
1. Aggregate recommendations from all analysis stages
2. Enrich with impact, effort, risk assessments
3. Apply prioritization formula
4. Phase into execution waves
5. Assign owners and estimate resources
6. Generate structured roadmap

**Example Adaptations**:
- Security remediation roadmap: Prioritize vulnerabilities by exploitability×impact×effort
- Performance optimization roadmap: Prioritize improvements by latency gain×effort×risk
- Reliability improvement roadmap: Prioritize by SLO impact×effort×risk

## Data Type Definitions

### Intake Record (Standard)
```typescript
interface IntakeRecord {
  intake_version: string;
  intake_timestamp: ISO8601;
  classification: string;
  domain_specific_fields: Record<string, any>;
  data_quality: {
    completeness_percent: number;
    confidence_level: "high" | "medium" | "low";
    assumptions: string[];
    known_gaps: string[];
  };
  evidence_sources: Record<string, string>;
}
```

### Finding Record (Standard)
```typescript
interface Finding {
  finding_id: string;
  dimension: string;
  severity: "critical" | "high" | "medium" | "low";
  description: string;
  affected_resources: string[];
  metrics: Record<string, number>;
  evidence: Evidence[];
}

interface Evidence {
  source: string;
  framework?: string;
  benchmark?: string;
  assumption?: string;
}
```

### Score Record (Standard)
```typescript
interface DimensionScore {
  dimension: string;
  score: number; // 0-100
  weight: number;
  maturity_level: "excellent" | "good" | "fair" | "poor";
  metrics: Record<string, number>;
  benchmark_comparison: string;
  evidence: Evidence[];
  gaps: string[];
}
```

### Recommendation Record (Standard)
```typescript
interface Recommendation {
  recommendation_id: string;
  title: string;
  description: string;
  category: string;
  impact: {
    monthly_savings: number; // or domain-specific impact
    impact_level: "critical" | "high" | "medium" | "low";
  };
  effort: {
    estimated_days: number;
    effort_level: "trivial" | "low" | "medium" | "high" | "very_high";
  };
  risk: {
    risk_level: "none" | "low" | "medium" | "high" | "very_high";
    risk_score: number;
  };
  priority: {
    priority_score: number;
    rank: number;
  };
  ownership: {
    primary_owner: string;
    supporting_teams: string[];
  };
  evidence: Evidence[];
}
```

## Cross-Skill Workflow Integration

### Pattern 1: Sequential Analysis Chain
```
User Input
    ↓
Intake (any domain)
    ↓
Detection (domain-specific)
    ↓
Scoring (domain maturity)
    ↓
Recommendations (domain roadmap)
```

**Applicable To**: Any sequential analysis skill

### Pattern 2: Parallel Analysis with Synthesis
```
User Input
    ↓
Intake (shared)
    ↓
├─ Detection A (domain A)
├─ Detection B (domain B)
├─ Detection C (domain C)
    ↓
Scoring (integrated)
    ↓
Recommendations (unified roadmap)
```

**Applicable To**: Skills analyzing multiple domains (e.g., FinOps + Security + Reliability)

### Pattern 3: Iterative Refinement
```
User Input
    ↓
Intake (v1)
    ↓
Detection (v1)
    ↓
Gap Analysis
    ↓
Refined Intake (v2)
    ↓
Detection (v2) with focused analysis
    ↓
Scoring & Recommendations
```

**Applicable To**: Skills requiring deep dives into specific areas

## Shared Quality Gates

All skills in the cluster should implement these standard quality gates:

### Gate 1: Intake Completeness
- [ ] All required fields populated
- [ ] No silent defaults or assumptions
- [ ] Data quality score calculated
- [ ] Evidence sources cited

### Gate 2: Evidence-Linked Analysis
- [ ] Every material claim cites source or states assumption
- [ ] Framework references provided
- [ ] Benchmark comparisons included
- [ ] Confidence levels disclosed

### Gate 3: Consistent Scoring
- [ ] Scoring formulas documented
- [ ] Severity scales consistent
- [ ] Weights disclosed for composite scores
- [ ] Benchmark references current

### Gate 4: Actionable Recommendations
- [ ] Recommendations ranked by documented formula
- [ ] Impact quantified
- [ ] Effort estimated in days
- [ ] Risk assessed
- [ ] Owners assigned

### Gate 5: Devil's Advocate Review
- [ ] Key assumptions challenged
- [ ] Alternative scenarios considered
- [ ] SLO/constraints respected
- [ ] Edge cases addressed

## Cluster-Wide Standards

### JSON Schema Versioning
All structured outputs include `*_version: "1.0"` field for compatibility tracking.

### Timestamp Standards
All timestamps use ISO 8601 format (`YYYY-MM-DDTHH:MM:SSZ`).

### Confidence Levels
Standard three-tier confidence: `high` (resource-level data), `medium` (aggregated data), `low` (estimated/inferred).

### Severity Scale
Standard five-tier severity: `critical`, `high`, `medium`, `low`, `info`.

### Effort Estimation
Standard effort levels in person-days: `trivial` (<0.5), `low` (0.5-1), `medium` (1-5), `high` (5-20), `very_high` (>20).

### Risk Assessment
Standard five-tier risk: `none`, `low`, `medium`, `high`, `very_high`.

## Integration Example: Security + FinOps

A combined security and cost optimization analysis could leverage:

1. **Intake**: Clone from FinOps, add security-specific fields (asset inventory, threat models, compliance requirements)
2. **Detection**: Run both waste detection and vulnerability detection in parallel
3. **Scoring**: Run cost scoring and security maturity scoring
4. **Synthesis**: Generate unified roadmap prioritizing actions that improve both security AND cost efficiency

**Example Unified Recommendations**:
- Rightsizing oversized instances (cost) + removing unpatched legacy OS (security)
- Implementing tagging policy (cost allocation) + implementing data classification (security)
- Auto-scaling configuration (cost efficiency) + scaling security controls (security)

## Cluster Skills Directory

As the cluster grows, maintain a directory of skills using these patterns:

| Skill | Idea # | Uses Patterns | Status |
|-------|--------|---------------|--------|
| multicloud-finops-optimizer | 201 | Intake, Detection, Scoring, Recommendations | ✅ Complete |
| [TBD: security-vuln-scanner] | [TBD] | Intake, Detection, Scoring, Recommendations | Planned |
| [TBD: performance-optimizer] | [TBD] | Intake, Detection, Scoring, Recommendations | Planned |
| [TBD: reliability-analyzer] | [TBD] | Intake, Detection, Scoring, Recommendations | Planned |

## Maintenance

This integration document should be updated:
- When new reusable patterns are identified
- When interface contracts change
- When new cluster skills are added
- When quality gates are refined

**Version**: 1.0
**Last Updated**: 2025-06-18
**Next Review**: 2025-09-18 (quarterly)
