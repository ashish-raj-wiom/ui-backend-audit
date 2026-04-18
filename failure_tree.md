# UI ↔ Backend Failure Tree

Reference for the `ui-backend-audit` skill. Walk this tree per UI moment in scope.

---

## Framing

Every UI↔backend moment is one of 3 kinds. Walk the stages for the matching kind.

| Kind | Moment | Example |
|---|---|---|
| **READ** | Screen shows data | Cold start, tab switch, pull-to-refresh, drilldown open |
| **WRITE** | User action changes server state | CTA tap, form submit, file upload |
| **SYNC** | State changed elsewhere; UI should update | Push notification, poll, resume from background |

Failure at any stage kills the flow. Walk top-down; the first broken stage is where the
chain dies. Stages below a broken stage are "never reached" (flag them that way in the
HTML viz matrix).

---

## [1] READ — "Screen should show data"

### 1.1 — Fetch never triggers
- Screen mounts but no load() is called
- Fetch runs only once (not on re-entry, not on resume)
- Coroutine/async scope dies before call completes
- `initialLoadDone` or similar one-shot guard prevents subsequent fetches

### 1.2 — Fetch doesn't reach real backend
- Repository bound to `MockRepository` in DI
- Retrofit / API service interface missing for this module
- Endpoint declaration missing on the service interface
- Wrong base URL per build variant / env
- Feature flag or interceptor drops the call

### 1.3 — Backend responds wrong
- 404 endpoint missing
- 200 with response shape drift → parse silently fails
- 200 but upstream returned stale / cached data
- Filter / pagination drift (app sends filter backend ignores)
- Required query params missing
- Auth token wrong format / header name

### 1.4 — Response doesn't render
- Mapped to wrong UI field
- Empty list confused with error state
- Null check missing → crash or blank section
- Loading spinner never exits
- Pre-formatted strings expected, raw values received (e.g., `Instant` vs display string)
- Identifier drift (app uses `id`, backend sends `entityId`)

### 1.5 — UI goes stale
- No pull-to-refresh wired
- No refresh on app resume
- No invalidation after the user's own write
- No push subscription to drive updates
- Cache TTL too long

---

## [2] WRITE — "User acted, state should change"

### 2.1 — Intent doesn't fire
- Button hidden/disabled wrongly (precondition gate drift)
- `onClick = { }` — literal no-op
- `onClick` routes to ViewModel method that's a mock (delay + hardcoded success)
- `onClick` emits toast only, no side effect
- `onClick` logs only, no action

### 2.2 — Request doesn't leave or doesn't land
- Repository method doesn't exist
- Repository method is a stub (returns `Result.success()` without calling network)
- DI bound to Mock in release build
- Retrofit service missing the endpoint method
- URL path wrong (`/actions/X` vs `/X`)
- HTTP method wrong (POST vs PUT vs GET)
- Path-param vs body-param drift
- Body field name drift (`called_party` vs `calledParty`)
- Body field type drift (String vs Int, ISO string vs epoch)
- Required field missing
- Content-type wrong (JSON vs form)
- Auth header wrong (missing, wrong name, raw vs `Bearer ...`)

### 2.3 — Backend rejects
- Endpoint doesn't exist → 404
- Endpoint exists, handler = stub (501 / throws NotImplemented)
- Auth rejects → 401 / 403
- State precondition fails → 422 (backend only accepts action in state X, app in state Y)
- Validation fails → 400 (required field blank/invalid)

### 2.4 — Backend "accepts" but side effect doesn't happen
- Gateway returns 200 but upstream never called
- Upstream returns 200 but state machine didn't transition
- Event emitted but no subscriber
- Real-world side effect missing (Exotel didn't dial, SMS didn't send, payment didn't settle)

### 2.5 — App doesn't learn the new state
- No refetch after write
- Refetch returns cached old value
- Optimistic morph + no rollback on server reject (hardcoded `serverRejects = false` is
  the smell)
- Expected push never arrives (→ jumps to kind 3)

### 2.6 — User doesn't see feedback
- No loading state / spinner → user taps again → duplicate request
- No success toast
- No error toast → silent failure
- Idempotency-Key header absent → retries create dupes

---

## [3] SYNC — "State changed elsewhere, UI should update"

### 3.1 — Signal never reaches the app
- FCM token not registered
- Push topic not subscribed
- Poll interval too long / disabled / commented out
- WebSocket dropped, no reconnect logic
- No lifecycle hook for resume-from-background

### 3.2 — App receives but can't handle
- Handler silently fails on cold start (e.g., engine/service not ready)
- Payload parsing fails
- Routed to wrong screen/handler
- Handler requires permission app doesn't have

### 3.3 — Handled but state not reconciled
- Cache not invalidated
- StateFlow / ViewModel scope dead when event lands
- Only one screen updated; others stay stale
- Partial update applied (fields A-B morphed, field C stale)

### 3.4 — Reconciled but user doesn't see it
- App in background, no notification surfaced
- In-app badge not updated
- Notification tap doesn't deep-link to right screen
- Foreground + notification = both shown (double surface)

---

## Cross-cutting: observability

Every branch above is 10× worse if you can't tell it's happening. Always check:

- No client telemetry on tap / fetch / handler fires
- No backend logs on endpoint
- No alert on zero-traffic endpoints
- No alert on error-rate spikes
- No correlation ID linking app tap → gateway → downstream → effect

---

## Worked example — where the call dies in a mocked app

For a CTA where the app UI is pre-built but never wired:
- 2.1 fires: onClick → VM method, but VM method = `delay(500)` + hardcoded success
- 2.2 never happens: no repo method, no Retrofit interface for module
- 2.3, 2.4 never reached
- 2.5 looks like "works" because optimistic morph fires and no rollback (hardcoded
  `serverRejects = false`)
- 2.6 silent: toast plumbing exists but `_toastMessage.emit()` never called because
  failure branch never runs

Five stages flagged. Fix site = app. Severity = BLOCKER (user cannot complete the step
in reality; they think they did).
