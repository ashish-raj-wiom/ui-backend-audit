---
name: ui-backend-audit
description: >
  Use this skill when the user asks to audit a module/flow for UI↔backend breakages,
  find where a CTA or screen is silently failing, or map every way a feature can break
  between app and backend. Trigger on: "audit the X flow", "find UI backend gaps in X",
  "why doesn't X CTA work", "run ui-backend audit", "map breakages in X module",
  "where does X flow break". Works for any frontend↔backend pair but tuned for
  Android (Retrofit/Hilt/Compose) × Spring (WebFlux/WebClient) stacks. Produces a
  markdown audit + HTML visualization listing every breakage point, its severity, and
  the proposed code change site. This skill does NOT apply fixes — fixes happen only
  after the user explicitly approves each row or tier.
---

# UI ↔ Backend Audit

This skill systematically identifies every way a UI flow can fail to talk to its backend
correctly, produces a structured audit doc + interactive HTML visualization, and presents
a tiered fix roadmap. It stops there. Fixes happen only on explicit user approval.

---

## Operating principles

1. **App UI is the source of truth.** "How the app looks when the user uses it" is the
   spec. Backend must match. Mocks and stubs on either side are defects, not reference.
   Spec docs (SC, PRD, visual spec) are reference only.

2. **Internal app plumbing is fair game to fix.** A mocked `ViewModel.onClick` is NOT a UI
   change — fixing it makes the existing UI actually work. The invisible layers (VM →
   Repository → Retrofit → DI) are not "the UI surface."

3. **Never fix without explicit per-row or per-tier approval.** Produce the audit, then
   wait. "Looks good" is review-only, not approval to edit.

4. **Be concrete.** Every row names exact file paths. Every fix proposal names files to
   edit and a one-paragraph description of the edit. This enables per-row approval and
   clean PRs.

5. **"App has a CTA but nothing at all" is a real failure mode.** Don't assume the app is
   real. Check VM methods for `delay()` + hardcoded success. Check for `Mock*` bindings
   in DI. Check if Retrofit services for the module exist.

6. **Unknown state → "needs product decision."** Don't invent fixes for ambiguous gaps
   (e.g., a field the app shows but no system has). Flag and stop.

7. **Convert relative dates to absolute** using today's date from context.

---

## Phase 0 — Intake

**Mandatory.** Ask for these three inputs in a single message. Do NOT start any code
exploration until all three are answered:

1. **Frontend / app repo** — local path OR GitHub URL (e.g., `C:/Users/ashis/my-app/`
   or `https://github.com/org/my-app`). If URL, clone to a fresh folder before
   proceeding.
2. **Backend repo(s)** — local path OR GitHub URL for the gateway + any downstream
   services. Comma-sep if multiple. Ask which branch if not on default (e.g. `qa`).
3. **Workflow / module to audit** — two parts:
   - **Name** (e.g., `pre-installation`, `wallet recharge`, `assurance strip`) — used as
     filename stub.
   - **Scope start + end** — which user action/state kicks off the flow and which one
     ends it. Without explicit boundaries, the audit has no stop condition.

After the three answers, confirm:

4. **Output directory** — default `<app-repo-parent>/audit/`. Create if missing.

Propose defaults for #4 but always require explicit answers for #1, #2, #3. Confirm the
full intake back to the user before Phase 1.

### If repo URLs were provided (not paths)

Clone fresh into a dedicated working folder so later sessions are reproducible:

```bash
mkdir -p ~/<flow>_audit_workspace && cd ~/<flow>_audit_workspace
git clone [-b <branch>] <frontend_url>
git clone [-b <branch>] <backend_url>
```

Then use those cloned paths for the rest of the audit. Tell the user where things were
cloned so they can inspect.

---

## Phase 1 — Map UI surface

Enumerate every UI moment in scope. Classify each as **READ / WRITE / SYNC**:

- **READ** — screen loads data (cold start, tab switch, pull-to-refresh, navigation)
- **WRITE** — user action changes server state (CTA tap, form submit, upload)
- **SYNC** — state changed elsewhere; app should learn (push, poll, resume)

Produce a table with columns: `# | Surface/CTA | Kind | Trigger | Expected backend call`.

Mine these sources:
- **App**: `feature/<module>/`, `core/model/`, `core/data/repository/`, `core/network/`
- **Backend**: controllers, facades, DTOs (req + resp), upstream clients
- **Spec docs** (SC, PRD, visual spec): reference only — not truth

**Confirm the UI surface table with the user** before Phase 2. User may add moments you
missed (e.g. passive states, error states, empty states).

---

## Phase 2 — Walk failure tree

Load `failure_tree.md`. For every UI moment in the Phase 1 table:

- READ moment → walk stages 1.1–1.5
- WRITE moment → walk stages 2.1–2.6
- SYNC moment → walk stages 3.1–3.4

When a gap exists at any stage, record a **breakage row**:

| Field | Content |
|---|---|
| `id` | `B<n>` sequential |
| `moment` | Screen/CTA name from Phase 1 table |
| `kind` | R / W / S |
| `stage` | `1.2`, `2.5`, etc — which stage broke |
| `expected` | What app UI implies should happen |
| `actual` | What code does today (with file path + line number) |
| `fix_site` | `app` / `gateway` / `<downstream>` / `both` / `infra` |
| `proposed_fix` | File path(s) + one-paragraph edit description |
| `severity` | BLOCKER / HIGH / MED / LOW |

### Severity rubric

- **BLOCKER** — user cannot complete the step
- **HIGH** — wrong/misleading state shown, or feature missing that should be visible
- **MED** — works minimally; lacks freshness / feedback / error handling
- **LOW** — observability, polish, edge cases

### Code smells to watch for

Not exhaustive — use judgement. When you see these, interrogate the surrounding code.

- `delay(...)` followed by hardcoded success → mocked VM (stage 1.2 / 2.1)
- `Mock*Repository` bound in Hilt/DI → production shipping mock
- Missing Retrofit / API service for the module → no wiring (stage 1.2 / 2.2)
- `val <x> = false` hardcoded in VM logic → stubbed logic
- App enum values that don't match backend state names → state-machine divergence
- Identifier drift (`id` vs `entityId` vs `candidateId`) → stage 1.3 / 2.2
- Background poll commented out → stage 3.1
- `initialLoadDone` or one-shot guard on refresh → stage 3.1
- Optimistic morph with hardcoded-false rejection branch → stage 2.5
- Pre-formatted strings one side, raw primitives other side → stage 1.4 / 2.2
- Controller exists but facade/service method is `TODO` → stage 2.3 / 2.4
- Spec doc says endpoint `/X` but code has `/Y` → self-contradicting backend

### State machine divergence — special treatment

If the app's state enum / state values and the backend's state names don't fully overlap
for the scoped flow, add this as a dedicated section BEFORE the breakage list. This is a
ceiling issue — all other fixes are moot until resolved.

---

## Phase 3 — Compile audit doc

Load `audit_template.md`. Fill all `{{PLACEHOLDER}}` markers. Group breakages:

- **Section A** — State machine & data model (if applicable)
- **Section B** — READ (feed load, drilldown, refresh triggers)
- **Section C** — WRITE (per CTA)
- **Section D** — SYNC (push / poll / refresh / ack)
- **Section E** — Observability / cross-cutting

Include a "Surprising findings" block for patterns worth naming (SC drift, entirely-mocked
module, accept step missing from app, shared function doing multiple jobs, etc.).

Save to `<output_dir>/<flow>_audit.md`.

---

## Phase 4 — Generate HTML visualization

Load `viz_template.html`. Fill the injection markers (`<!-- INJECT: ... -->`) with data
from Phase 2. The HTML has 5 visual sections:

1. **TL;DR cards** — total + severity counts
2. **One-sentence diagnosis** — side-by-side app vs backend panels with "severed" line
3. **Journey strip** — horizontal flow of steps in the scoped flow; each step lists its
   breakage IDs and a one-line status
4. **Pipeline matrix** — rows = UI moments, columns = 8 hops (app UI rendered, onClick
   wired, VM logic real, Retrofit call, gateway route, facade real, DTO matches, side
   effect). Cells: green (works), yellow (partial/drift), red (broken), dashed gray
   (never reached because prior hop broke), dashed transparent (N/A for this hop).
5. **Fix roadmap** (4 tiers) + **filterable findings table** (JS filter by severity /
   kind / fix-site)

Save to `<output_dir>/<flow>_audit.html`. Auto-open on Windows:

```bash
start "" "<absolute_path>"
```

---

## Phase 5 — Tier the fixes and await approval

Group breakages into 4 tiers. These are the default shapes; adapt to the flow:

- **Tier 1 — Unblock**: data path wiring (state enum align, model IDs, API service,
  repository methods, DTO mapper, real pull-to-refresh)
- **Tier 2 — Per-CTA**: each user action end-to-end
- **Tier 3 — Contract polish**: display strings, missing fields, endpoint disambiguation,
  timeline, masked fields
- **Tier 4 — Sync + observability**: push / poll / resume / ack, rollback, idempotency,
  telemetry, zero-traffic alerts

For each tier, state the outcome in one line (e.g., "After Tier 1, feed loads real data.
CTAs still mocked.").

**Then stop.** Present options to the user:
- Start Tier 1 (fix all Tier 1 rows as one batch)
- Fix specific rows (user names IDs)
- Review the audit first
- Narrow scope (pick one CTA to prove end-to-end)

Only on explicit approval: apply edits, show diffs per row, confirm each. Update the
audit doc to mark fixed rows (`✅ FIXED 2026-MM-DD`) on completion.

---

## Output files

- `<output_dir>/<flow>_audit.md` — full structured audit
- `<output_dir>/<flow>_audit.html` — visualization

---

## Don'ts

- Don't fix anything without explicit approval
- Don't use backend spec docs (SC / PRD) as truth — they can drift from implementation
- Don't invent fixes for ambiguous gaps — flag as "needs product decision"
- Don't skip Phase 1 confirmation — users often know moments you missed
- Don't batch fixes silently — each edit needs visible diff + confirmation
