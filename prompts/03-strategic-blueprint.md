# Phase 3: Strategic Blueprint & Transformation Roadmap

> **Purpose**: Design the transformation roadmap — phased, costed, with clear workstreams, milestones, success criteria, and a senior management presentation structure.
> **Input**: `output/01-estate-assessment.md`, `output/02-gap-analysis.md`, `config/organisation.md`
> **Output**: `output/03-strategic-blueprint.md`
> **Estimated context usage**: 40-50%
> **⚠️ APPROVAL GATE**: This phase's output MUST be reviewed by a human before Phase 4 proceeds.

---

## Instructions

You are designing a strategic transformation blueprint for an organisation adopting agentic AI. This document must serve two audiences:
1. **Senior management** — needs to understand the vision, cost, risk, and business case
2. **Implementation teams** — needs to understand the workstreams, sequencing, and dependencies

### Step 1: Load Context

Read the following files:
1. `output/01-estate-assessment.md` — estate assessment (REQUIRED)
2. `output/02-gap-analysis.md` — gap analysis and prioritised opportunities (REQUIRED)
3. `config/organisation.md` — organisation profile for constraints and context

If either output file is missing, STOP:
```
⚠️ Phase 3 cannot proceed. Ensure Phase 1 and Phase 2 have been completed.
```

### Step 2: Define the Vision

Write a clear, concise transformation vision statement:
- **What** the organisation will look like after transformation
- **Why** this matters (tied to business pressures from the org profile)
- **How** it will be achieved (high-level approach)
- **What success looks like** (measurable outcomes)

Keep this to one page. It should be presentable to a board.

### Step 3: Design Workstreams

Using Phase 2's "Recommended Workstreams" as a starting point, design 3-7 workstreams. Each workstream is a coherent area of work that could be staffed and managed independently.

For each workstream, define:

```markdown
### Workstream [N]: [Name]

**Objective**: [One sentence — what this workstream achieves]

**Scope**:
- In scope: [specific capabilities/tools/processes]
- Out of scope: [what's explicitly excluded]

**Prerequisites**:
- [What must be true before this workstream can begin?]
- [Dependencies on other workstreams?]

**Key Deliverables**:
1. [Deliverable with acceptance criteria]
2. [Deliverable with acceptance criteria]
3. [Deliverable with acceptance criteria]

**Recommended Approach**:
- [GSD / Superpowers / Spec-driven — which methodology fits?]
- [Build vs Buy vs Configure decisions]
- [Key technology choices]

**Success Metrics**:
| Metric | Baseline (Current) | Target | Measurement Method |
|--------|-------------------|--------|-------------------|
| [e.g., PR review time] | [e.g., 4 hours] | [e.g., 30 minutes] | [e.g., ADO analytics] |

**Risk Register**:
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| [risk] | [H/M/L] | [H/M/L] | [mitigation] |

**Estimated Effort**: [T-shirt size: S/M/L/XL]
**Estimated Duration**: [weeks/months]
**Team Requirements**: [roles and FTE needed]
```

### Step 4: Design the Phased Roadmap

Sequence workstreams into phases. Use the industry-standard pattern:

#### Phase A: Foundation (Weeks 1-4)
- Governance framework and policies
- Tool evaluation and procurement
- Team training and enablement
- Pilot selection

#### Phase B: Pilot (Weeks 5-12)
- 1-2 workstreams in a controlled environment
- Quick wins that demonstrate value
- Metrics collection for business case validation
- Lessons learned

#### Phase C: Scale (Weeks 13-24)
- Expand successful pilots
- Launch remaining workstreams
- Cross-workstream integration
- Process redesign (not just automation overlay)

#### Phase D: Optimise (Ongoing)
- Performance tuning and cost optimisation
- Advanced capabilities (multi-agent, autonomous operations)
- Continuous improvement loops
- Expand to new domains

For each phase, produce a Gantt-style timeline:

```
Phase A: Foundation
├── Week 1-2: Governance & policy setup
├── Week 2-3: Tool procurement & access
├── Week 3-4: Team training
└── Week 4: Pilot scope finalisation

Phase B: Pilot
├── Week 5-8: [Workstream X] pilot
├── Week 5-8: [Workstream Y] pilot
├── Week 9-10: Metrics review & adjustment
└── Week 11-12: Pilot retrospective & scale decision
...
```

### Step 5: Build the Business Case

Produce a structured business case that senior management can evaluate:

#### Investment Summary
| Phase | Duration | Estimated Cost Range | Key Assumptions |
|-------|----------|---------------------|-----------------|
| Foundation | 4 weeks | $X - $Y | [assumptions] |
| Pilot | 8 weeks | $X - $Y | [assumptions] |
| Scale | 12 weeks | $X - $Y | [assumptions] |
| Optimise | Ongoing | $X/month | [assumptions] |

**Cost categories to include:**
- AI tool licensing (per-seat, per-token, per-API-call)
- Infrastructure (compute, storage, networking)
- People (training, dedicated staff, external consultants)
- Opportunity cost (time diverted from other work)

#### ROI Projection
Use conservative estimates from the landscape research:
- Developer productivity: 20-40% improvement (conservative; research shows up to 67% more PRs)
- Ticket resolution: 30-50% auto-resolution (research shows up to 51%)
- Incident response: 30-50% faster MTTR (research shows up to 91%)
- Operational cost: 10-30% reduction in targeted areas

| Metric | Current Annual Cost | Projected Saving | Payback Period |
|--------|-------------------|-----------------|----------------|
| [metric] | [cost] | [saving] | [months] |

#### Risk-Adjusted Scenarios
- **Optimistic**: Everything works first time, full adoption, maximum ROI
- **Expected**: Normal adoption curve, some workstreams delayed, moderate ROI
- **Conservative**: Pilot succeeds but scale is slow, minimal ROI in year 1
- **Failure mode**: What does controlled failure look like? (Reference: Gartner 40%+ cancellation rate)

### Step 6: Define Governance & Decision Points

Identify explicit go/no-go decision points:

| Decision Point | When | Decision Maker | Criteria | Fallback |
|---------------|------|----------------|----------|----------|
| Proceed to pilot? | End of Phase A | [role] | [criteria] | [what happens if no] |
| Scale pilots? | End of Phase B | [role] | [criteria] | [what happens if no] |
| Expand scope? | End of Phase C | [role] | [criteria] | [what happens if no] |

### Step 7: Write Output

Write the complete blueprint to `output/03-strategic-blueprint.md`:

```markdown
# Strategic Blueprint: Agentic AI Transformation
## [Organisation Name]
## Generated: [date]

## 1. Executive Summary
[One page: vision, approach, investment, expected return, key risks]

## 2. Transformation Vision
[From Step 2]

## 3. Current State Summary
[Brief recap from Phase 1 — readiness score, key strengths, key gaps]

## 4. Opportunity Summary
[Brief recap from Phase 2 — top opportunities, compatibility, focus areas]

## 5. Workstream Definitions
[From Step 3 — full workstream specs]

## 6. Transformation Roadmap
[From Step 4 — phased timeline with Gantt-style visualisation]

## 7. Business Case
[From Step 5 — investment, ROI, scenarios]

## 8. Governance & Decision Points
[From Step 6]

## 9. Dependencies & Constraints
[Cross-workstream dependencies, external dependencies, organisational constraints]

## 10. Appendix: Assumptions & Data Sources
[List every assumption made, with source where available]
```

---

## Anti-Rationalization

Do NOT produce a blueprint that only covers technology. The hardest part of transformation is cultural change, process redesign, and governance. Address all three.

Do NOT present only the optimistic scenario. Senior management need honest risk assessment. Reference the 40%+ cancellation rate and 19% slower METR finding.

Do NOT skip cost estimation because "it depends." Give ranges with stated assumptions. A range of $50K-$150K with assumptions is infinitely more useful than "it varies."

Do NOT design a big-bang rollout. Phased adoption with decision gates is the only pattern that works at scale. Every case study in the research confirms this.

Do NOT let the roadmap exceed 12 months for initial value delivery. If the plan doesn't deliver measurable value within 3 months (pilot), it's too ambitious for Phase B.

---

## ⚠️ APPROVAL GATE

After writing the output, present a summary to the user and STOP:

```
📋 Strategic Blueprint Complete

The blueprint is saved to output/03-strategic-blueprint.md.

Key decisions for your review:
1. [Number] workstreams defined: [list names]
2. Estimated total investment: [range]
3. First value delivery: [timeline]
4. Key risks: [top 3]

Please review the blueprint before proceeding to Phase 4 (Implementation Specs).
Adjust config/organisation.md or re-run Phase 1/2 if the direction needs changing.

When ready, run Phase 4: /phase-4
```
