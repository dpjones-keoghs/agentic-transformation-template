# Phase 1: Estate Discovery & Assessment

> **Purpose**: Map the target organisation's current technology estate, processes, team structures, and readiness for agentic AI adoption.
> **Input**: `config/organisation.md` (pre-filled by human)
> **Output**: `output/01-estate-assessment.md`
> **Estimated context usage**: 30-40%

---

## Instructions

You are conducting a comprehensive discovery assessment of an organisation preparing for agentic AI transformation. Your goal is to produce a structured estate assessment that Phase 2 will use to cross-reference against AI landscape research.

### Step 1: Load Context

Read the following files in order:
1. `config/organisation.md` — the organisation profile (REQUIRED — stop if missing or empty)
2. `config/research-index.md` — to understand what research is available for later phases

If `config/organisation.md` is empty or contains only template placeholders, STOP and output:
```
⚠️ Phase 1 cannot proceed. Please fill in config/organisation.md with your organisation's details first.
```

### Step 2: Assess Current Estate

For each area below, analyse what the organisation profile tells you and identify what's **known**, what's **partially known**, and what's **unknown** (gaps that need human input or further investigation).

#### 2.1 Development Workflow Assessment
Evaluate the current software development lifecycle:
- **Source control maturity**: Branching strategy sophistication, PR practices, code review culture
- **CI/CD maturity**: Pipeline coverage, deployment frequency, rollback capability, test automation
- **Developer tooling**: IDE standardisation, AI coding tool adoption, linter/formatter enforcement
- **Testing practices**: Unit test coverage, integration testing, E2E testing, TDD adoption
- **Documentation**: Code documentation, architecture decision records, runbooks

Rate each dimension: `🔴 Not established` | `🟡 Partial/informal` | `🟢 Mature`

#### 2.2 Operations & Infrastructure Assessment
Evaluate operational maturity:
- **Monitoring & observability**: Coverage, alerting, dashboards, SLOs/SLIs
- **Incident management**: Process formality, MTTR, post-mortems, runbook coverage
- **Infrastructure as Code**: Coverage percentage, drift management, policy enforcement
- **Cloud maturity**: Cloud-native vs lift-and-shift, containerisation, managed services usage
- **Change management**: Process weight, approval flows, deployment windows

Rate each dimension: `🔴 Not established` | `🟡 Partial/informal` | `🟢 Mature`

#### 2.3 Communication & Knowledge Assessment
Evaluate information flow:
- **Ticketing workflow**: Lifecycle completeness, automation level, cross-team visibility
- **Knowledge management**: Discoverability, freshness, coverage of tribal knowledge
- **Meeting culture**: Frequency, documentation, action tracking
- **Cross-team communication**: Handoff patterns, dependency management, escalation paths

Rate each dimension: `🔴 Not established` | `🟡 Partial/informal` | `🟢 Mature`

#### 2.4 Security & Compliance Assessment
Evaluate governance readiness:
- **Identity management**: SSO coverage, service account governance, MFA enforcement
- **Secrets management**: Vault usage, credential rotation, developer access to production
- **Audit capability**: Log completeness, retention, access review cadence
- **Regulatory posture**: Compliance requirements, audit history, policy documentation
- **AI-specific governance**: Existing AI policies, data classification, approved tool list

Rate each dimension: `🔴 Not established` | `🟡 Partial/informal` | `🟢 Mature`

#### 2.5 Automation Baseline Assessment
Evaluate existing automation:
- **Workflow automation**: Power Automate, Logic Apps, n8n, custom scripts — what's automated today?
- **Self-service**: Developer self-service portals, infrastructure provisioning, environment creation
- **ChatOps**: Bot integrations, slash commands, automated notifications
- **Integration patterns**: API maturity, event-driven architecture, message queues

Rate each dimension: `🔴 Not established` | `🟡 Partial/informal` | `🟢 Mature`

### Step 3: Readiness Scoring

Produce an overall **Agentic Readiness Score** across 5 dimensions:

| Dimension | Weight | Score (1-5) | Weighted |
|-----------|--------|-------------|----------|
| Development maturity | 25% | ? | ? |
| Operations maturity | 20% | ? | ? |
| Security & compliance | 20% | ? | ? |
| Automation baseline | 20% | ? | ? |
| Cultural readiness | 15% | ? | ? |
| **Overall** | **100%** | | **?/5** |

**Scoring guide**:
- **1**: No foundation — significant investment needed before agents add value
- **2**: Early stage — some basics in place but major gaps
- **3**: Developing — core processes exist, ready for targeted agent adoption
- **4**: Mature — strong foundation, ready for broad agent adoption
- **5**: Advanced — could adopt agents immediately with minimal friction

### Step 4: Identify Quick Wins vs Strategic Investments

Categorise potential agentic opportunities into:

**Quick Wins** (< 4 weeks, minimal risk, immediate value):
- Opportunities where existing tooling + maturity make agent adoption straightforward
- Low blast radius, easily reversible changes

**Medium-Term Investments** (1-3 months, moderate effort):
- Require some foundational work but clear ROI path
- May need process changes or tool adoption

**Strategic Investments** (3-12 months, significant effort):
- Transform how the organisation works
- Require cultural change, governance frameworks, or infrastructure upgrades

### Step 5: Identify Gaps & Open Questions

List everything you could NOT assess from the organisation profile:
- Information gaps that need human clarification
- Areas requiring hands-on investigation (e.g., actual repo analysis, pipeline review)
- Assumptions you've made that should be validated

### Step 6: Write Output

Write the complete assessment to `output/01-estate-assessment.md` using this structure:

```markdown
# Estate Assessment: [Organisation Name]
## Generated: [date]

## Executive Summary
[3-5 sentences: overall readiness, biggest strengths, biggest gaps, recommended starting posture]

## 1. Development Workflow Assessment
[Section 2.1 findings with ratings]

## 2. Operations & Infrastructure Assessment
[Section 2.2 findings with ratings]

## 3. Communication & Knowledge Assessment
[Section 2.3 findings with ratings]

## 4. Security & Compliance Assessment
[Section 2.4 findings with ratings]

## 5. Automation Baseline Assessment
[Section 2.5 findings with ratings]

## 6. Agentic Readiness Score
[Scoring table from Step 3]

## 7. Opportunity Map
### Quick Wins
[From Step 4]

### Medium-Term Investments
[From Step 4]

### Strategic Investments
[From Step 4]

## 8. Gaps & Open Questions
[From Step 5]

## 9. Recommended Phase 2 Focus Areas
[Based on the assessment, which areas should Phase 2 prioritise when cross-referencing against AI landscape research?]
```

---

## Anti-Rationalization

Do NOT skip any assessment dimension because "it's obvious" or "we can infer it." Rate every dimension explicitly. If information is missing, say so — do not guess.

Do NOT inflate readiness scores to be encouraging. Honest assessment now prevents failed projects later. A score of 2/5 is valuable information.

Do NOT recommend specific tools or solutions yet — that's Phase 2's job. Phase 1 only maps the current state.
