# D2 Detailed Design: Smart Barbell Load Cuffs

**Assignment 4, Part 4 · Design D2**  
**Team:** Tyler Beck, Colin Hill  
**Source files (this folder):** `figures/*.mmd` (Mermaid sources for Figures 2–5), `figures/build_figures.py`, the PNG exports, this document and `Peer_Review_Notes.md`. D0 and D1 are unchanged beside it; corrections we found are recorded in section 5, not edited into them.

---

## 1. Header, conventions, and D2 overview

**Title:** Smart Barbell Load Cuffs

**Goal statement:** Log every set's weight, reps, and bar speed to the right lifter's account automatically, starting from one phone tap on the bar.

Every figure repeats the title and goal statement in its header and prints its own conventions under the drawing.

**Conventions**

| Figure type | Boxes | Lines | Other marks |
|---|---|---|---|
| Data model (Figures 1 and 5) | One entity or stored record; rows are *type · name · key · note* | A relationship labeled with a verb read from the "one" end | PK, FK, UK, IX; crow's-foot cardinality on both ends: `||` one, `o|` zero or one, `|{` one or more, `o{` zero or more |
| State machine (Figures 2 and 3) | A state; ● start | Transition labeled *trigger [guard] / action* | A label starting **ERR** is an error transition and carries its edge-case ID; yellow notes give limits from requirements |
| Flow with error paths (Figure 4) | Rectangle = step, prefixed by the component that runs it; diamond = decision | Arrow = next step; exit labels give the condition | Red box = error outcome with the decided behavior and EC-## ID; green = happy-path end |

IDs: C# components, X# external systems and I# interfaces come from D0. G1–G4 are the glue components added in this document. EC-## are edge cases (section 3), NFR-## non-functional requirements (section 4), R# rationale entries (section 5), GAP-# known gaps (below). US-##, UC-##, AC-##.# come from User_Stories.md.

### Two-minute overview

The product is two printed rings that clamp on a standard Olympic barbell just inside the collars. Strain gauges under each ring weigh the plates on that side; a motion sensor counts reps and measures bar speed. A lifter taps their phone on the right ring, the phone app opens, signs them in, opens a session on the server and connects to both rings. From then on every set (weight, reps, speed per rep) is built on the rings, confirmed on the phone, and stored in that lifter's account. Coaches see per-rep speed for their athletes; the equipment manager sees battery and faults for every bar. The server allows one open session per bar, so a set can never land in the wrong account when lifters share a bar.

**D1 covered** the two components where errors hurt most: C5 Account service (data model, REST API) and C2 Ring firmware (weight algorithm A1, rep and speed algorithm A2, Bluetooth interface I6).

**D2 adds** everything else, so every D0 component now has a data model, a behavior and an interface:

- **The rest of the D0 components:** C1 Load sensing, C3 NFC tag, C4 phone app and C6 staff dashboard.
- **What D1 left open:** a state machine and flash data model for C2, and the session-arbitration behavior for C5.
- **Four glue components:** G1 Authentication, G2 Notifications, G3 Configuration and calibration, and G4 Logging and health.
- **Revised interfaces:** the D0 interfaces that changed (section 2.11).
- **Analysis sections:**
  - 51 edge cases with decided handling
  - forward and reverse requirements traceability
  - ten design rationale entries
  - the peer review notes, with the three must-fix items applied in 2.2, 2.4 and 2.5

### Known gaps and open questions

| ID | Gap or open question | Owner | Decide by |
|---|---|---|---|
| GAP-1 | US-02 (coach velocity) has no numeric accuracy criterion. We propose mean velocity within ±0.05 m/s of a linear position transducer and will ask the coach. | Tyler | Week 9 requirements document |
| GAP-2 | The "busy" flag the ring writes to the NFC tag could be faked by a modified app. The nonce proves presence at the bar but not idleness. Accepted for a campus prototype; signing the tag payload is listed as Could. | Tyler | Week 9 |
| GAP-3 | D0 DL-2 says the ring "fits any rack with ≥ 22 mm". That is wrong. With the 2.5 mm gap to the collar, the ring takes about 20.5 mm beside the hook, so racks need roughly 28–30 mm per side. The rec center racks are not measured yet. | Tyler | Before printing rings |
| GAP-4 | D1 moved C4 from a browser app to a native Android app (R1). D0's X2 box still says "browser". | Colin | Recorded in R1; D0 not edited |
| GAP-5 | User_Stories UC-01 step 9 says the summary auto-accepts after 30 s, but UC-02 E1, D0 I7 and this design use 12 s. We treat 12 s as the requirement and will fix the wording in the Week 9 requirements document. | Colin | Week 9 |
| GAP-6 | Deadlifts: plates resting on the floor read about 0 kg, so weight needs a lockout pause of at least 1 s. Without one, the set reuses the previous set's weight and is marked "weight carried over". Is that acceptable to lifters? | Tyler | Coach interview |
| GAP-7 | iOS is not supported this term. | Colin | Accepted |
| GAP-8 | Peer review merged (section 6). Must-fix PR-01 to PR-03 are applied in this document; PR-04 and PR-05 are tracked as GAP-10 and GAP-11. | Both | Done |
| GAP-9 | Drift of the sprint build (plain HX711, no Rev E amplifier) is not measured yet; NFR-01 depends on it. | Tyler | Phase 2 drift test |
| GAP-10 | (PR-04) The claims that the shear gauges read plate load regardless of bar position, and that A2 gives usable rep speed, have no prototype evidence yet. Planned bench test: known plate loads (20, 40, 60 kg per side, checked on a reference scale) at three positions across the sleeve, target ±1.0 kg (NFR-01); rep speed against a linear position transducer on back squat and bench press, target ±0.05 m/s mean velocity (GAP-1). | Tyler | Week 9 |
| GAP-11 | (PR-05) The set timing rules (close 10 s after the last rep, confirm after 12 s idle, summary within 13 s of racking) use different starting points, and the 13 s summary budget can end after the 12 s confirm. A single timeline with one start event, and which timers reset when motion resumes, is drawn in Week 9. Until then 2.12 states the rule. | Tyler | Week 9 |

---

## 2. Finished components, the D2 diagrams

| Component | Data model | Behavior | Interface |
|---|---|---|---|
| C1 Load sensing | No persistent data | Step list (2.1) | I1, I2 signatures (2.1) |
| C2 Ring firmware | Figure 5 (ring flash), plus `bar_id`, `bar_key`, `set_seq`, `boot_id` (2.2) | A1, A2 (D1), Figure 2, two-ring binding and set identity (2.2), set timing (2.12) | I6 (D1 §5.2), additions in 2.11 |
| C3 NFC sign-in tag | Tag memory layout (2.3) | Step list (2.3) | I4, I5 (2.3) |
| C4 Lifter phone app | Figure 5 (phone local store) | Figure 3, upload worker (2.4) | I5, I6, I7, I8, I9 client (2.4) |
| C5 Account service | Figure 1 (D1) plus revisions (2.5) | Session arbitration algorithm (2.5) | D1 §5.1 plus additions (2.5) |
| C6 Staff dashboard | No persistent data of its own | Step list (2.6) | I11, I12 (2.6) |
| G1 Authentication | ACCOUNT (Figure 1) and key cache | Step list (2.7) | `verify_token`, I8, I13 (2.7) |
| G2 Notifications | NOTIFICATION table (2.8) | Step list (2.8) | Long-poll endpoint and BLE event (2.8) |
| G3 Configuration and calibration | C2_CAL_RECORD, RING calibration fields, environment (2.9) | Calibration procedure (2.9) | Config and calibration endpoints, `SET_CAL` (2.9) |
| G4 Logging and health | No table; log line schema (2.10) | Step list (2.10) | `/healthz`, client log endpoint (2.10) |

### 2.1 C1 Load sensing (owner: Tyler)

**Data model:** no persistent data. Calibration lives in C2 (Figure 5) and C5 (RING).

**Behavior (step list for one weighing):**

1. C2 drives EN high; the LP5907 regulator powers the bridge at 3.0 V. Wait 2 ms to settle.

2. C2 drives EXC_POL; the TS5A23157 switch applies +3.0 V or −3.0 V across the bridge. It flips every sample.

3. The bridge output passes the RFI filter, then the zero-drift instrumentation stage (gain 21), then the HX711 channel B (gain 32).

4. The HX711 produces a 24-bit count at 80 samples/s. C2 discards the first sample after each flip and after power-up (EC-02).

5. Between weighings, and whenever C2 is in Sleep, EN is low and the bridge draws no current.

**Interface**

| Name | Signature | Errors |
|---|---|---|
| I1 (physical) | load per side → bridge output, about 0.73 µV per kg at the bridge, 15.4 µV per kg after the gain-21 stage | Debonded gauge or broken wire → output pinned or frozen (EC-03) |
| `c1_power(on: bool) -> void` | Drives EN; returns after the 2 ms settle when `on` | — |
| `c1_set_pol(pol: int8 ±1) -> void` | Drives EXC_POL before the next conversion | — |
| `c1_read(timeout_ms: uint16 = 200) -> int32` | Waits for data-ready, clocks 24 bits plus 2 gain pulses | `HX_TIMEOUT` after 200 ms (C2 power-cycles up to 3 times, then `SENSOR_FAULT`); `HX_RAIL` when the value is at ±(2²³ − 1) |

### 2.2 C2 Ring firmware, completing D1 (owner: Tyler)

![Figure 2: C2 ring firmware state machine](D2_Ring_State_Machine.png)

**Data model (Figure 5, left):**

- **One calibration record per ring.**
- **The current session binding**, with its nonce.
- **A 20-slot ring buffer of finished sets.** Each slot holds up to 30 reps, and a slot is freed only when the phone ACKs it.

All of it is stored in LittleFS on the board's flash, so a set survives a reset or a dead battery.

![Figure 5: C2 ring flash and C4 phone local store data models](D2_Data_Model.png)

**Behavior:** Figure 2 plus algorithms A1 and A2 in D1. The ring decides when it is busy. It writes `busy=1` to the tag while a set is open and keeps it set until 12 s after the last rep, then writes `busy=0`. When a new lifter binds while `busy=0`, the ring sends `SESSION_ENDED` to the previous phone before accepting the new session.

**Binding both rings to one session** (added after peer review, PR-01):

Only the right ring holds the NFC tag and the nonce, so the left ring cannot check the nonce itself. The two rings of a bar are provisioned together: both store the same `bar_id` and a 16-byte `bar_key` in C2_CAL_RECORD, written once over USB at assembly and never sent over Bluetooth.

1. C4 reads `b` (bar ID) and `n` (nonce) from the tag and opens the session on C5 (2.5).
2. C4 connects only to rings whose `INFO.bar_id` equals `b`. A ring from another bar is ignored (EC-47).
3. C4 sends `BIND {session_id, nonce}` to the right ring. The right ring checks the nonce and answers `BOUND {bind_token}`, where `bind_token = HMAC-SHA256(bar_key, bar_id ‖ session_id ‖ nonce)`, truncated to 8 bytes.
4. C4 sends `BIND_PEER {session_id, nonce, bind_token}` to the left ring. The left ring recomputes the token with its own `bar_key` and accepts only on a match (EC-46).
5. C4 calls `POST /v1/sessions/{id}/bound` only after the right ring answers `BOUND`.

If only one ring binds:

- **Right bound, left not:** the session is bound and runs in one-ring degraded mode (EC-14). C4 retries `BIND_PEER` on every reconnect of the left ring.
- **Left bound, right not:** not possible, because the left ring needs the right ring's token.
- **Right ring refuses or never answers:** no session is bound; C4 asks for another tap and the C5 sweeper ends the unbound session after 30 s (EC-24).

**Set identity across the rings** (added after peer review, PR-02):

- The right ring is the set master. It alone assigns `set_seq`, sends `SET_START` and `SET_END`, and owns the rep count used for the set. `set_seq` is per session, starts at 1 on `BOUND`, and is stored in flash so it survives a reset.
- The left ring reports `WEIGHT` and its own `REP` events tagged with `side = L`. Its reps are a cross-check only.
- Every event carries `(side, boot_id, event_seq)`. `boot_id` increments on every reset, so the phone can tell a restarted ring from a delayed packet (EC-49).

**Interface:** I6 as specified in D1 §5.2, with the additions listed in 2.11.

### 2.3 C3 NFC sign-in tag (owner: Tyler)

**Data model (tag memory):**

| Area | Content | Written by |
|---|---|---|
| User block 0, NDEF URI record | `https://bar.smartbarbell.example/t?b=R7Q2KX&n=1A2B3C4D&s=0` (54 bytes): `b` bar ID, `n` nonce as 8 hex digits, `s` busy flag 0 or 1 | C2 over I2C |
| GPO configuration register | Pulse GPO on "RF field detected" | C2 at start-up |

**Behavior (step list):**

1. A phone's field powers the tag's RF side; the tag pulses GPO.

2. The pulse wakes C2 (I4).

3. The phone reads the NDEF URI and Android opens C4 through the App Link.

4. C2 rewrites the record when:
    - the nonce rotates (session ended or bound);
    - the busy flag changes.

    Each rewrite takes about 5 ms. A phone that reads during a rewrite gets the old nonce (EC-11).

**Interface**

| Name | Signature or format | Errors |
|---|---|---|
| I4 field wake | GPO falling-edge pulse ≥ 1 ms to C2 pin D2 | Missed pulse: C4 opens but the ring stays asleep, so the connection times out; C4 asks for another tap, which pulses GPO again (EC-10) |
| I4 `c3_write_url(url: char[≤ 64]) -> status` | I2C at 400 kHz | `I2C_NACK`: C2 retries 3 times, then keeps the old record and logs a fault bit |
| I5 | NDEF URI record, ISO 15693, read within about 3 cm | Partial read: Android dispatches nothing (EC-10). NFC off: nothing read (EC-13) |

### 2.4 C4 Lifter phone app (owner: Colin)

![Figure 3: C4 phone app session state machine](D2_App_Session_State_Machine.png)

**Data model:** Figure 5, right. The local store is SQLite through Android Room:

- **One LOCAL_SESSION row.**
- **One SET_DRAFT per set.**
- **A PENDING_UPLOAD queue keyed by the same `set_id` as SET_RECORD.** The queue is the reason an upload can be retried without creating duplicates.

**Behavior:** Figure 3 for the session, plus two background workers:

- **Set assembly** (revised after peer review, PR-02):
  1. A set is identified by the right ring's `set_seq`. Events are matched to it by `(side, boot_id, event_seq)`, never by arrival order.
  2. Wait for a still `WEIGHT` event from both rings, accepted only if they arrive within 2 s of each other. A left `WEIGHT` that arrives later than 2 s is attached if it falls inside the set's `SET_START`–`SET_END` window by ring timestamp; otherwise the left side is missing and the set is flagged `weight_one_side` and held for the lifter's review (EC-14).
  3. If the sides differ by more than 2.5 kg, raise the imbalance alert (AC-01.5).
  4. Attach the right ring's `REP` events in `rep_no` order. If the left ring's rep count differs, save the right ring's count and flag the set `rep_mismatch` on the summary, where the lifter can correct it (UC-01 A2, EC-48).
  5. On `SET_END`, show the summary.
  6. Confirm on "Accept" or after 12 s of bar idle, then write the PENDING_UPLOAD row and ACK the ring.
  7. Flags travel with the set to C5 and appear on the coach page, so incomplete or conflicting data is saved with a warning, never silently.

- **Sessions and connectivity** (added after peer review, PR-03):
  - Starting a session needs a connection to C5, because C5 is the only authority for one open session per bar (US-04). With no network, C4 shows "Can't start a session offline. Check your connection and tap again", and no `BIND` is sent (EC-50).
  - Once a session is bound, recording does not need the network. Each set is stamped with its `session_id` on the ring and in PENDING_UPLOAD, and the set key `barId-sessionId-setSeq` (R5) carries that identity to C5, so a set uploaded hours later is filed under the original lifter (EC-20).
  - If a handover happened while a phone was offline, that phone's next `BIND` fails because the nonce has rotated, and the ring answers `SESSION_ENDED`. The phone ends its local session and still uploads its queued sets under the old `session_id`; C5 accepts them under the EC-20 rule (EC-51).
  - Sets still un-ACKed on the ring at handover keep their `session_id` in their slot. The new lifter's phone never receives them. The previous owner's phone can collect them read-only with `FETCH_STORED {session_id, bind_token}`, using the token from its own earlier bind, without opening a session (EC-51).

- **Upload worker:** sends the oldest PENDING_UPLOAD row. A 2xx response deletes the row. A 4xx response marks it rejected and does not retry it. A 5xx response, or no network, schedules a retry with backoff: 2 s, doubling up to 5 min, for 24 h (EC-17).

**Interface**

| Interface | C4 side |
|---|---|
| I5 | Android App Link intent filter on `https://bar.smartbarbell.example/t`; parses `b`, `n`, `s`; rejects malformed values with "This tag could not be read, tap again" |
| I6 | GATT client per ring (D1 §5.2); writes `BIND`, `ACK`; reads `INFO` and refuses a newer `protocol` |
| I7 | Screens: set summary, imbalance alert (screen plus vibration 3 × 200 ms), "bar in use" with countdown, session ended with sets saved, "calibration due" badge |
| I8 | AppAuth for Android, OpenID Connect with PKCE; stores tokens in Android Keystore-backed storage |
| I9 | REST client for the endpoints in D1 §5.1 and 2.5 |

### 2.5 C5 Account service, completing D1 (owner: Colin)

**Data model revisions to Figure 1** (found while writing EC-12 and EC-24; logged in R7):

- SESSION gains `bound_at timestamptz` (null until a ring accepts the BIND).
- `end_reason` gains the value `unbound`.
- New NOTIFICATION table, owned by G2 (2.8).

**Behavior: session arbitration** (runs inside `POST /v1/sessions`, one database transaction):

1. Verify the caller's token (G1). Look up the bar; unknown → `404 BAR_NOT_REGISTERED`.

2. Select the bar's open session `FOR UPDATE`.

3. **None open:** insert a new session → `201`. If a concurrent request wins the partial unique index, this request gets `409 BAR_IN_USE` (EC-21).

4. **Open and owned by the caller:** return it with `resumed: true` → `200` (AC-02.4).

5. **Open, owned by someone else, `busy = true`:** → `409 BAR_IN_USE` with `retryAfterSec = 12 − idle seconds` (AC-02.2).

6. **Open, owned by someone else, `busy = false`:** end the old session with `end_reason = handover` and insert the caller's session. In the same transaction, insert a NOTIFICATION for the previous owner, then commit → `201` (AC-02.3).

A sweeper runs every 30 s and ends two kinds of session:

- **Unbound:** `bound_at` is still null 30 s after start (EC-24).
- **Idle:** no set or status activity for 11 minutes (EC-25).

A late set upload is accepted if the set started before its session ended (EC-20). This is how sets recorded offline, or by a phone that missed a handover, keep their original owner (PR-03, EC-51). `POST /v1/sessions` itself is never queued or retried offline by C4 (EC-50).

**Interface additions** (same conventions and error shape as D1 §5.1):

| Endpoint | Inputs | Output | Errors |
|---|---|---|---|
| `POST /v1/sessions/{id}/bound` | path `id` integer, required | `200 {sessionId, boundAt}` | `401` · `403 NOT_SESSION_OWNER` · `404` · `409 SESSION_ENDED` |
| `GET /v1/bars/status` (equipment manager) | none | `200 {bars: [{barId, location, rings: [{side, batteryPct 0–100, faults, reportedAt}], checkBar: boolean}]}`; `checkBar` is true when a ring has not reported for 7 days or is under 20% | `401` · `403 ROLE_NOT_ALLOWED` · `503` |
| `GET /v1/me/notifications` (G2) | `since` integer, optional · `wait` integer s, optional, 0–25 | `200 {notifications: [{id, kind, sessionId, setsSaved, createdAt}]}` | `401` · `503` |
| `GET /v1/config` (G3) | none | `200 {setCloseS: 10, handoverIdleS: 12, sessionIdleMin: 10, imbalanceKg: 2.5, calMaxAgeDays: 30}` | `503` |
| `PUT /v1/rings/{id}/calibration` (G3) | `slope` number kg/count, `zero` integer, `calDate` string date, all required | `200 {ringId, calDate}` | `400 CAL_OUT_OF_RANGE` · `403 ROLE_NOT_ALLOWED` · `404` |
| `POST /v1/client-logs` (G4) | `level` string, `code` string ≤ 40, `detail` string ≤ 500 | `202 {}` | `429 RATE_LIMITED` |
| `GET /healthz` (G4) | none | `200 {db: "ok"}` | `503 {db: "down"}` |

### 2.6 C6 Staff dashboard (owner: Colin)

**Data model:** no persistent data of its own. It reads C5 on every page load and keeps only the signed-in staff member's session cookie (G1).

**Behavior (step list):**

1. The staff member opens `/staff`, signs in through X3 (G1), and gets a session cookie.

2. C5 checks `ACCOUNT.role`. A lifter-only account gets the "no access" page (EC-28).

3. **Coach page `/staff/teams/{teamId}`:** pick a date range of at most 31 days. It shows a table per athlete: set, weight, and `vMean` and `vPeak` per rep, with low-confidence speeds marked (A2). There is also a Chart.js line chart of mean velocity by set.

4. **Equipment page `/staff/bars`:** one row per bar with L and R battery, last report time and faults. The row is marked "check bar" when `checkBar` is true.

5. Every page shows "updated at hh:mm" and a refresh button (EC-27).

6. If C5 fails, the last rendered page is kept with its time (EC-29).

**Interface**

| Interface | Detail | Errors |
|---|---|---|
| I11 | `GET /v1/teams/{teamId}/sets` (D1 §5.1), `GET /v1/bars/status` (2.5) | `400 INVALID_RANGE` → form message (EC-26) · `403` → no-access page (EC-28) · `5xx` → stale page with time (EC-29) |
| I12 | HTML pages `/staff/teams/{teamId}` and `/staff/bars`; filters `from`, `to` | — |

### 2.7 G1 Authentication (owner: Colin)

**Data model:**

- ACCOUNT (`idp_subject` UK, `role`) from Figure 1.
- An in-memory cache of the identity provider's signing keys: `{kid → key, fetched_at}`, kept for at most 24 h. The cache is not persisted.

**Behavior:**

1. **Phone sign-in:** C4 obtains an id_token from X3 with OpenID Connect and PKCE (I8).

2. **Every API request:** C5 middleware verifies the token:
    - RS256 signature against the cached keys;
    - `iss`, `aud` and `exp`, with 60 s leeway (EC-31).

3. **First sign-in:** creates an ACCOUNT with role `lifter`. An admin assigns staff roles.

4. **Staff web sign-in:** uses the OpenID Connect code flow and sets a session cookie: HttpOnly, Secure, SameSite=Lax, 8 h.

**Interface:** `verify_token(authorization: str) -> Principal{account_id: int, role: str}`. It raises `401 TOKEN_INVALID` or `401 TOKEN_EXPIRED`, and raises `503` when no signing keys are cached and X3 is unreachable (EC-33).

### 2.8 G2 Notifications (owner: Colin)

**Data model:** NOTIFICATION table:

- `notification_id` PK
- `account_id` FK
- `session_id` FK
- `kind` (`session_ended`)
- `sets_saved`
- `created_at`
- `delivered_at` (null until delivered)
- UK on (`session_id`, `kind`) (EC-36)

**Behavior:**

1. C5 writes the row in the same transaction that ends a session (handover, idle or unbound).

2. While C4 has a session open, it keeps one long-poll request open: `GET /v1/me/notifications?since=<last id>&wait=25`. C5 answers as soon as a row exists. It is woken by PostgreSQL `LISTEN/NOTIFY`, so the 5 s budget of AC-02.3 is met.

3. In parallel, if the previous lifter's phone is still connected, the ring sends `SESSION_ENDED` over Bluetooth at once (EC-37).

4. C4 shows a local Android notification with vibration. Undelivered rows appear the next time the app opens (EC-34).

**Interface:**

- `GET /v1/me/notifications` (2.5).
- I6 event `0x06 SESSION_ENDED {session_id: uint32}` (2.11).

### 2.9 G3 Configuration and calibration (owner: Tyler)

**Data model:**

- Ring: C2_CAL_RECORD (Figure 5).
- Server: RING `cal_slope`, `cal_zero`, `cal_date` (Figure 1).
- Server environment variables:
  - `DATABASE_URL`, `OIDC_ISSUER`, `OIDC_AUDIENCE`
  - `SET_CLOSE_S=10`, `HANDOVER_IDLE_S=12`, `SESSION_IDLE_MIN=10`, `IMBALANCE_KG=2.5`

  Secrets live only in Render's environment settings, never in the repository.

**Behavior (calibration procedure, run by staff from C4's calibration screen):**

1. Rack the empty bar and send `ZERO` to both rings.

2. Load a known pair of plates (for example 20 kg per side, checked on a reference scale) and hold still.

3. C4 computes `slope` from the change in counts. A result outside ±20% of nominal is rejected (EC-39).

4. C4 writes `SET_CAL` to the ring, then `PUT /v1/rings/{id}/calibration`. If the PUT fails, it retries. The ring is authoritative (EC-40).

5. On every later connection, C4 compares the ring's `INFO.cal_date` with the server's and shows "calibration due" after 30 days (EC-38).

The service validates its environment at start-up and refuses to start if anything is missing (EC-41).

**Interface:**

- `GET /v1/config` and `PUT /v1/rings/{id}/calibration` (2.5).
- I6 command `0x84 SET_CAL {slope: float32, zero: int32, cal_date: uint16}`. It is accepted only while the bar is still. Errors: `0x7F ERROR` with `BAD_LENGTH`, or new code 6 `CAL_OUT_OF_RANGE`.

### 2.10 G4 Logging and health (owner: Colin)

**Data model:** no table of its own. Device health is RING_STATUS (Figure 1). Server logs are JSON lines written to standard output and kept by Render's log stream:

- `ts`, `request_id`, `route`, `status`, `latency_ms`
- `account_hash` (SHA-256 of the account ID with a server-side salt)
- `code`

**Behavior:**

1. Every request writes one log line, built from an allowlist of fields. Authorization headers and request bodies are never logged (EC-44).

2. Client error reports are rate-limited to 10 per minute per account (EC-42).

3. `/healthz` checks the database. Render only switches traffic to a new deploy after it returns 200 (EC-43).

4. Logging never blocks a request. If the sink is down, lines are dropped (EC-45).

**Interface:** `GET /healthz` and `POST /v1/client-logs` (2.5), plus the log line schema above.

### 2.11 D0 interfaces revisited

| Interface | D0 said | D2 says | Why |
|---|---|---|---|
| I2 | 10 samples/s; C2 powers C1 down with the clock | 80 samples/s with an `EXC_POL` line flipped every sample; EN line for power | The Rev E amplifier's drift cancellation needs polarity pairs (A1) |
| I5 | `bar_url` → barId, nonce | Adds the busy flag `s` | C5 needs to know whether the previous lifter's set is still open (R6) |
| I6 | Packets ≤ 12 bytes; events weight, rep, status | Packets ≤ 20 bytes (one default-size notification); adds `INFO` characteristic (now with `bar_id` and `boot_id`), `SET_START`, `SET_END`, `STORED_SET`, `BOUND {bind_token}`, `0x06 SESSION_ENDED`, `0x7F ERROR` (new codes `BAD_TOKEN`, `WRONG_BAR`), commands `BIND_PEER`, `FETCH_STORED` and `0x84 SET_CAL`; every event carries `(side, boot_id, event_seq)` | `STORED_SET` needs 14 bytes; errors needed a defined message instead of silence. Peer review (PR-01, PR-02, PR-03) added the left-ring bind, event identity and read-only fetch of an ended session's sets |
| I9 | `POST /sets` body carries `barId` and `sessionId`; `POST /bars/{id}/status` | `barId` removed from the set body (the session already fixes the bar); status is per ring at `/v1/rings/{id}/status`; all paths under `/v1`; `POST /sessions` gains `busy`; new `/bound` endpoint | The body had two fields that could disagree, and battery is a per-ring fact. The bar-level call leaked which ring was which |
| I11 | One query with team or bar and a date range | Split into `GET /v1/teams/{id}/sets` and `GET /v1/bars/status` | One endpoint had too many optional parameters with different permission rules |

### 2.12 Set timing rule (interim, PR-05)

Every set timer starts at one event, **T0: the zero-velocity point at the end of the last rep**, detected by the right ring (A2). Racking normally happens within 1 s of T0.

| Time | Event | Owner |
|---|---|---|
| T0 | Last rep ends; close timer starts | C2 (right ring) |
| T0 + 10 s | `SET_END`; set closes | C2 |
| T0 + 12 s | `busy=0` written to the tag; handover allowed; auto-confirm if the lifter has not pressed Accept | C2, C4 |
| ≤ T0 + 13 s | Summary on screen (NFR-02 budget, measured from racking) | C4 |

Motion that becomes a rep before `SET_END` cancels every timer and the set continues. Motion after `SET_END` starts a new set with the next `set_seq`. The 12 s auto-confirm and the 13 s summary budget overlap by up to 1 s; GAP-11 resolves that in the Week 9 timeline.

---

## 3. Edge cases and error handling

Figure 4 shows the riskiest flow, from a tap to an active session, including every failure outcome. Figures 2 and 3 show the error transitions inside C2 and C4.

![Figure 4: tap-to-session flow with error paths](D2_Tap_To_Session_Error_Paths.png)

Every row covers one of four categories:

- **Boundary:** limits and extreme values.
- **Timing:** timing and concurrency.
- **Input:** bad or missing input.
- **External:** external dependencies.

The decision column starts with the behavior: **retry**, **degrade**, **fall back** or **surface an error**.

| ID | Component | Category | Edge case | Decided behavior | Handler | Recoverable |
|---|---|---|---|---|---|---|
| EC-01 | C1 | Boundary | More than about 200 kg on one side saturates the converter | Surface an error: `OVER_RANGE`, no weight sent, C4 shows "load above range" | C2 A1 | Yes, after unloading |
| EC-02 | C1 | Timing | Sample taken while the bridge settles after a polarity flip (2.5 ms) or power-up (1.9 ms) | Degrade: discard the first sample after each flip and after EN rises | C2 HX711 driver | Yes |
| EC-03 | C1 | Input | Gauge debonds or a wire breaks; count pinned or frozen under load | Degrade: `SENSOR_FAULT`, weight off, reps continue, C6 shows the fault | C2 A1 → C6 | No, needs repair |
| EC-04 | C1 | External | Battery below 3.3 V; regulator drops out | Degrade: stop weighing and report `LOW_BATTERY`; reps continue to the 3.0 V cutoff | C2 | Yes, recharge |
| EC-05 | C2 | Boundary | 21st set while 20 un-ACKed sets are stored | Surface an error: overwrite the oldest slot, set `QUEUE_OVERFLOW`; C4 shows "1 set lost on this bar" | C2 set buffer | No, for that set |
| EC-06 | C2 | Timing | A second phone sends `BIND` while a set is open | Surface an error: `ERROR BUSY_MEASURING`; C4 shows "bar in use" (AC-02.2) | C2 → C4 | Yes |
| EC-07 | C2 | Input | Malformed or unknown command | Surface an error: `ERROR BAD_LENGTH`; command ignored, state unchanged | C2 command parser | Yes |
| EC-08 | C2 | External | Motion sensor stops answering | Degrade: reset once, then `REPS_UNAVAILABLE`; weight continues | C2 | Partly, after a power cycle |
| EC-09 | C2 | Boundary | Drop or hard rack above 8 g | Degrade: discard 1 s of weight data; mark that rep's speed low confidence | C2 A1, A2 | Yes |
| EC-10 | C3 | Boundary | Phone at the edge of NFC range; partial read | Retry: Android opens nothing; the lifter taps again | X2 | Yes |
| EC-11 | C3 | Timing | Tag read during a nonce rewrite returns the old nonce | Retry: `BIND` fails `BAD_NONCE`; C4 asks for one more tap | C2 → C4 | Yes |
| EC-12 | C3 | Input | Copied or photographed tag URL used away from the bar | Surface an error: no ring accepts the `BIND`; the session is never bound and ends after 30 s (EC-24) | C5 sweeper | Yes |
| EC-13 | C3 | External | NFC turned off on the phone | Surface an error: if C4 is open, show "Turn on NFC" with a link to settings | C4 | Yes |
| EC-14 | C4 | Boundary | Only one ring connects within 5 s | Degrade: reps from one ring, weight paused, "left ring not connected"; the lifter may type the missing side and the set is marked edited | C4 | Yes |
| EC-15 | C4 | Timing | Lifter taps Accept just as the 12 s auto-confirm fires | Confirm once: guarded by `SET_DRAFT.status`; one queue row per `set_id` | C4 | Yes |
| EC-16 | C4 | Input | Edited rep count outside 0–100 or not a number | Surface an error: stepper limited to 0–100; save disabled until valid | C4 | Yes |
| EC-17 | C4 | External | No network when the set is confirmed | Retry: queue; backoff from 2 s to 5 min for 24 h; then "not uploaded" with a retry button | C4 upload worker | Yes |
| EC-18 | C4 | Timing | Android closes the app during a set | Fall back: the ring keeps the set; on reopen C4 restores the session and replays stored sets | C4, C2 | Yes |
| EC-19 | C4 | External | Bluetooth turned off during a set (AC-01.4) | Retry: reconnect and `BIND` the same session; stored sets replay; duplicates dropped by `set_seq` and `set_id` | C4 | Yes |
| EC-20 | C5 | Boundary | Set uploaded hours after its session ended | Accept if it started before the session ended; otherwise `409 SET_AFTER_SESSION_END` and C4 marks it rejected | C5 sets endpoint | Partly |
| EC-21 | C5 | Timing | Two phones open a session on the same bar at the same instant | Surface an error: the partial unique index lets one win; the other gets `409 BAR_IN_USE` and retries after `retryAfterSec` | C5, X4 | Yes |
| EC-22 | C5 | Input | Invalid body, totals that disagree, or an unknown bar | Surface an error: `400`, `422` or `404` with the field list; C4 marks the upload rejected, does not retry, and logs it | C5 validation | No, it is a bug to fix |
| EC-23 | C5 | External | Database unreachable or the service restarting | Surface an error: `503`; C4 retries from its queue; failed `/healthz` makes Render restart the service | C5, C4 | Yes |
| EC-24 | C5 | Timing | Session opened but never bound (stale nonce, ring out of range, phone died) | Fall back: sweeper ends it after 30 s with `unbound`; the bar is free | C5 sweeper | Yes |
| EC-25 | C5 | Boundary | Lifter left; nobody called end; the ring is asleep | Fall back: sweeper ends sessions idle for 11 min with `idle` | C5 sweeper | Yes |
| EC-26 | C6 | Boundary | Date range over 31 days, or start after end | Surface an error: `400 INVALID_RANGE`; the form asks for at most 31 days | C6 | Yes |
| EC-27 | C6 | Timing | New sets arrive while a coach is viewing | Degrade: "updated at hh:mm" and a refresh button; no live push | C6 | Yes |
| EC-28 | C6 | Input | Coach opens a team they do not coach | Surface an error: `403` → "no access" page | C5, C6 | Yes |
| EC-29 | C6 | External | C5 returns a server error | Fall back: show the last rendered data with its time (D0 I11) | C6 | Yes |
| EC-30 | G1 | Boundary | Sign-in token expires during a session | Retry: silent refresh; if it fails, uploads stay queued and the lifter is sent to sign in | C4, G1 | Yes |
| EC-31 | G1 | Timing | Phone and server clocks disagree | Allow 60 s leeway on token times | G1 middleware | Yes |
| EC-32 | G1 | Input | Wrong issuer, audience or signature; sign-in cancelled | Surface an error: `401 TOKEN_INVALID`, logged without the token; C4 returns to sign-in | G1 | Yes |
| EC-33 | G1 | External | Identity provider's key endpoint unreachable | Fall back: keys cached up to 24 h; with none cached, `503` | G1 | Yes |
| EC-34 | G2 | Boundary | Previous lifter's phone is off when their session ends | Fall back: notification stays undelivered and shows when the app next opens | G2 | Yes |
| EC-35 | G2 | Timing | Long-poll drops on a network change | Retry: reconnect with `since`; rows are stored, so nothing is lost | G2 | Yes |
| EC-36 | G2 | Input | Duplicate notification for the same session | Deduplicated by the unique key on (`session_id`, `kind`) | G2 | Yes |
| EC-37 | G2 | External | Android battery saving delays background networking | Fall back: `SESSION_ENDED` over Bluetooth if still connected; otherwise on next foreground | G2, C2 | Yes |
| EC-38 | G3 | Boundary | Calibration older than 30 days | Degrade: "calibration due" badge; sets still logged and flagged | G3, C4 | Yes |
| EC-39 | G3 | Input | Calibration slope outside ±20% of nominal (wrong plates entered) | Surface an error: reject and keep the old calibration | G3 | Yes |
| EC-40 | G3 | Timing | Calibration written to the ring but the server update fails | Retry: the ring is authoritative; C4 retries and re-checks `cal_date` on every connection | G3 | Yes |
| EC-41 | G3 | External | Required setting missing at deploy | Surface an error: the service refuses to start; Render keeps the previous version running | G3 | Yes |
| EC-42 | G4 | Boundary | Retry storm floods client error reports | Degrade: 10 per minute per account; extra reports dropped and counted | G4 | Yes |
| EC-43 | G4 | Timing | Health check during a deploy | Render switches traffic only after `/healthz` returns 200 | G4 | Yes |
| EC-44 | G4 | Input | A log call would include a token or personal data | Allowlist of fields; no headers or bodies; account ID hashed | G4 | Yes |
| EC-45 | G4 | External | Log stream unavailable | Degrade: lines dropped; requests never wait for logging | G4 | Yes |
| EC-46 | C2 | Input | Left ring receives `BIND_PEER` with a token that does not match its `bar_key` (PR-01) | Surface an error: `ERROR BAD_TOKEN`; left ring stays unbound; C4 runs one-ring mode (EC-14) and retries on reconnect | C2 (left) → C4 | Yes |
| EC-47 | C4 | Input | A ring of another bar is in Bluetooth range and advertises first (PR-01) | Surface an error: C4 skips any ring whose `INFO.bar_id` differs from the tag's `b`; a `BIND` sent to it is refused with `ERROR WRONG_BAR` | C4, C2 | Yes |
| EC-48 | C4 | Input | Left and right rings report different rep counts for one set (PR-02) | Degrade: save the right ring's count, flag `rep_mismatch` on the summary and the coach page; the lifter may correct it | C4 set assembly | Yes |
| EC-49 | C2 | Timing | A ring restarts mid-session, so its `event_seq` starts again (PR-02) | Fall back: new `boot_id` tells C4 it is a restart; C4 re-binds that ring, replays its `STORED_SET` slots and drops duplicates by `set_id`; `set_seq` continues from flash | C2, C4 | Yes |
| EC-50 | C4 | External | Lifter taps while the phone has no connection to C5 (PR-03) | Surface an error: "Can't start a session offline"; no `BIND`, no local session; the lifter taps again once online | C4 | Yes |
| EC-51 | C4 | Timing | A phone that was offline during a handover reconnects with queued sets of its old session (PR-03) | Fall back: its `BIND` fails (nonce rotated) and the ring sends `SESSION_ENDED`; the phone uploads its queue under the old `session_id` (accepted by EC-20) and may `FETCH_STORED` its un-ACKed slots read-only | C4, C2, C5 | Yes |

---

## 4. Requirements traceability table

Functional requirements are the acceptance criteria and story-level needs in User_Stories.md. Non-functional requirements NFR-01 to NFR-10 are collected here from those stories, the D0 timing budgets and our Week 3 constraints. They will be renumbered into the formal REQ and NFR list in the Week 9 requirements document. Priority uses MoSCoW.

| ID and short text | Priority | Design elements that satisfy it | How | Edge cases, gaps |
|---|---|---|---|---|
| **AC-01.1** 60 kg ± 1.0 kg and 5 reps; summary ≤ 13 s after racking; saved ≤ 10 s after confirm | Must | A1, A2 (D1 §3); I6 `WEIGHT`, `REP`, `SET_END`; Figure 2 SetOpen → SetClosing; set timing rule (2.12); C4 set assembly (2.4); `POST /v1/sets`; SET_RECORD, REP | Reversal and still-window averaging give side weight; the right ring's A2 count is the set's rep count; the set closes 10 s after T0 and uploads on confirm | EC-01, EC-03, EC-09, EC-17, EC-48; GAP-11 |
| **AC-01.2** Bar ID on screen ≤ 5 s after a tap, 19 of 20 attempts | Must | C3 URL (2.3); native C4 App Link (R1); `POST /v1/sessions`; Figure 4 | The tap opens the app directly; the app reconnects to known rings without a picker | EC-10, EC-13, EC-14; not measured until the app exists |
| **AC-01.3** Next set without tapping again | Should | Open SESSION; Figure 2 Bound → Measuring; Figure 3 Review → Active | The session stays open until 10 min without motion | EC-25 |
| **AC-01.4** Bluetooth off mid-set; set saved once with all reps | Must | C2_SET_SLOT buffer (Figure 5); `STORED_SET`; PENDING_UPLOAD; `set_id` key and `ON CONFLICT` | The ring keeps the set; the phone replays it; the server ignores repeats | EC-05, EC-18, EC-19, EC-49 |
| **AC-01.5** Uneven load warned within 2 s, with vibration | Should | Per-side `WEIGHT` events; C4 set assembly (2.4); `imbalanceKg` in `GET /v1/config`; I7 | The phone compares sides as soon as both still readings arrive | EC-14 |
| **UC-01 A2** Lifter corrects the rep count | Should | SET_RECORD `reps_measured`, `reps_saved`; Figure 3 Review | Both counts are stored | EC-16 |
| **UC-01 pre 3** Calibration date shown | Should | C2_CAL_RECORD, RING `cal_date`, G3 procedure (2.9) | `cal_date` is returned with the session and checked on connect | EC-38, EC-39, EC-40 |
| **AC-02.1** Session ends 10:00–10:30 min after last motion; sleep under 100 µA | Must | Figure 2 Bound → Ending → Sleep; `POST …/end` reason `idle`; sweeper (2.5) | The ring times out and rotates the nonce; the server sweeper is the backstop | EC-25 |
| **AC-02.2** New lifter taps before the set is confirmed: "in use" within 2 s | Must | Tag busy flag (2.3); arbitration step 5; `409 BAR_IN_USE`; `ERROR BUSY_MEASURING` | The ring reports busy; the server refuses the second owner | EC-06, EC-21; GAP-2 |
| **AC-02.3** New lifter after 12 s idle: handover, previous lifter notified within 5 s | Must | Arbitration step 6; NOTIFICATION; long-poll; I6 `SESSION_ENDED` | One transaction ends the old session and opens the new one | EC-34, EC-35, EC-37 |
| **AC-02.4** Same lifter taps again: same session within 2 s | Must | Arbitration step 4 (`200`, `resumed: true`) | The server returns the caller's open session | — |
| **UC-02 A1** Lifter ends the session on purpose | Should | `POST /v1/sessions/{id}/end` reason `user`; Figure 3 Active → Ended | Ends at once and reports sets saved | — |
| **US-02** Coach sees per-rep speed for each athlete | Must | A2; REP; MEMBERSHIP; `GET /v1/teams/{id}/sets`; C6 coach page (2.6) | Per-rep rows filtered by team and date | GAP-1: no numeric accuracy yet |
| **US-03** Equipment manager sees low batteries and silent bars | Should | I6 `STATUS`; `POST /v1/rings/{id}/status`; RING_STATUS; `GET /v1/bars/status`; C6 bar page | Status on every connection; "check bar" after 7 days or under 20% | EC-03, EC-04 |
| **US-04** Every set stored in exactly one account | Must | SESSION partial unique index; SET_RECORD → SESSION foreign key; arbitration (2.5); `BIND` nonce; `bind_token` and `BIND_PEER` (2.2); `bound_at`; online-only session start (2.4) | The database cannot hold two open sessions on a bar, both rings are bound to the same session, and every set carries its session in its key | EC-12, EC-21, EC-24, EC-46, EC-47, EC-50, EC-51 |
| **NFR-01** Total weight within ±1.0 kg | Must | C1 Rev E amplifier with excitation reversal; A1; G3 calibration | Reversal cancels drift; calibration against a reference scale | GAP-9: sprint build drift unmeasured; GAP-10: position-independence bench test planned |
| **NFR-02** Timing budgets: connect 5 s, weight 1 s after still, summary 13 s, save 10 s, handover 5 s | Must | Computing on the ring (DL-5); paid always-on hosting (R9); long-poll (2.8) | No cold starts; small Bluetooth events; server answers in milliseconds | EC-23 |
| **NFR-03** Weeks per charge; sleep under 100 µA | Must | Figure 2 Sleep with wake on motion or NFC; C1 EN off; 60 s advertising timeout; DL-8 | The bar sleeps whenever idle | EC-04 |
| **NFR-04** Privacy: no stored passwords; staff see data by role only; one owner per set | Must | G1 (OpenID Connect); ACCOUNT `role`; `403 ROLE_NOT_ALLOWED`; G4 allowlist and hashed IDs | Identity is delegated; every staff query checks role | EC-28, EC-32, EC-44 |
| **NFR-05** Alerts by screen and vibration | Should | I7 alert patterns (2.4) | Every alert has a vibration pattern | — |
| **NFR-06** Sprint parts about $500; hosting about $15/month | Must | Off-the-shelf boards (X1); Render plan (D1 §6) | Parts list about $464 without final gauges; hosting about $14/month | — |
| **NFR-07** Survives drops and daily disinfectant wipes | Should | Impact gate (EC-09); foam-held cells; coated gauges | Firmware ignores shocks; hardware details in the Rev E blueprint | Gap: disinfectant resistance of PETG and TPU not tested |
| **NFR-08** Ring fits beside the J-hook | Must | Ring 20.5 mm with a 2.5 mm collar gap and a chamfer toward the hook | The ring takes about 20.5 mm of bar length beside the collar, and the chamfer guides it past the J-hook when the bar is racked | GAP-3: racks not measured |
| **NFR-09** No set lost when the phone or network fails | Must | C2 20-set buffer; PENDING_UPLOAD with 24 h retry; idempotent `set_id` | Two independent buffers, one on the bar and one on the phone; each set keeps its session in its key | EC-05, EC-17, EC-19, EC-49, EC-51 |
| **NFR-10** Security: TLS on every network link; tokens verified; no secrets in source | Must | HTTPS (Render); G1 middleware; G3 environment variables | Render serves the API over HTTPS only; G1 verifies every token's signature, issuer, audience and expiry; secrets live only in Render's environment settings, never in the repository | EC-32, EC-41 |

**Reverse check: every design element should trace to a requirement**

| Design element | Requirement behind it | Verdict |
|---|---|---|
| X5 fitness platform export (I14) | None; it came from the hidden stakeholder list, not a story | **Scope creep.** Removed from this term's plan; kept as phase 2. |
| Dynamic weighing as shear ÷ (g + a) | None directly; would support NFR-01 | Not built this term (Could). |
| Laser plate-detection sensor from the hardware review | None | Excluded from this design. |
| TEAM and MEMBERSHIP | US-02 | Kept. |
| RING_STATUS history | US-03 | Kept. |
| `POST /v1/client-logs` | NFR-09 (diagnosing lost sets) | Kept; small. |
| `INFO.protocol` byte and `/v1` paths | NFR-09 (mismatched firmware and app must fail safely) | Kept. |
| `GET /v1/config` | AC-01.5, AC-02.3 (app and server use the same thresholds) | Kept. |
| One-ring degraded mode | AC-01.1, NFR-09 | Kept. |
| A2 low-confidence speed flag | US-02 | Kept. |

---

## 5. Design rationale

These entries cover the significant D1 and D2 decisions. The D0 decision log (DL-1 to DL-8) is referenced, not repeated. **Changed by peer review** marks the decisions the review changed (section 6).

| # | Decision | Refs | Changed by peer review |
|---|---|---|---|
| R1 | We chose a **native Android app** for C4 over a Web Bluetooth page in Chrome because the browser shows a device picker on every new page and remembering devices is still behind an experimental flag on Android, which puts AC-01.2's 5 s target out of reach. We accepted the trade-off of no iOS support and two front-end technologies (Kotlin for C4, server pages for C6) because AC-01.2 is a Must and UC-01 already requires an Android phone. | D1 §6, GAP-4 | Not changed |
| R2 | We chose **PostgreSQL with a partial unique index** for "one open session per bar" over a document store with checks in application code because the database then enforces US-04 even when two phones race. We accepted the trade-off of a paid managed database and schema migrations because a wrong-account set is the one failure the privacy officer cannot accept. | D1 §2, DL-6 | Not changed |
| R3 | We chose **excitation reversal with still-window averaging** (A1) over a plain moving average or a Kalman filter because our SPICE drift case gave 2.44 kg of error without reversal and 0.03 kg with it. We accepted the trade-off of half the effective sample rate and an extra switch chip on the amplifier board because ±1.0 kg (AC-01.1) is impossible otherwise. | D1 A1, DL-1 | Not changed; evidence test added as GAP-10 (PR-04) |
| R4 | We chose **integrated vertical velocity with zero-velocity resets** (A2) over peak counting or a trained classifier because it gives per-rep speed (US-02) and its errors can be explained. We accepted the trade-off that speeds without a still moment for 8 s are marked low confidence because most sets pause at the top or the rack. | D1 A2, DL-5 | Not changed; evidence test added as GAP-10 (PR-04) |
| R5 | We chose a **client-built set key** (`barId-sessionId-setSeq`) for idempotent uploads over server-generated IDs with duplicate detection because the ring already stamps those values and link drops are expected (UC-01 E1). We accepted the trade-off of a key format shared by C2, C4 and C5 because changing it is a versioned, breaking change we would notice. After peer review, `setSeq` comes from the right ring only and is kept in flash, so both rings' events map to one set and a restart does not reuse a number (2.2, EC-48, EC-49). | D1 §2 S8 | **Changed (PR-02)** |
| R6 | We chose to let **the ring write a busy flag** to the NFC tag over having the server infer idleness from phone heartbeats because only the ring sees motion, and it still knows when the previous lifter's phone is offline. We accepted the trade-off that a modified app could fake the flag (GAP-2) because the nonce still proves presence and this is a campus prototype. | 2.3, 2.5 | Not changed |
| R7 | We chose to **require a bound session within 30 s** (new `bound_at`, `/bound` endpoint, sweeper) over trusting `POST /v1/sessions` alone because a copied tag URL could otherwise open a session from anywhere (EC-12). We accepted the trade-off of one more endpoint and a background job, and a revision to the D1 data model, because it closes a privacy hole for little code. After peer review, binding covers both rings (the left ring accepts only the right ring's `bind_token`), and a session can start only while C5 is reachable (2.2, 2.4, EC-46, EC-47, EC-50). | 2.5, EC-12, EC-24 | **Changed (PR-01, PR-03)** |
| R8 | We chose **long-polling plus a Bluetooth event** for "your session ended" over a push service such as Firebase Cloud Messaging because it adds no external account or dependency and meets the 5 s of AC-02.3 while the lifter is near the bar. We accepted the trade-off of one open request per active session because sessions are few and short. | 2.8 | Not changed |
| R9 | We chose **Render's paid always-on tier** over its free tier or a university VM because a free service sleeps after 15 minutes and takes about a minute to wake, which breaks the 10 s save budget. We accepted the trade-off of about $14 per month because it is well inside NFR-06 and removes server administration. | D1 §6 | Not changed |
| R10 | We chose to **record our corrections to D0 here instead of editing D0**: the rack-fit rule (GAP-3), the I2 rate and polarity line, the I6 packet size, and the I9 and I11 splits (2.11). The assignment allows D0 edits only for errors the review found, and these came from our own analysis. We accepted the trade-off that D0 still shows the old values because graders compare D0 with D2, and this table makes every change traceable. | 2.11, DL-2 | Not changed; the review raised none of these, so D0 is not edited |

---

## 6. Peer design review notes

The full notes, with action items, are in `Peer_Review_Notes.md` and are reproduced as the final section of the consolidated Assignment 4 PDF.

**Reviewers:** Jason Galanie (Local Study Assistant team) and Soham Das (UC Electric Race Car team). **Presenters for our team:** Tyler Beck and Colin Hill.

| ID | Criterion | Issue (raised by) | Action | Owner | Priority | Due | Applied in |
|---|---|---|---|---|---|---|---|
| PR-01 | Clarity / risk | How the left ring learns the nonce and how both rings are confirmed to belong to one bar (Jason Galanie, Local Study Assistant) | Define the two-ring bind path and one-ring behavior | Tyler | Must-fix | Week 8 | 2.2, EC-46, EC-47, R7 |
| PR-02 | Completeness / risk | Whether `set_seq` is per ring; differing rep counts, delayed events, ring restarts (Jason Galanie, Local Study Assistant) | Define event identity and matching; flag conflicting data | Colin | Must-fix | Week 8 | 2.2, 2.4, EC-48, EC-49, R5 |
| PR-03 | Completeness / risk | Starting a session offline; queued sets after a handover (Soham Das, UC Electric Race Car) | Require a connection to start; keep session identity on every set | Colin | Must-fix | Week 8 | 2.4, 2.5, EC-50, EC-51, R7 |
| PR-04 | Feasibility | No evidence yet for position-independent weighing or rep-speed accuracy (Jason Galanie, Local Study Assistant) | Prototype test with known loads and a rep-speed reference | Tyler | Worth considering | Week 9 | GAP-10 |
| PR-05 | Clarity | Set timers use different start points (Soham Das, UC Electric Race Car) | One timeline with a single start event and reset rules | Tyler | Worth considering | Week 9 | 2.12 (interim), GAP-11 |

**Criterion that drew the most feedback:** risk and clarity. The top issues were how both rings bind to one session (PR-01) and how their events become one reliable set (PR-02), because those paths decide how the system behaves when something goes wrong.

**Top two issues we raised while reviewing others** (for the Local Study Assistant team):

1. **Completeness / clarity (must-fix):** no defined path for setup to check that Ollama is running, list installed models and save ModelSettings (US-03, I1, I3, I6–I7).
2. **Completeness / risk (must-fix):** the search index and saved study items can go out of sync when a note or upload is edited or deleted (I4–I5).
