# Requirements Traceability Matrix

**Project:** Smart Barbell Load Cuffs · **Team:** Tyler Beck, Colin Hill · **Advisor:** Vesna Novak
**Rebuilt:** Dec 7, 2026, for the Final Design Report, section 3 · **Updated:** Dec 11, 2026 (NFR-01 set to ±10 kg)

## 1. Sources and versions

This matrix maps every active requirement ID to the components that satisfy it and to at least one test case. It was rebuilt from the versions below and checked both ways by a script: every requirement has a test, and every test traces back to a requirement.

| Document | Version | What it supplies |
|---|---|---|
| [Requirements Document](Week9_Requirements_Document.pdf) | 1.1 (Dec 2, 2026) | REQ, NFR and CON IDs, text, priority, source |
| [Technical Specification](Week9_Technical_Specification.pdf) | 1.1 (Dec 2, 2026) | Component mapping and design status (its section 6) |
| [Test Plan](../testing/Week10_Test_Plan.pdf) | 1.1 (Dec 2, 2026) | TC-001 to TC-064 and their run status |
| [D0](../design/D0_High_Level_Design.pdf), [D1](../design/D1_Detailed_Design.pdf), [D2](../design/D2_Detailed_Design.md) | Final | Component IDs and names, figures, algorithms, edge cases |
| [User Stories](../design/User_Stories.md) | Week 4 | US, UC and AC IDs in the Source column |

This matrix replaces the table in D2 section 4, which used the earlier acceptance-criterion IDs (AC-01.1 and so on). The Source column shows which acceptance criterion each REQ came from.

## 2. Components

Component names are the same in D0, D1, D2, the Technical Specification and the Test Plan.

| ID | Component | Purpose | Owner | Detail |
|---|---|---|---|---|
| C1 | Load sensing | Converts the shear strain in the bar on its side into a digital count (strain gauges and the Rev E bridge amplifier) | Tyler | D2 §2.1 |
| C2 | Ring firmware | Turns its ring's raw readings into timestamped weight, rep and speed events; one per ring | Tyler | D1 §3, D2 §2.2, [Fig. 2](../design/D2_Ring_State_Machine.png) |
| C3 | NFC sign-in tag | Gives a tapping phone the bar's identity and the current session nonce; right ring only | Tyler | D2 §2.3 |
| C4 | Lifter phone app | Builds each confirmed set for the signed-in lifter from both rings' events | Colin | D2 §2.4, [Fig. 3](../design/D2_App_Session_State_Machine.png) |
| C5 | Account service | Keeps the single authoritative record of sessions, sets and bar status | Colin | D1 §2 and §5, [Fig. 1](../design/D1_Data_Model.png), D2 §2.5 |
| C6 | Staff dashboard | Shows stored sets and bar status to signed-in staff according to their role | Colin | D2 §2.6 |
| G1 | Authentication | Google sign-in on the phone and token and role checks on every request | Colin | D2 §2.7 |
| G2 | Notifications | Tells a lifter's phone when their session ends | Colin | D2 §2.8 |
| G3 | Configuration and calibration | Shared thresholds and each ring's zero, slope and calibration date | Tyler | D2 §2.9 |
| G4 | Logging and health | Allowlisted request logs, `/healthz` and device health | Colin | D2 §2.10 |
| X1 to X5 | External systems | Ring MCU board, lifter's phone, identity provider, cloud platform, fitness platform | — | D0 |


## 3. Matrix: functional requirements

| Req ID | Requirement | Priority | Source | Components | Design elements | Test cases | Status |
|---|---|---|---|---|---|---|---|
| **REQ-01** | Side and total load per set, 0.1 kg resolution, still readings | Must | US-01, UC-01 step 4 | C1, C2, C5 | A1 side weight (D1 §3); I6 `WEIGHT`; SET_RECORD (D1 Fig. 1) | TC-001, TC-002, TC-003 | Designed; tests Not Run |
| **REQ-02** | Full reps counted in at least 19 of 20 sets | Must | US-01, AC-01.1 | C2 | A2 reps and speed (D1 §3); I6 `REP`, `SET_END` | TC-004, TC-005, TC-006 | Designed; tests Not Run |
| **REQ-03** | Mean and peak velocity within ±0.05 m/s | Should | US-02 | C2, C5 | A2 (D1 §3); REP entity (D1 Fig. 1) | TC-007, TC-008, TC-009 | Designed; tests Not Run |
| **REQ-04** | Session open and bar ID shown within 5 s of a tap | Must | US-01, AC-01.2 | C3, C4, C5 | Tag URL (D2 §2.3); app session (D2 Fig. 3, Fig. 4); `POST /v1/sessions` | TC-010, TC-011, TC-012 | Designed; tests Not Run |
| **REQ-05** | Confirmed set stored within 10 s; auto-confirm after 12 s idle | Must | US-01, AC-01.1, UC-02 E1 | C4, C5 | Upload worker (D2 §2.4); `POST /v1/sets`; SET_RECORD | TC-013, TC-014, TC-015 | Designed; tests Not Run |
| **REQ-06** | Next set logged without a new tap within 10 min of motion | Should | AC-01.3 | C2, C5 | SESSION (D1 Fig. 1); ring Bound state (D2 Fig. 2) | TC-016 | Designed; tests Not Run |
| **REQ-07** | Set kept across a Bluetooth drop and stored once; 20-set ring buffer | Must | AC-01.4, UC-01 E1 | C2, C4, C5 | Ring set buffer (D2 Fig. 5); I6 `STORED_SET`; idempotent `set_id` | TC-017, TC-018, TC-019 | Designed; tests Not Run |
| **REQ-08** | Imbalance warning within 2 s when sides differ by more than 2.5 kg | Should | AC-01.5 | C4, G3 | Set assembly (D2 §2.4); `GET /v1/config` | TC-020, TC-021 | Designed; tests Not Run |
| **REQ-09** | Lifter can correct the rep count; both counts kept | Could | UC-01 A2 | C4, C5 | App Review state (D2 Fig. 3); SET_RECORD `reps_measured`, `reps_saved` | TC-022 | Designed; tests Not Run |
| **REQ-10** | Session ends 10:00 to 10:30 after last motion; sets saved shown | Must | US-04, AC-02.1 | C2, C5 | Ring Ending state (D2 Fig. 2); session sweeper (D2 §2.5) | TC-023, TC-024, TC-025 | Designed; tests Not Run |
| **REQ-11** | Other lifter's tap refused with "bar in use" within 2 s while idle < 12 s | Must | US-04, AC-02.2 | C3, C5 | Tag busy flag (D2 §2.3); session arbitration step 5 (D2 §2.5); 409 `BAR_IN_USE` | TC-026, TC-027, TC-028, TC-031 | Designed; tests Not Run |
| **REQ-12** | Handover after 12 s idle; previous lifter notified within 5 s | Must | US-04, AC-02.3 | C2, C5, G2 | Session arbitration step 6 (D2 §2.5); NOTIFICATION (D2 §2.8); I6 `SESSION_ENDED` | TC-029, TC-030, TC-031 | Designed; tests Not Run |
| **REQ-13** | Owner's re-tap resumes the session within 2 s | Should | AC-02.4 | C5 | Session arbitration step 4 (D2 §2.5) | TC-032 | Designed; tests Not Run |
| **REQ-14** | Lifter can end their own session | Should | UC-02 A1 | C4, C5 | `POST /v1/sessions/{id}/end` | TC-033 | Designed; tests Not Run |
| **REQ-15** | Coach sees per-rep velocity for assigned teams, up to 31 days | Should | US-02 | C5, C6 | Staff dashboard (D2 §2.6); `GET /v1/teams/{id}/sets`; MEMBERSHIP | TC-034, TC-035 | Designed; tests Not Run |
| **REQ-16** | Equipment manager sees battery, last report and faults; stale or low bars flagged | Should | US-03 | C5, C6 | Staff dashboard; `GET /v1/bars/status`; RING_STATUS | TC-036, TC-037 | Designed; tests Not Run |
| **REQ-17** | Calibration date shown; warning after 30 days | Could | UC-01 precondition 3 | C2, C5, G3 | Calibration (D2 §2.9); C2_CAL_RECORD; RING `cal_date` | TC-038 | Designed; tests Not Run |

## 4. Matrix: non-functional requirements

| Req ID | Requirement | Priority | Source | Components | Design elements | Test cases | Status |
|---|---|---|---|---|---|---|---|
| **NFR-01** | Total load within ±10 kg of a reference scale, 20 to 200 kg (±5.0 kg per side); value set Dec 11, 2026, see note 1 | Must | AC-01.1 | C1, C2, G3 | Rev E amplifier with excitation reversal; A1; calibration (D2 §2.9) | TC-039, TC-040, TC-041 | Designed; tests Not Run |
| **NFR-02** | Weight in 1 s, summary in 13 s, API p95 under 500 ms | Should | UC-01 steps 4 and 8, AC-01.1 | C2, C5, X4 | On-ring computing (D0 DL-5); always-on hosting (D2 R9) | TC-042, TC-043 | Designed; tests Not Run |
| **NFR-03** | Ring sleeps at rest, under 100 µA, 14 days per charge | Should | AC-02.1, D0 DL-8, advisor review | C1, C2 | Ring Sleep state (D2 Fig. 2); C1 EN off | TC-044, TC-045 | Designed; tests Not Run |
| **NFR-04** | No wrong-account sets; staff role checks; no passwords | Must | US-04 | C5, G1 | Partial unique index (D1 §2); arbitration (D2 §2.5); G1 (D2 §2.7) | TC-046, TC-047, TC-048 | Designed; tests Not Run |
| **NFR-05** | Every alert as text and vibration | Should | UC-01 E2 | C4 | I7 screens and vibration (D2 §2.4) | TC-049 | Designed; tests Not Run |
| **NFR-07** | Survives 20 drops and 30 disinfectant wipes | Should | Custodial stakeholder | C1, C2, ring housing (see note 2) | Impact gate (EC-09); cell cradle; coated gauges; ring housing (Week 8 task T6) | TC-050, TC-051 | Planned; tests Not Run |
| **NFR-08** | Ring at most 21 mm beside the J-hook (limit being reduced, AQ-7) | Must | D0 DL-2, D2 GAP-3 | Ring housing (see note 2) | Ring housing (Week 8 task T6); D2 GAP-3 | TC-052, TC-053, TC-054 | Designed; tests Not Run |
| **NFR-09** | Zero lost or duplicated sets across 50 drops and 24 h offline | Must | AC-01.4, UC-01 E1 | C2, C4, C5 | Ring buffer; app PENDING_UPLOAD (D2 Fig. 5); `set_id` key | TC-055, TC-056, TC-057 | Designed; tests Not Run |
| **NFR-10** | TLS 1.2+, tokens expire within 1 h, no secrets in git | Must | US-04, CON-05 | G1, G3, X4 | G1 (D2 §2.7); environment variables (D2 §2.9); Render HTTPS | TC-058, TC-059, TC-060 | Designed; TC-060 Pass (Nov 23, 2026), others Not Run |
| **NFR-11** | First-time lifter reaches a saved set within 2 min, 4 of 5 | Should | US-01 | C4, C3 | App flow (D2 Fig. 3, Fig. 4); sticker on the bar | TC-061, TC-062 | Planned; tests Not Run |

## 5. Constraints

Constraints are not requirements, but the specification traces them too, so they are kept here.

| ID | Constraint | Components | Design elements | Test cases | Status |
|---|---|---|---|---|---|
| **CON-01** | Budget: about $500 hardware, about $15/month hosting | X1, X4 | Off-the-shelf XIAO board; Render plan (D1 §6) | TC-063 | Designed |
| **CON-02** | Two members, two semesters, Expo demo | C5, C6 | Single backend; reused libraries (D1 §4); Week 8 plan | — (verified by Week 8 plan reviews) | Designed |
| **CON-03** | Our Rev E bar; standard 45 lb and 25 lb plates; racks unmodified | C1, ring housing | Gauges bonded to our bar (D0 DL-1); ring housing | TC-064 | Designed |
| **CON-04** | Android phones | C4 | Native Android app (D1 §6) | TC-010, TC-011, TC-012 | Designed |
| **CON-05** | University privacy rules; no stored passwords | G1, C5, G4 | G1; role checks; log allowlist (D2 §2.10) | TC-046, TC-047, TC-048 | Designed |
| **CON-06** | Safety: protected cells, nothing in the grip | C1, ring housing | Rings outboard of the grip (D0 DL-2); cell cradle | TC-050 | Designed |
| **CON-07** | Chalk, sweat, disinfectant; no floor charging stand | Ring housing, C1 | Plugged USB-C; coated gauges (D2 §2.9, R10) | TC-051 | Planned |
| **CON-08** | Bluetooth LE only, small battery | C2, C4 | Sleep-first firmware; phone as gateway (D0 DL-5, DL-8) | TC-044, TC-045 | Designed |

## 6. Not designed this release

| ID | Item | Priority | Reason |
|---|---|---|---|
| REQ-18 | Export to a fitness platform | Won't | Not designed; X5 and I14 are placeholders (D0) |
| REQ-19 | iOS app | Won't | Not designed (CON-04) |
| NFR-06 | Withdrawn in Requirements v0.2; moved to CON-01 | — | ID not reused |

## 7. Reverse check: every test case traces back

Each of the 64 test cases in the test plan maps to at least one requirement or constraint above.

| Test cases | Traces to |
|---|---|
| TC-001 to TC-003 | REQ-01 |
| TC-004 to TC-006 | REQ-02 |
| TC-007 to TC-009 | REQ-03 |
| TC-010 to TC-012 | REQ-04, CON-04 |
| TC-013 to TC-015 | REQ-05 |
| TC-016 | REQ-06 |
| TC-017 to TC-019 | REQ-07 |
| TC-020 to TC-021 | REQ-08 |
| TC-022 | REQ-09 |
| TC-023 to TC-025 | REQ-10 |
| TC-026 to TC-028 | REQ-11 |
| TC-029 to TC-030 | REQ-12 |
| TC-031 | REQ-11, REQ-12 |
| TC-032 | REQ-13 |
| TC-033 | REQ-14 |
| TC-034 to TC-035 | REQ-15 |
| TC-036 to TC-037 | REQ-16 |
| TC-038 | REQ-17 |
| TC-039 to TC-041 | NFR-01 |
| TC-042 to TC-043 | NFR-02 |
| TC-044 to TC-045 | NFR-03, CON-08 |
| TC-046 to TC-048 | NFR-04, CON-05 |
| TC-049 | NFR-05 |
| TC-050 | NFR-07, CON-06 |
| TC-051 | NFR-07, CON-07 |
| TC-052 to TC-054 | NFR-08 |
| TC-055 to TC-057 | NFR-09 |
| TC-058 to TC-060 | NFR-10 |
| TC-061 to TC-062 | NFR-11 |
| TC-063 | CON-01 |
| TC-064 | CON-03 |

**Coverage:** 27 of 27 active requirements (13 Must) map to at least one component and at least one test case; every Must requirement has at least three. All 64 test cases trace back to a requirement or constraint. No orphans in either direction.

## 8. Reconciliation notes

What was changed while rebuilding, and what still needs a team decision.

**Changed in this matrix**

- **TC-031** tests both the 11 s refusal and the 13 s handover, and the test plan labels it REQ-11 and REQ-12. The specification listed it only under REQ-12; it now appears under both.
- **Status** combines the specification's design status with the test plan's run status. Every case is Not Run except TC-060 (no secrets in git history), which passed on Nov 23, 2026.
- **D2 section 4** is superseded by this matrix, as noted in section 1.

**Needs a team decision before the report is final**

1. **NFR-01 accuracy is now ±10 kg (decided Dec 11, 2026).** This matrix, the test plan v1.1, the slide deck and the abstract agree on ±10 kg total (±5.0 kg per side). Still to bring in line: the Requirements Document v1.1 and the Technical Specification v1.1 matrix still say ±1.0 kg; TC-016 expects a ±1.0 kg step; the Week 8 plan's M5 check says ±1.0 kg; the Week 3 constraints essay targets about ±2.5 lb; and the REQ-08 imbalance threshold (2.5 kg) is smaller than the ±5.0 kg per-side tolerance, so it should be raised or justified.
2. **"Ring housing" is used like a component but is not one.** NFR-07, NFR-08, CON-03, CON-06 and CON-07 are met by the ring housing (Week 8 task T6), but D0, D1 and D2 list no housing component. Either add it to D0 and D2 (for example as C7, owner Tyler) or state that it is part of C1.
3. **AQ-1 and AQ-7 are past their dates.** Both were due at M2 on Dec 4, 2026, and M2 has moved to the spring. Give them new dates in the Requirements Document.
4. **Files the documents point to are not in the repository.** The Requirements Document and the specification link `Design_Diagrams/`, `Technical_Specification.md`, `Test_Plan.md`, `D0_Block_Diagram.svg`, `D0_Data_Flow.svg`, `analysis/spice/` and `test-logs/`. D1 and D2 mention `figures/`. D2 Figures 4 and 5 (`D2_Tap_To_Session_Error_Paths.png`, `D2_Data_Model.png`) are still missing. Commit them or change the references to the PDFs that are here.
