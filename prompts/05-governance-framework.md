# Phase 5: Governance, Security & Compliance Framework

> **Purpose**: Design the governance framework for the organisation's agentic AI deployment — covering identity, permissions, audit, compliance, cost controls, and human oversight.
> **Input**: `output/03-strategic-blueprint.md`, `output/04-implementation-specs/_index.md`, `config/organisation.md`
> **Output**: `output/05-governance-framework.md`
> **Estimated context usage**: 35-45%

---

## Instructions

You are designing the governance, security, and compliance framework that wraps around the entire agentic AI transformation. This is not optional infrastructure — without this framework, the transformation will fail or create unacceptable risk. Reference: 79% of organisations with agents in production lack formal security policies; 90% of agents are over-permissioned.

### Step 1: Load Context

Read the following files:
1. `output/03-strategic-blueprint.md` — workstreams and roadmap (REQUIRED)
2. `output/04-implementation-specs/_index.md` — specs summary (REQUIRED)
3. `config/organisation.md` — organisation profile, especially regulatory and risk sections
4. Selectively load `output/04-implementation-specs/{workstream}.md` for workstreams with significant security implications

If the blueprint doesn't exist, STOP:
```
⚠️ Phase 5 cannot proceed. Complete Phases 3 and 4 first.
```

### Step 2: Agent Identity & Access Management

Design the identity framework for all agents across all workstreams:

#### 2.1 Identity Architecture

```markdown
### Identity Model
- **Identity provider**: [based on org's directory — e.g., Entra ID, Okta]
- **Agent identity pattern**: [service principal, managed identity, dedicated accounts]
- **Naming convention**: `agent-{workstream}-{function}` (e.g., `agent-devops-pr-review`)
- **Group structure**: Security groups for agent role-based access

### Identity Registry
| Agent Identity | Workstream | Purpose | Systems Accessed | Credential Type | Rotation |
|---------------|-----------|---------|-----------------|----------------|----------|
| [name] | [workstream] | [purpose] | [list] | [type] | [cadence] |
```

#### 2.2 Permission Model

Follow the **Non-Human Identity (NHI)** approach from the research:

```markdown
### Least-Privilege Matrix
| Agent | System | Permissions Granted | Permissions Explicitly Denied | Justification |
|-------|--------|-------------------|------------------------------|--------------|
| [agent] | [system] | [specific perms] | [what's blocked] | [why] |

### Privilege Escalation Policy
- **Default**: All agents operate at minimum privilege
- **Escalation**: [process for temporary elevation]
- **Emergency**: [break-glass procedure]
- **Audit**: All escalations logged and reviewed [frequency]

### Read vs Write Boundaries
- **Read-only by default**: Agents start with read-only access
- **Write access**: Requires explicit approval per system, per agent
- **Production access**: Never direct — changes only via PR/change management
```

#### 2.3 Credential Management

```markdown
### Secrets Management
- **Vault**: [based on org's stack — e.g., Azure Key Vault, HashiCorp Vault]
- **Credential types**: [PAT, OAuth, managed identity, API key — per system]
- **Rotation policy**: [maximum lifetime per credential type]
- **Emergency revocation**: [process and responsible party]

### Token/API Key Budget Controls
| Agent | Provider | Token Limit (Daily) | Token Limit (Monthly) | Cost Limit | Alert Threshold |
|-------|----------|-------------------|---------------------|-----------|----------------|
| [agent] | [e.g., Anthropic] | [limit] | [limit] | [limit] | [% of limit] |
```

### Step 3: Human Oversight & Autonomy Levels

Design graduated autonomy levels aligned with Deloitte's "Silicon Workforce" framework:

```markdown
### Autonomy Level Definitions
| Level | Name | Description | Approval Required | Example |
|-------|------|-------------|-------------------|---------|
| 0 | Suggest | Agent suggests, human decides and acts | Every action | "This ticket might be P1" |
| 1 | Draft | Agent drafts, human reviews and approves | Every action | "Here's a PR review comment" |
| 2 | Act & Report | Agent acts, human is notified | Post-action review | "I assigned this ticket to Team X" |
| 3 | Act Silently | Agent acts, logged for audit | Periodic audit | "Auto-formatted PR, ran lints" |
| 4 | Autonomous | Agent acts and self-monitors | Exception-based | "Resolved known error pattern" |

### Autonomy Assignment
| Agent / Action | Initial Level | Target Level (6mo) | Promotion Criteria |
|---------------|--------------|-------------------|--------------------|
| [agent/action] | [0-4] | [0-4] | [what must be true to increase] |

### Circuit Breakers
| Trigger | Action | Notification | Recovery |
|---------|--------|-------------|----------|
| Agent error rate > [X]% | Pause agent | Alert [team] | Manual review required |
| Cost exceeds [X]/hour | Throttle to Level 0 | Alert [team] | Budget review |
| Security anomaly detected | Suspend agent identity | Alert [team] + security | Incident response |
| Agent attempts denied action | Block and log | Alert [team] | Review permissions |
| [Custom per workstream] | [action] | [who] | [how] |
```

### Step 4: Audit & Observability

```markdown
### Audit Requirements
| Category | What's Logged | Where | Retention | Access |
|----------|-------------|-------|-----------|--------|
| Agent actions | All tool invocations, inputs, outputs | [system] | [period] | [who] |
| Decisions | Agent reasoning for significant choices | [system] | [period] | [who] |
| Escalations | All human-in-the-loop interactions | [system] | [period] | [who] |
| Costs | Token usage, API calls, compute | [system] | [period] | [who] |
| Security events | Permission denials, anomalies, credential usage | [system] | [period] | [who] |

### Observability Stack
- **Metrics**: [e.g., OpenTelemetry → Azure Monitor / Grafana / Datadog]
- **Traces**: [agent action chains, latency, error rates]
- **Logs**: [centralised logging — e.g., Azure Log Analytics, ELK]
- **Dashboards**: [what dashboards are needed and who sees them]
- **Alerts**: [what triggers alerts and who receives them]

### Reporting Cadence
| Report | Audience | Frequency | Content |
|--------|---------|-----------|---------|
| Agent Activity Summary | Engineering leads | Daily | Actions taken, errors, escalations |
| Cost & Usage | Finance / Management | Weekly | Spend vs budget, trending |
| Security Review | Security team | Weekly | Anomalies, permission reviews |
| Transformation Progress | Senior management | Monthly | Milestones, ROI, risks |
| Compliance Report | Compliance / Audit | Quarterly | Regulatory alignment, audit findings |
```

### Step 5: Compliance & Regulatory Alignment

```markdown
### Regulatory Mapping
| Regulation | Applicability | Requirements | Gap | Remediation |
|-----------|--------------|-------------|-----|-------------|
| [e.g., EU AI Act] | [Yes/No/Partial] | [specific requirements] | [current gap] | [what to do] |
| [e.g., GDPR] | [Yes/No/Partial] | [specific requirements] | [current gap] | [what to do] |
| [e.g., SOC 2] | [Yes/No/Partial] | [specific requirements] | [current gap] | [what to do] |
| [e.g., ISO 42001] | [Yes/No/Partial] | [specific requirements] | [current gap] | [what to do] |

### OWASP Top 10 for Agentic Applications Alignment
| Risk Code | Risk Name | Applicability | Mitigation | Status |
|-----------|-----------|--------------|-----------|--------|
| ASI01 | Agent Goal Hijacking | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI02 | Tool Misuse & Exploitation | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI03 | Identity & Privilege Abuse | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI04 | Unsafe Agent Memory | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI05 | Unsafe Tool Chaining | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI06 | Insufficient Grounding | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI07 | Uncontrolled Autonomy | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI08 | Cascading Failures | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI09 | Human-Agent Trust Exploitation | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |
| ASI10 | Rogue Agents | [H/M/L] | [mitigation] | [Planned/In-place/N/A] |

### Data Classification for Agent Access
| Data Category | Classification | Agent Access Allowed | Conditions |
|--------------|---------------|---------------------|-----------|
| Source code | [level] | [Yes/No/Limited] | [conditions] |
| Customer data | [level] | [Yes/No/Limited] | [conditions] |
| Financial data | [level] | [Yes/No/Limited] | [conditions] |
| Credentials/Secrets | Critical | No (via vault only) | Never in agent context |
| Internal comms | [level] | [Yes/No/Limited] | [conditions] |
```

### Step 6: Cost Governance

```markdown
### Budget Structure
| Category | Monthly Budget | Annual Budget | Owner | Alert At |
|----------|--------------|--------------|-------|---------|
| AI API costs (tokens) | [amount] | [amount] | [who] | [80%] |
| Infrastructure | [amount] | [amount] | [who] | [80%] |
| Licensing | [amount] | [amount] | [who] | [N/A] |
| People/Training | [amount] | [amount] | [who] | [80%] |
| **Total** | **[amount]** | **[amount]** | | |

### Cost Optimisation Strategy
- **Prompt caching**: [applicable? expected savings]
- **Model routing**: [frontier for planning, smaller for execution]
- **Token budgets**: [per agent, per session, per department]
- **Batch APIs**: [applicable for non-time-sensitive operations?]
- **Self-hosted models**: [applicable? for which use cases?]

### Chargeback Model
[How costs are allocated — per team, per workstream, central budget?]
```

### Step 7: Policy Documents

Generate templates for the following policy documents (outlines, not full documents):

1. **AI Agent Acceptable Use Policy** — What agents can and cannot do
2. **Agent Deployment Approval Process** — How new agents get approved
3. **Incident Response for Agent Failures** — What to do when an agent causes an incident
4. **Agent Retirement Process** — How to safely decommission an agent
5. **Data Handling Policy for AI Agents** — What data agents can access and process

For each, provide:
- Purpose (1 sentence)
- Key sections (bullet list)
- Approval authority
- Review cadence

### Step 8: Write Output

Write to `output/05-governance-framework.md`:

```markdown
# Governance Framework: Agentic AI Transformation
## [Organisation Name]
## Generated: [date]

## 1. Executive Summary
[Key governance principles, critical controls, compliance posture]

## 2. Agent Identity & Access Management
[From Step 2]

## 3. Human Oversight & Autonomy Levels
[From Step 3]

## 4. Audit & Observability
[From Step 4]

## 5. Compliance & Regulatory Alignment
[From Step 5]

## 6. Cost Governance
[From Step 6]

## 7. Policy Framework
[From Step 7]

## 8. Implementation Priority
[Which governance components must be in place before Phase B (Pilot)?
Which can be built during pilot?
Which are needed before Phase C (Scale)?]

## 9. Governance Roadmap
[Timeline for implementing the governance framework, aligned with the transformation roadmap]
```

---

## Anti-Rationalization

Do NOT treat governance as a "we'll add it later" item. It MUST be in place before agents go into production. The research shows 79% lack policies and 90% are over-permissioned — this is the number one failure mode.

Do NOT copy-paste generic compliance frameworks. Map each requirement to the organisation's specific regulatory environment and agent deployments.

Do NOT skip the circuit breakers. Every case study of agent failure (Kiro 13-hour outage, $3.2M fraud) could have been prevented by proper circuit breakers.

Do NOT assume costs are negligible. Unoptimised agents cost $10-$100+ per session. Budget controls are not optional.

Do NOT design for full autonomy from day one. Start at Level 0-1 and promote based on evidence. The research is clear: graduated autonomy is the only safe pattern.
