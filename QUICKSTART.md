# Quickstart: Agentic Transformation Planner

## Prerequisites

1. **Claude Code** installed and working
2. **AI landscape research** completed (the `research/` directory with your findings)
3. **Knowledge of your target organisation** (technology stack, processes, team structure)

## Setup (5 minutes)

### 1. Copy your research files

Copy or symlink your AI landscape research files into the `research/` directory:

```bash
# Option A: Copy files
cp /path/to/your/research/*.md research/

# Option B: Symlink the directory
ln -s /path/to/your/research research
```

### 2. Update the research index

Edit `config/research-index.md` to point to your actual research file names and paths.

### 3. Fill in the organisation profile

Edit `config/organisation.md` with your target organisation's details. The more complete this is, the better the output. At minimum, fill in:
- Technology stack (source control, cloud, ticketing)
- Team size and structure
- Regulatory environment
- Known pain points

### 4. Check readiness

```
/assess-readiness
```

This verifies your configuration and research files are in place.

## Running the Transformation (5 sessions)

Each phase runs in a **fresh Claude session** to prevent context degradation.

### Session 1: Estate Discovery
```
/phase-1
```
**Time**: ~10-15 minutes
**Produces**: `output/01-estate-assessment.md`
**Review**: Skim the assessment. Correct any misunderstandings about your estate.

### Session 2: Landscape Cross-Reference
```
/phase-2
```
**Time**: ~15-20 minutes
**Produces**: `output/02-gap-analysis.md`
**Review**: Check that tool recommendations match your platform. Flag any incompatibilities.

### Session 3: Strategic Blueprint
```
/phase-3
```
**Time**: ~15-20 minutes
**Produces**: `output/03-strategic-blueprint.md`
**Review**: **This is the critical approval gate.** Review workstreams, phasing, business case, and risks. Adjust and re-run if needed.

### Session 4: Implementation Specs
```
/phase-4
```
**Time**: ~20-30 minutes (generates one spec per workstream)
**Produces**: `output/04-implementation-specs/*.md`
**Review**: Each spec includes a "Claude Session Prompt" (Section 9) that you can copy into a new session to begin implementation.

### Session 5: Governance Framework
```
/phase-5
```
**Time**: ~15-20 minutes
**Produces**: `output/05-governance-framework.md`
**Review**: Ensure governance aligns with your compliance requirements. Share with security team.

## What You Get

After all 5 phases, you have:

1. **Estate Assessment** — honest evaluation of current state and readiness
2. **Gap Analysis** — prioritised opportunities matched to your specific stack
3. **Strategic Blueprint** — board-ready transformation plan with business case
4. **Implementation Specs** — executable plans per workstream with atomic tasks
5. **Governance Framework** — security, compliance, and cost controls

Each implementation spec (Phase 4) contains a ready-to-use Claude prompt that starts the actual build work.

## Customising the Template

### Adding new phases
Create a new prompt file in `prompts/` and a matching skill in `.claude/skills/`.

### Adjusting the methodology
Each prompt file contains anti-rationalization blocks at the bottom. Edit these to change enforcement behaviour.

### Reusing for a different organisation
1. Clear the `output/` directory
2. Edit `config/organisation.md` for the new org
3. Re-run all phases

The prompts and research stay the same — only the org profile changes.

## Framework References

This template synthesises:
- **GSD** (8,500+ stars) — Fresh context per task, spec-driven development, atomic plans
- **Superpowers** (55,000+ stars) — Anti-rationalization, TDD for skills, progressive disclosure
- **Spec-Driven Development** — Specifications as source of truth, human approval gates
- **Industry research** — OWASP, Deloitte Silicon Workforce, METR RCT, enterprise patterns
