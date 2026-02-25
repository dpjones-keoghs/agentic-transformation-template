# Phase 2: Landscape Cross-Reference & Gap Analysis

> **Purpose**: Cross-reference the organisation's estate assessment against AI landscape research to identify specific opportunities, gaps, and the best-fit tools/patterns for this organisation.
> **Input**: `output/01-estate-assessment.md`, `config/research-index.md`, research files
> **Output**: `output/02-gap-analysis.md`
> **Estimated context usage**: 50-60% (largest phase — consider subagents for deep dives)

---

## Instructions

You are performing a systematic cross-reference between a specific organisation's technology estate and the broader AI agent landscape. Your goal is to match the organisation's current state, pain points, and opportunities with proven tools, patterns, and approaches from the research.

### Step 1: Load Context

Read the following files in order:
1. `output/01-estate-assessment.md` — the estate assessment from Phase 1 (REQUIRED)
2. `config/research-index.md` — index of available research files
3. `config/organisation.md` — for any additional context

If `output/01-estate-assessment.md` doesn't exist, STOP:
```
⚠️ Phase 2 cannot proceed. Run Phase 1 first to generate the estate assessment.
```

### Step 2: Load Research (Progressive Disclosure)

Load research files in priority order based on Phase 1's "Recommended Phase 2 Focus Areas":

**Always load first:**
- The master landscape report (`research/ai-agent-automation-landscape.md`)

**Then load based on estate assessment findings:**
- If development maturity is a focus → `research/ai-agents-software-development-2026.md`
- If ticketing/workflow is a focus → `research/ai-ticketing-work-management-automation.md`
- If operations/infra is a focus → `research/ai-agents-operations-automation.md`
- If the org uses Claude/Anthropic → `research/research-claude-code-ecosystem-2026.md`
- If governance is a concern → `research/ai-agent-enterprise-patterns.md`
- If multi-agent architecture is relevant → `research/research-ai-agents-2025-2026.md`
- If ecosystem/community context needed → `research/ai-agents-ecosystem-research.md`

**Do NOT load all files upfront.** Read what's needed based on the assessment focus areas. Note any research files listed in the index that don't exist — record them as research gaps.

### Step 3: Cross-Reference by Domain

For each domain assessed in Phase 1, perform a structured cross-reference:

#### 3.1 Development Workflow Opportunities

Match the organisation's development maturity against available tools and patterns:

| Current State | Opportunity | Tool/Pattern | Readiness | Expected Impact |
|--------------|-------------|-------------|-----------|----------------|
| [from Phase 1] | [what could improve] | [specific tool/pattern from research] | [Ready/Needs Foundation/Long-term] | [Low/Medium/High/Transformative] |

Consider:
- AI coding agents (Claude Code, Codex, Cursor, Copilot) — which fits the org's IDE/platform?
- PR review automation (CodeRabbit, Copilot Review, Qodo) — which fits the org's SCM platform?
- CI/CD AI integration (GitHub Agentic Workflows, headless Claude) — what's compatible?
- Test generation and coverage improvement
- Spec-driven development adoption (GSD, Superpowers, Spec Kit)
- MCP servers for the org's specific tools

#### 3.2 Operations & Infrastructure Opportunities

| Current State | Opportunity | Tool/Pattern | Readiness | Expected Impact |
|--------------|-------------|-------------|-----------|----------------|
| [from Phase 1] | [what could improve] | [specific tool/pattern from research] | [Ready/Needs Foundation/Long-term] | [Low/Medium/High/Transformative] |

Consider:
- Monitoring AI (K8sGPT, kubectl-ai, Kagent) — does the org use K8s?
- Incident response (PagerDuty SRE Agent, Rootly, Shoreline) — what's the current ITSM?
- IaC AI (Spacelift, env0) — does the org use IaC?
- Cost optimisation (Cast AI) — is cloud cost a concern?
- ChatOps integration — what's the primary chat platform?

#### 3.3 Ticketing & Work Management Opportunities

| Current State | Opportunity | Tool/Pattern | Readiness | Expected Impact |
|--------------|-------------|-------------|-----------|----------------|
| [from Phase 1] | [what could improve] | [specific tool/pattern from research] | [Ready/Needs Foundation/Long-term] | [Low/Medium/High/Transformative] |

Consider:
- Triage automation (platform-specific: Linear, Atlassian Rovo, Zendesk AI)
- MCP servers (Azure DevOps MCP, Atlassian MCP, Linear MCP) — match to org's platform
- Auto-standup generation from Git/tickets/calendar
- Sprint planning AI assistance
- Ticket-to-PR automation (SWE-agent, Sweep, GitHub Copilot Agent)

#### 3.4 Communication & Knowledge Opportunities

| Current State | Opportunity | Tool/Pattern | Readiness | Expected Impact |
|--------------|-------------|-------------|-----------|----------------|
| [from Phase 1] | [what could improve] | [specific tool/pattern from research] | [Ready/Needs Foundation/Long-term] | [Low/Medium/High/Transformative] |

Consider:
- Email triage (Copilot for Outlook, Lindy, n8n)
- Meeting summarisation (Copilot for Teams, Otter, Fireflies)
- Knowledge base agents (Glean, eesel AI, Atlassian Intelligence, custom RAG)
- ChatOps agents (Slack Agentforce, Teams Channel Agents)

#### 3.5 Security & Governance Alignment

| Current State | Requirement | Approach | Gap Size | Priority |
|--------------|-------------|----------|----------|----------|
| [from Phase 1] | [what's needed for safe agent adoption] | [pattern from research] | [Small/Medium/Large] | [Critical/High/Medium/Low] |

Consider:
- Agent identity management (NHI approach, Entra Agent Identity)
- Least-privilege patterns and short-lived credentials
- Sandboxing approaches (MicroVMs, gVisor, hardened containers)
- OWASP Top 10 for Agentic Applications alignment
- Regulatory requirements (EU AI Act, ISO 42001, SOC 2)
- Audit and observability (OpenTelemetry, CrewAI OTel)

### Step 4: Platform Compatibility Matrix

Produce a compatibility matrix showing which tools and patterns are compatible with the org's existing stack:

| Tool/Pattern | Requires | Org Has | Compatible | Notes |
|-------------|----------|---------|-----------|-------|
| [e.g., Azure DevOps MCP] | [Azure DevOps] | [Yes/No] | [✅/❌/⚠️] | [any caveats] |

### Step 5: Prioritised Opportunity Ranking

Rank all identified opportunities by a composite score:

**Scoring criteria:**
- **Impact** (1-5): How much value does this deliver?
- **Feasibility** (1-5): How ready is the org to adopt this?
- **Risk** (1-5, inverted): How risky is adoption? (5 = low risk)
- **Speed** (1-5): How quickly can value be realised?

| Rank | Opportunity | Impact | Feasibility | Risk | Speed | Composite | Category |
|------|------------|--------|-------------|------|-------|-----------|----------|
| 1 | [highest scoring] | ? | ? | ? | ? | ? | Quick Win/Medium/Strategic |

### Step 6: Identify Research Gaps

List areas where:
- The landscape research doesn't cover the org's specific tools/platform
- New research is needed (e.g., vendor-specific capabilities, pricing, competitor analysis)
- The org's industry has specific requirements not covered in general research
- Technology has moved on since the research was compiled

### Step 7: Write Output

Write the complete analysis to `output/02-gap-analysis.md` using this structure:

```markdown
# Gap Analysis: [Organisation Name]
## Generated: [date]
## Research baseline: [date of landscape research]

## Executive Summary
[3-5 sentences: key findings, top opportunities, critical gaps, recommended focus]

## 1. Development Workflow Opportunities
[Section 3.1 table and narrative]

## 2. Operations & Infrastructure Opportunities
[Section 3.2 table and narrative]

## 3. Ticketing & Work Management Opportunities
[Section 3.3 table and narrative]

## 4. Communication & Knowledge Opportunities
[Section 3.4 table and narrative]

## 5. Security & Governance Alignment
[Section 3.5 table and narrative]

## 6. Platform Compatibility Matrix
[Section 4 matrix]

## 7. Prioritised Opportunity Ranking
[Section 5 ranked table]

## 8. Research Gaps
[Section 6 findings]

## 9. Recommended Workstreams for Phase 3
[Based on the analysis, recommend 3-7 distinct workstreams that Phase 3 should design into the strategic blueprint. Each workstream should group related opportunities.]
```

---

## Anti-Rationalization

Do NOT recommend tools that are incompatible with the organisation's platform. If they use Azure DevOps, don't recommend GitHub-only tools without noting the mismatch.

Do NOT inflate impact scores because a tool is popular. Match recommendations to the org's ACTUAL pain points from Phase 1.

Do NOT skip the compatibility matrix. Tool recommendations without compatibility checking are useless.

Do NOT assume the organisation should adopt everything. Recommend the 20% of changes that deliver 80% of value. Less is more.
