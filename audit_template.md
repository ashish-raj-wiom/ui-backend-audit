# {{FLOW_NAME}} — UI ↔ Backend Audit

**Date:** {{TODAY_ABSOLUTE}}
**Scope:** {{SCOPE_START}} → {{SCOPE_END}}
**Source of truth:** App UI surface — how the app looks and behaves when the user uses it.
**Repos:**
- Frontend: `{{APP_REPO}}` ({{APP_BRANCH}})
- Backend: `{{BACKEND_REPO}}` ({{BACKEND_BRANCH}}) — {{BACKEND_SERVICES}}

---

## TL;DR

{{ONE_PARAGRAPH_DIAGNOSIS}}

**Breakage-point count:** {{TOTAL}} distinct issues.
| Severity | Count | Meaning |
|---|---|---|
| BLOCKER | {{BLOCKER_COUNT}} | User cannot complete the step |
| HIGH | {{HIGH_COUNT}} | User sees wrong/misleading data or state |
| MED | {{MED_COUNT}} | Missing feedback / freshness / error handling |
| LOW | {{LOW_COUNT}} | Observability / polish |

**Biggest single issue:** {{HEADLINE_ISSUE}}

**Recommendation:** Fix in {{TIER_COUNT}} layers, in this order — {{TIER_SUMMARY_LINE}}.

---

## UI Surface Inventory

### Screens / components in scope

| # | Surface | File | Visible when |
|---|---|---|---|
<!-- INJECT: UI_SCREENS_TABLE_ROWS -->

### CTAs / user actions in scope

| # | CTA / Action | Trigger | Expected backend call |
|---|---|---|---|
<!-- INJECT: UI_ACTIONS_TABLE_ROWS -->

---

## Part 1 — {{STATE_MACHINE_SECTION_TITLE}}

<!-- Include this section ONLY if app state enum and backend state names diverge.
     Otherwise remove "Part 1" and renumber. -->

{{STATE_MACHINE_DIVERGENCE_TABLE_OR_DELETED}}

**Effect:** {{STATE_MACHINE_EFFECT_NARRATIVE}}

Logged as {{STATE_MACHINE_BREAKAGE_IDS}} below.

---

## Part 2 — Breakage Points

Columns: **ID · Moment · Kind (R/W/S) · Stage · What app expects · What exists · Fix site · Proposed code change · Severity**

### Section A — State machine & data model

<!-- INJECT: SECTION_A_ROWS -->

### Section B — READ (feed load, drilldown, refresh)

<!-- INJECT: SECTION_B_ROWS -->

### Section C — WRITE (per CTA)

<!-- INJECT: SECTION_C_ROWS -->

### Section D — SYNC (push / poll / refresh / ack)

<!-- INJECT: SECTION_D_ROWS -->

### Section E — Observability / cross-cutting

<!-- INJECT: SECTION_E_ROWS -->

---

## Part 3 — Fix Priority (suggested order)

**Tier 1 — {{TIER_1_NAME}}:**
<!-- INJECT: TIER_1_IDS -->

Outcome: {{TIER_1_OUTCOME}}

**Tier 2 — {{TIER_2_NAME}}:**
<!-- INJECT: TIER_2_IDS -->

Outcome: {{TIER_2_OUTCOME}}

**Tier 3 — {{TIER_3_NAME}}:**
<!-- INJECT: TIER_3_IDS -->

Outcome: {{TIER_3_OUTCOME}}

**Tier 4 — {{TIER_4_NAME}}:**
<!-- INJECT: TIER_4_IDS -->

Outcome: {{TIER_4_OUTCOME}}

---

## Part 4 — Surprising findings worth naming

<!-- INJECT: SURPRISING_FINDINGS_LIST -->

Typical examples to look for:
- Spec doc (SC / PRD) disagrees with backend implementation
- An entire step / state missing from app UX
- One shared function handling multiple distinct actions (time bomb)
- Mock and real implementations mixed in same class / module

---

## Appendix A — File reference

### App files to modify
<!-- INJECT: APP_FILES_LIST -->

### Backend files to modify
<!-- INJECT: BACKEND_FILES_LIST -->

---

## Appendix B — Severity rubric

- **BLOCKER** — user cannot complete the step. Feed doesn't load, or the only available CTA does nothing.
- **HIGH** — user sees wrong/misleading state, or a feature is invisible when it should be visible.
- **MED** — feature works minimally but lacks freshness / feedback / error handling.
- **LOW** — observability, polish, edge cases.

---

## Appendix C — Audit methodology

Produced by `ui-backend-audit` skill. Methodology:

1. **Enumerate UI surface** — every screen, every CTA, every data-dependent render.
2. **Per UI moment, classify R / W / S** (Read / Write / Sync).
3. **Walk the failure tree** (stages 1.1–1.5 / 2.1–2.6 / 3.1–3.4).
4. **For each gap, record**: expected (from UI truth), actual (from code), fix site, proposed change.
5. **Score severity** using the rubric above.
6. **Tiered fix plan** + interactive HTML viz at `{{HTML_OUTPUT_PATH}}`.

---

<!-- Breakage row template — one per gap. Use Markdown table rows under the appropriate Section. -->
<!--
| **B<n>** | {{MOMENT}} | R/W/S | {{STAGE}} | {{EXPECTED_FROM_UI}} | {{ACTUAL_IN_CODE_WITH_PATH}} | {{FIX_SITE}} | {{PROPOSED_FIX_WITH_FILES}} | {{SEVERITY}} |
-->
