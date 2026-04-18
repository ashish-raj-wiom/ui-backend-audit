# UI ↔ Backend Audit — Claude Code Skill

A Claude Code skill that systematically finds every breakage point between a
frontend app and its backend for a given user flow, then produces a prioritized
fix roadmap with a markdown audit doc and an interactive HTML visualization.

---

## What problem does this solve?

*"I tap a CTA and nothing happens. Whose bug is it?"*

Modern apps talk to a stack of backend services. When a button doesn't work, the
failure could be anywhere:

- App UI ships but its `onClick` is a mock (`delay(500)` + hardcoded success)
- App calls the wrong endpoint, wrong field name, wrong HTTP method
- Backend endpoint exists but its service method is a `TODO`
- Gateway accepts the call but never forwards to the downstream
- State names drift between app and backend (`SCHEDULED` vs `TECHNICIAN_ASSIGNED`)
- Push / poll / refresh wasn't wired → server state changes never reach the app

This skill walks a user flow end-to-end, classifies every UI moment as
**READ / WRITE / SYNC**, then walks a failure tree (stages 1.1–1.5 / 2.1–2.6 /
3.1–3.4) to locate every breakage point. Output is concrete enough that engineers
can review and fix row-by-row.

---

## What you get

Two artifacts per audit:

1. **`<flow>_audit.md`** — structured doc listing every breakage with:
   - What the app UI expects vs what the code actually does
   - File path + line number where it breaks
   - Fix site (app / gateway / downstream / infra)
   - Proposed code change (one paragraph)
   - Severity (BLOCKER / HIGH / MED / LOW)
   - Grouped into a 4-tier fix roadmap

2. **`<flow>_audit.html`** — interactive visualization:
   - TL;DR severity cards
   - One-sentence diagnosis (app vs backend side-by-side)
   - Journey strip (pre-install steps with breakage counts)
   - **Pipeline matrix** (rows = user actions, columns = 8 hops; color-coded
     cells show exactly where each call dies)
   - Fix roadmap (4 tiers)
   - Filterable findings table (by severity / kind / fix-site)

---

## Install

### One-liner (macOS / Linux / Windows Git Bash)

```bash
git clone https://github.com/ashish-raj-wiom/ui-backend-audit ~/.claude/skills/ui-backend-audit
```

### Windows PowerShell

```powershell
git clone https://github.com/ashish-raj-wiom/ui-backend-audit "$HOME\.claude\skills\ui-backend-audit"
```

That's it. Claude Code auto-detects skills in `~/.claude/skills/`. Restart your
Claude Code session if it was already open.

---

## Use

In Claude Code, say any of these:

- `audit the <X> flow`
- `find UI backend gaps in <X>`
- `why doesn't <X> CTA work`
- `run ui-backend audit`
- `map breakages in <X> module`
- `where does <X> flow break`

The skill will ask for three required inputs:

1. **Frontend / app repo** — local path or GitHub URL
2. **Backend repo(s)** — gateway + any downstream services; local path or URL
3. **Workflow to audit** — name of the flow + scope (start action → end action)

If you give GitHub URLs, it will clone to a fresh workspace folder before
starting. If you give local paths, it uses those directly.

After the audit is produced, the skill presents a tiered fix plan and **waits**
for you to approve specific rows or tiers before making any code changes.

---

## How it works

Every UI-backend moment is one of three kinds:

| Kind | Example |
|---|---|
| **READ** | Screen loads / refreshes data |
| **WRITE** | User action that changes server state (CTA tap) |
| **SYNC** | State changed elsewhere; app should learn (push, poll, resume) |

For each moment, the skill walks a failure tree:

- **READ** → stages 1.1 (fetch triggers) → 1.2 (reaches backend) → 1.3 (backend
  responds) → 1.4 (response renders) → 1.5 (UI stays fresh)
- **WRITE** → stages 2.1 (intent fires) → 2.2 (request lands) → 2.3 (backend
  accepts) → 2.4 (effect happens) → 2.5 (app learns new state) → 2.6 (user sees
  feedback)
- **SYNC** → stages 3.1 (signal reaches app) → 3.2 (app handles it) → 3.3 (state
  reconciles) → 3.4 (user sees update)

Each broken stage = one row in the audit.

---

## Principles

- **App UI is source of truth.** Backend must match. Spec docs (SC, PRD) are
  reference only — they can drift from implementation.
- **Internal app plumbing is fair game to fix.** A mocked ViewModel is a defect;
  fixing it doesn't change the UI surface.
- **Never fix without explicit approval.** The skill produces the audit, then
  stops. You approve row-by-row or tier-by-tier.
- **Be concrete.** Every row names exact file paths. Every fix names the files
  to edit.

---

## Repo contents

| File | Purpose |
|---|---|
| `SKILL.md` | The 5-phase runbook Claude follows |
| `failure_tree.md` | R/W/S taxonomy with all stages and code smells to watch for |
| `audit_template.md` | Markdown scaffold filled by Claude per audit |
| `viz_template.html` | HTML scaffold filled by Claude per audit |

---

## Tuning

The skill is general-purpose but tuned for **Android (Retrofit/Hilt/Compose)**
frontends × **Spring (WebFlux/WebClient)** backends. If you audit a different
stack, consider adding stack-specific code smells to `failure_tree.md` —
patterns like "X == mock" that are recognizable by sight.

---

## Requirements

- [Claude Code](https://claude.com/claude-code) installed
- Git
- Access to the repos you want to audit

---

## License

MIT — see [LICENSE](./LICENSE).
