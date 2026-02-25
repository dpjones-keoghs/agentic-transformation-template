---
name: assess-readiness
description: Quick readiness check - evaluates whether the template is properly configured and which phases have been completed. Use before starting any phase to verify prerequisites.
user-invocable: true
---

# Readiness Assessment

Check the state of the agentic transformation template and report status.

## Steps

1. **Check configuration**:
   - Read `config/organisation.md` — is it filled in or still template placeholders?
   - Read `config/research-index.md` — do the referenced research files exist?

2. **Check phase outputs**:
   - Does `output/01-estate-assessment.md` exist? → Phase 1 complete
   - Does `output/02-gap-analysis.md` exist? → Phase 2 complete
   - Does `output/03-strategic-blueprint.md` exist? → Phase 3 complete
   - Does `output/04-implementation-specs/_index.md` exist? → Phase 4 complete
   - Does `output/05-governance-framework.md` exist? → Phase 5 complete

3. **Check research files**:
   - For each file listed in `config/research-index.md`, check if it exists
   - Report which research files are available and which are missing

4. **Report status**:

```
📊 Agentic Transformation Template — Status

Configuration:
  Organisation profile: [✅ Configured / ⚠️ Template only / ❌ Missing]
  Research index: [✅ Configured / ❌ Missing]
  Research files: [X of Y available]

Phase Status:
  Phase 1 (Estate Discovery):      [✅ Complete / ⏳ Not started]
  Phase 2 (Landscape Cross-Ref):   [✅ Complete / ⏳ Not started]
  Phase 3 (Strategic Blueprint):   [✅ Complete / ⏳ Not started]
  Phase 4 (Implementation Specs):  [✅ Complete / ⏳ Not started]
  Phase 5 (Governance Framework):  [✅ Complete / ⏳ Not started]

Next Step: [what to do next based on current state]
```
