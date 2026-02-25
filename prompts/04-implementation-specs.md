# Phase 4: Implementation Specifications per Workstream

> **Purpose**: Produce spec-driven implementation plans for each workstream defined in the strategic blueprint. Each spec is a Claude-executable instruction set that a fresh session can pick up and build from.
> **Input**: `output/03-strategic-blueprint.md`, `output/02-gap-analysis.md`, `config/organisation.md`
> **Output**: `output/04-implementation-specs/{workstream-name}.md` (one per workstream)
> **Estimated context usage**: 40-50% per workstream (use subagents for parallel workstreams)

---

## Instructions

You are producing detailed implementation specifications for each workstream in the transformation blueprint. Each spec follows the GSD/Superpowers methodology: it is an executable document that a Claude session can read and implement directly.

### Step 1: Load Context

Read the following files:
1. `output/03-strategic-blueprint.md` — the approved strategic blueprint (REQUIRED)
2. `output/02-gap-analysis.md` — gap analysis for tool/pattern details
3. `config/organisation.md` — organisation context

If the strategic blueprint doesn't exist, STOP:
```
⚠️ Phase 4 cannot proceed. Run Phase 3 first and get approval on the strategic blueprint.
```

### Step 2: Extract Workstreams

From the strategic blueprint, extract:
- All defined workstreams (names, objectives, scope, deliverables)
- The phased roadmap (which workstreams start when)
- Cross-workstream dependencies

### Step 3: Generate Spec for Each Workstream

For each workstream, create a file at `output/04-implementation-specs/{workstream-name}.md` using the structure below. Each spec must be self-contained — a new Claude session should be able to read ONLY this spec plus the organisation profile and begin working.

#### Spec Template

```markdown
# Implementation Spec: [Workstream Name]
## Part of: Agentic AI Transformation — [Organisation Name]
## Phase: [A/B/C/D from roadmap]
## Status: Draft — Pending Review

---

## 1. Objective
[Single paragraph: what this workstream achieves and why it matters]

## 2. Scope
### In Scope
- [Specific capability 1]
- [Specific capability 2]
- [Specific capability 3]

### Out of Scope
- [Explicitly excluded item 1]
- [Explicitly excluded item 2]

### Dependencies
- **Requires before start**: [list prerequisites]
- **Depends on workstream**: [list cross-dependencies]
- **Enables workstream**: [what this unblocks]

## 3. Target Architecture

### Current State
[Describe how things work today — processes, tools, manual steps]

### Future State
[Describe how things will work after implementation — new processes, tools, automation]

### Architecture Diagram (Text)
[ASCII/text representation of the key components and their interactions]

## 4. Technical Design

### Components
| Component | Purpose | Technology | Build/Buy/Configure |
|-----------|---------|-----------|-------------------|
| [component] | [purpose] | [specific tool] | [decision] |

### Integration Points
| System A | System B | Method | Direction | Data |
|----------|----------|--------|-----------|------|
| [system] | [system] | [MCP/API/webhook/etc] | [uni/bi] | [what flows] |

### Configuration Requirements
[Specific configuration needed in existing systems — e.g., MCP server setup, API keys, permissions]

### Data Flow
[Step-by-step: how data moves through the system from trigger to outcome]

## 5. Implementation Plan

### Methodology
[GSD / Superpowers / Spec-driven — which applies and why]

### Phase Breakdown

#### Phase 1: Foundation [Week X-Y]
| Task | Description | Verification | Owner |
|------|-------------|-------------|-------|
| [task] | [what to do] | [how to verify it's done] | [role] |

#### Phase 2: Core Implementation [Week X-Y]
| Task | Description | Verification | Owner |
|------|-------------|-------------|-------|
| [task] | [what to do] | [how to verify it's done] | [role] |

#### Phase 3: Integration & Testing [Week X-Y]
| Task | Description | Verification | Owner |
|------|-------------|-------------|-------|
| [task] | [what to do] | [how to verify it's done] | [role] |

#### Phase 4: Rollout [Week X-Y]
| Task | Description | Verification | Owner |
|------|-------------|-------------|-------|
| [task] | [what to do] | [how to verify it's done] | [role] |

### GSD-Style Atomic Tasks

For the core implementation phase, break down into GSD-compatible atomic tasks. Each task should consume <50% of a fresh Claude context window:

<task type="[auto|human|review]" id="[workstream]-[number]">
  <name>[Task name]</name>
  <depends>[task IDs this depends on, or "none"]</depends>
  <files>[files/systems affected]</files>
  <action>
    [Precise, unambiguous instructions for what to do.
     Include specific tool names, configuration values, and commands.
     A fresh Claude session should be able to execute this without additional context.]
  </action>
  <verify>
    [Exact steps to verify the task is complete.
     Include expected outputs, test commands, and success criteria.]
  </verify>
  <done>[Clear definition of done — what's true when this task is complete]</done>
  <rollback>[How to undo this if it fails]</rollback>
</task>

## 6. Security & Governance

### Permissions Required
| System | Permission | Justification | Duration |
|--------|-----------|--------------|----------|
| [system] | [permission] | [why needed] | [permanent/temporary] |

### Agent Identity Design
- **Agent name**: [what the agent identity will be called]
- **Credential type**: [service principal, managed identity, PAT, etc.]
- **Scope**: [least-privilege description]
- **Rotation policy**: [how often credentials rotate]

### Audit Requirements
- [What must be logged]
- [Where logs are stored]
- [Retention period]

### Risk Mitigations
| Risk | Mitigation | Monitoring |
|------|-----------|-----------|
| [risk from blueprint] | [specific mitigation] | [how you'll detect problems] |

## 7. Success Metrics

| Metric | Baseline | Target | Measurement | Frequency |
|--------|----------|--------|------------|-----------|
| [metric] | [current] | [target] | [how measured] | [daily/weekly/monthly] |

### Pilot Success Criteria
[What must be true for the pilot to be considered successful?]
- [ ] [criterion 1]
- [ ] [criterion 2]
- [ ] [criterion 3]

### Scale Decision Criteria
[What must be true before scaling beyond pilot?]
- [ ] [criterion 1]
- [ ] [criterion 2]

## 8. Cost Estimate

| Item | Unit Cost | Quantity | Monthly Cost | Annual Cost |
|------|----------|---------|-------------|-------------|
| [license/tool] | [cost] | [units] | [monthly] | [annual] |
| [infrastructure] | [cost] | [units] | [monthly] | [annual] |
| [people time] | [cost/hour] | [hours] | [monthly] | [annual] |
| **Total** | | | **[monthly]** | **[annual]** |

## 9. Claude Session Prompt

> The following is the prompt to give a fresh Claude session to begin implementing this workstream.
> Copy everything below the line into a new session.

---

You are implementing the [Workstream Name] workstream of an agentic AI transformation.

Read the following files to understand your context:
1. `output/04-implementation-specs/[workstream-name].md` — this spec (your primary instructions)
2. `config/organisation.md` — organisation details

Your task: Execute the implementation plan starting from Phase 1. For each task:
1. Read the task specification
2. Execute the action
3. Run the verification
4. Confirm the done criteria
5. Move to the next task

If a task fails verification, diagnose the issue and fix it before proceeding. If you cannot resolve it, document the blocker and move to the next independent task.

Track your progress in `output/04-implementation-specs/[workstream-name]-progress.md`.
```

### Step 4: Cross-Workstream Integration Spec

In addition to individual workstream specs, produce an integration specification:

```markdown
# Cross-Workstream Integration Spec

## Shared Components
[Components used by multiple workstreams — e.g., MCP server infrastructure, agent identity framework]

## Integration Points
[Where workstreams connect — e.g., "the PR review agent triggers the ticket update agent"]

## Sequencing Constraints
[Which workstreams must complete before others can begin]

## Shared Infrastructure
[Common infrastructure needed across workstreams — e.g., monitoring, logging, secret management]
```

Write this to `output/04-implementation-specs/_integration.md`.

### Step 5: Summary

After generating all specs, produce a summary at `output/04-implementation-specs/_index.md`:

```markdown
# Implementation Specs Index

| Workstream | File | Phase | Status | Dependencies |
|-----------|------|-------|--------|-------------|
| [name] | [filename] | [phase] | Draft | [deps] |

## Total Atomic Tasks: [count]
## Estimated Total Duration: [weeks]
## Critical Path: [workstream sequence]
```

---

## Anti-Rationalization

Do NOT write vague tasks like "set up the integration." Every task must have specific tool names, configuration values, and verification steps. If you don't know the specific configuration, say so explicitly — don't fake it.

Do NOT skip the rollback plan for any task. Every change must be reversible. If a change is irreversible, it must be flagged as such with additional approval requirements.

Do NOT produce specs that require reading other specs to understand. Each workstream spec must be self-contained. Duplicate context where needed rather than creating cross-references that break in fresh sessions.

Do NOT omit cost estimates because they're uncertain. Use ranges with assumptions. "$0-$500/month depending on token usage with X assumptions" is better than nothing.

Do NOT write the Claude Session Prompt (Section 9) as a summary. It must be a complete, executable prompt that a fresh session can run without having read anything else first.
