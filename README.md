# Smart Barbell Load Cuffs: Final Design Report

**CS 5001 Senior Design, Fall 2026** · University of Cincinnati
**Team:** Tyler Beck, Colin Hill · **Advisor:** Dr. Vesna Novak

> **Goal:** log every set's weight, reps and bar speed to the right lifter's account automatically, starting from one phone tap on the bar.

## Table of contents

1. [Team Names and Project Abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

### Repository layout

| Folder | Contents |
|---|---|
| [`docs/design/`](docs/design/) | User stories, D0, D1 and D2 designs and their figures, Week 7 peer review notes |
| [`docs/requirements/`](docs/requirements/) | Requirements Document, Technical Specification, traceability matrix |
| [`docs/planning/`](docs/planning/) | Week 8 task list, milestones and effort plan |
| [`docs/testing/`](docs/testing/) | Week 10 test plan (TC-001 to TC-064) |
| [`docs/ethics/`](docs/ethics/) | Week 3 constraints essay, Week 11 ethics statement |
| [`Presentation/`](Presentation/) | Fall Design Presentation decks, advisor feedback, run sheet |
| [`notebooks/`](notebooks/) | One design notebook per member |
| [`bios/`](bios/) | Biography source files and photos |

---

## 1. Team Names and Project Abstract

| Role | Name | Email |
|---|---|---|
| Team member: hardware and firmware lead | Tyler Beck | becktc@mail.uc.edu |
| Team member: app, server and test lead | Colin Hill | hill4ci@mail.uc.edu |
| Faculty advisor | Dr. Vesna Novak | novakdn@ucmail.uc.edu |

**Abstract** (394 ASCII characters)

Smart Barbell Load Cuffs log every set's weight, reps and bar speed to the right lifter automatically. Two sensor rings on an instrumented Olympic bar weigh each side with strain gauges and count reps with a motion sensor. A lifter taps an Android phone on the bar to start a session, and the app saves each confirmed set to their account. Goals: +/-10 kg, a session in 5 s, 14 days per charge.

---

## 2. Project Description

**Problem.** Cardio equipment and smart watches track distance, pace and heart rate automatically. Lifting has nothing comparable: in a campus gym, lifters type sets into a phone or count reps in their heads between lifts, and much of that data is lost.

**What we are building.** Two identical sensor rings clamp just inside the collars of our instrumented Rev E Olympic bar. Shear strain gauges bonded to the bar measure the load on each side, and each ring's motion sensor counts reps and measures bar speed. A lifter taps an Android phone on the right ring (NFC) to open a session; the rings stream to the app over Bluetooth LE, and the app saves each confirmed set to the lifter's account on our server. Coaches see per-rep bar speed for their athletes, and the equipment manager sees battery and fault status for every bar.

**Architecture (three tiers).**

| Tier | Components | Technology |
|---|---|---|
| On the bar | C1 Load sensing, C2 Ring firmware, C3 NFC sign-in tag | Seeed XIAO nRF52840 Sense, Rev E amplifier (ADA4528-2, excitation reversal), HX711, C++ on the Arduino nRF52 core |
| In the lifter's pocket | C4 Lifter phone app | Native Android (Kotlin), Nordic Android-BLE-Library, AppAuth with Google sign-in |
| In the cloud | C5 Account service, C6 Staff dashboard, G1 to G4 | Python 3.12, FastAPI, PostgreSQL 16, server-rendered dashboard, hosted on Render |

**Scope.** In scope for CS 5002 (spring 2027): two rings on our bar, the Android app, the account service and the staff dashboard, demonstrated at the Expo on April 22, 2027. Out of scope this release: fitness-platform export (REQ-18), an iOS app (REQ-19), Wi-Fi on the ring, rack sensors and exercise recognition.

**Stakeholders.** Recreational lifters and strength coaches (primary); the rec center equipment manager and floor staff (secondary); the university data privacy officer, custodial staff and downstream fitness apps (hidden).

**Full documents**

- [Requirements Document v1.1](docs/requirements/Week9_Requirements_Document.pdf): 17 functional requirements (REQ), 10 active non-functional requirements (NFR), 8 constraints (CON), glossary, open questions
- [Technical Specification v1.1](docs/requirements/Week9_Technical_Specification.pdf): interfaces I1 to I14, API endpoints, JSON and database schemas, technology stack and justification

---

## 3. User Stories and Design Diagrams

### User stories

Full stories, the stakeholder map, use cases UC-01 and UC-02, and Given/When/Then acceptance criteria are in [User_Stories.md](docs/design/User_Stories.md).

| ID | Stakeholder | Story (short form) |
|---|---|---|
| US-01 | Recreational lifter | Each set's weight and reps recorded without typing, so rest time stays rest time |
| US-02 | Strength coach | Every rep's bar speed for each athlete, to adjust load in the same session |
| US-03 | Equipment manager | Know which bars have low batteries or have stopped reporting, before opening |
| US-04 | University data privacy officer | A session on a shared bar ends when the lifter stops or someone else signs in, so no set lands in the wrong account |

### Conventions

**Diagram legend** (printed on every D0 diagram): white box with a solid blue border and tag C# is a component we build; grey dashed box with tag X# is an external system we depend on; a light dashed region is a platform boundary; yellow rounded boxes are people; brown boxes are physical objects; solid arrows are one-way data; double arrows are request and reply; brown dotted arrows are physical force; grey dashed arrows are planned for phase 2. On the data-flow diagram, P# is a process, D# a data store, and red boxes are timing budgets set by a requirement.

**ID prefixes** used across every document:

| Prefix | Meaning | Defined in |
|---|---|---|
| US, UC, AC | User story, use case, acceptance criterion | User_Stories.md |
| C, G, X | Component we build, glue component, external system | D0, D2 |
| I | Interface between two components | D0 part 4, Technical Specification §3 |
| A, R, DL | Algorithm, design rationale, D0 design decision | D1, D2, D0 |
| EC, GAP | Edge case, known gap | D2 |
| REQ, NFR, CON | Functional requirement, non-functional requirement, constraint | Requirements Document |
| AQ | Assumption or open question | Requirements Document §9 |
| TC | Test case | Test Plan |
| T, M, RK | Task, milestone, risk | Week 8 plan |

### D0: High-level design

Block diagram: the six components we build (C1 to C6) and the external systems around them.

![D0 block diagram](docs/design/D0_Block_Diagram.png)

Data flow: Flow A runs once per set; Flow B runs once per lifter per bar.

![D0 data-flow diagram](docs/design/D0_Data_Flow.png)

Full D0 with the component responsibility and interface tables: [D0_High_Level_Design.pdf](docs/design/D0_High_Level_Design.pdf)

### D1: Detailed design

Account service data model (D1 Figure 1):

![D1 data model](docs/design/D1_Data_Model.png)

Full D1 with algorithms A1 (side weight) and A2 (reps and speed), Bluetooth message formats and the technology choices: [D1_Detailed_Design.pdf](docs/design/D1_Detailed_Design.pdf)

### D2: Component design

Ring firmware state machine (D2 Figure 2):

![D2 ring firmware state machine](docs/design/D2_Ring_State_Machine.png)

Phone app session state machine (D2 Figure 3):

![D2 phone app session state machine](docs/design/D2_App_Session_State_Machine.png)

Full D2 with every component's data model, behavior and interface, the edge cases EC-01 to EC-51 and the design rationale: [D2_Detailed_Design.md](docs/design/D2_Detailed_Design.md). The Week 7 peer review that changed D2 is in [Peer_Review_Notes.md](docs/design/Peer_Review_Notes.md).

### Components

| ID | Component | Purpose | Owner |
|---|---|---|---|
| C1 | Load sensing | Converts the shear strain in the bar on its side into a digital count | Tyler |
| C2 | Ring firmware | Turns its ring's raw readings into timestamped weight, rep and speed events | Tyler |
| C3 | NFC sign-in tag | Gives a tapping phone the bar's identity and current session nonce (right ring only) | Tyler |
| C4 | Lifter phone app | Builds each confirmed set for the signed-in lifter from both rings' events | Colin |
| C5 | Account service | Keeps the single authoritative record of sessions, sets and bar status | Colin |
| C6 | Staff dashboard | Shows stored sets and bar status to signed-in staff according to their role | Colin |
| G1 | Authentication | Google sign-in on the phone; token and role checks on every request | Colin |
| G2 | Notifications | Tells a lifter's phone when their session ends | Colin |
| G3 | Configuration and calibration | Shared thresholds and each ring's zero, slope and calibration date | Tyler |
| G4 | Logging and health | Allowlisted request logs, `/healthz` and device health | Colin |

### Requirements, specification and tests

- [Requirements Document v1.1](docs/requirements/Week9_Requirements_Document.pdf)
- [Technical Specification v1.1](docs/requirements/Week9_Technical_Specification.pdf)
- [Test Plan v1.1](docs/testing/Week10_Test_Plan.pdf): 64 test cases; the cycle passes when every Must case passes and at least 80% of Should cases pass

### Traceability matrix

Every active requirement maps to at least one component and at least one test case, and every test case traces back to a requirement or constraint. No orphans in either direction; every Must requirement has at least three test cases. Full matrix with design elements, sources, constraints, the reverse check and the reconciliation notes: [Traceability_Matrix.md](docs/requirements/Traceability_Matrix.md).

| Req ID | Requirement | Priority | Components | Test cases | Status |
|---|---|---|---|---|---|
| REQ-01 | Side and total load per set, 0.1 kg resolution, still readings | Must | C1, C2, C5 | TC-001, TC-002, TC-003 | Designed; tests Not Run |
| REQ-02 | Full reps counted in at least 19 of 20 sets | Must | C2 | TC-004, TC-005, TC-006 | Designed; tests Not Run |
| REQ-03 | Mean and peak velocity within ±0.05 m/s | Should | C2, C5 | TC-007, TC-008, TC-009 | Designed; tests Not Run |
| REQ-04 | Session open and bar ID shown within 5 s of a tap | Must | C3, C4, C5 | TC-010, TC-011, TC-012 | Designed; tests Not Run |
| REQ-05 | Confirmed set stored within 10 s; auto-confirm after 12 s idle | Must | C4, C5 | TC-013, TC-014, TC-015 | Designed; tests Not Run |
| REQ-06 | Next set logged without a new tap within 10 min of motion | Should | C2, C5 | TC-016 | Designed; tests Not Run |
| REQ-07 | Set kept across a Bluetooth drop and stored once; 20-set ring buffer | Must | C2, C4, C5 | TC-017, TC-018, TC-019 | Designed; tests Not Run |
| REQ-08 | Imbalance warning within 2 s when sides differ by more than 2.5 kg | Should | C4, G3 | TC-020, TC-021 | Designed; tests Not Run |
| REQ-09 | Lifter can correct the rep count; both counts kept | Could | C4, C5 | TC-022 | Designed; tests Not Run |
| REQ-10 | Session ends 10:00 to 10:30 after last motion; sets saved shown | Must | C2, C5 | TC-023, TC-024, TC-025 | Designed; tests Not Run |
| REQ-11 | Other lifter's tap refused with "bar in use" within 2 s while idle < 12 s | Must | C3, C5 | TC-026, TC-027, TC-028, TC-031 | Designed; tests Not Run |
| REQ-12 | Handover after 12 s idle; previous lifter notified within 5 s | Must | C2, C5, G2 | TC-029, TC-030, TC-031 | Designed; tests Not Run |
| REQ-13 | Owner's re-tap resumes the session within 2 s | Should | C5 | TC-032 | Designed; tests Not Run |
| REQ-14 | Lifter can end their own session | Should | C4, C5 | TC-033 | Designed; tests Not Run |
| REQ-15 | Coach sees per-rep velocity for assigned teams, up to 31 days | Should | C5, C6 | TC-034, TC-035 | Designed; tests Not Run |
| REQ-16 | Equipment manager sees battery, last report and faults; stale or low bars flagged | Should | C5, C6 | TC-036, TC-037 | Designed; tests Not Run |
| REQ-17 | Calibration date shown; warning after 30 days | Could | C2, C5, G3 | TC-038 | Designed; tests Not Run |
| NFR-01 | Total load within ±10 kg of a reference scale, 20 to 200 kg (±5.0 kg per side) | Must | C1, C2, G3 | TC-039, TC-040, TC-041 | Designed; tests Not Run |
| NFR-02 | Weight in 1 s, summary in 13 s, API p95 under 500 ms | Should | C2, C5, X4 | TC-042, TC-043 | Designed; tests Not Run |
| NFR-03 | Ring sleeps at rest, under 100 µA, 14 days per charge | Should | C1, C2 | TC-044, TC-045 | Designed; tests Not Run |
| NFR-04 | No wrong-account sets; staff role checks; no passwords | Must | C5, G1 | TC-046, TC-047, TC-048 | Designed; tests Not Run |
| NFR-05 | Every alert as text and vibration | Should | C4 | TC-049 | Designed; tests Not Run |
| NFR-07 | Survives 20 drops and 30 disinfectant wipes | Should | C1, C2, ring housing | TC-050, TC-051 | Planned; tests Not Run |
| NFR-08 | Ring at most 21 mm beside the J-hook (limit being reduced, AQ-7) | Must | Ring housing | TC-052, TC-053, TC-054 | Designed; tests Not Run |
| NFR-09 | Zero lost or duplicated sets across 50 drops and 24 h offline | Must | C2, C4, C5 | TC-055, TC-056, TC-057 | Designed; tests Not Run |
| NFR-10 | TLS 1.2+, tokens expire within 1 h, no secrets in git | Must | G1, G3, X4 | TC-058, TC-059, TC-060 | Designed; TC-060 Pass (Nov 23, 2026), others Not Run |
| NFR-11 | First-time lifter reaches a saved set within 2 min, 4 of 5 | Should | C4, C3 | TC-061, TC-062 | Planned; tests Not Run |

REQ-18 (fitness export) and REQ-19 (iOS app) are Won't for this release and are not designed; NFR-06 was withdrawn and moved to CON-01. All test cases are Not Run except TC-060, which passed on Nov 23, 2026.

---

## 4. Project Tasks and Timeline

Fifteen tasks (T1 to T15), eight led by Tyler and seven by Colin, with three-point estimates totaling **284 planned hours: Tyler 139 h (49%), Colin 145 h (51%)**. Full task list, schedule, effort matrix and risk register: [Week8_Task_List_and_Plan.pdf](docs/planning/Week8_Task_List_and_Plan.pdf).

| Milestone | What it demonstrates | Planned date | Status (Dec 11, 2026) |
|---|---|---|---|
| M1 | Bench rig reads a known load: one side reports a 20 kg plate within ±2 kg over 10 cycles | Nov 24, 2026 | In progress: rig built, 10-cycle test not finished |
| M2 | Server live; printed ring housing fits the real bar and rack | Dec 4, 2026 | Not started; moved to the spring term |
| M3 | Ring and server each work alone | Jan 29, 2027 | Planned |
| M4 | Tap to session, end to end | Feb 17, 2027 | Planned |
| M5 | Working prototype: a set logged automatically from tap to account | Mar 6, 2027 | Planned |
| M6 | Speed validated; dashboard live | Mar 26, 2027 | Planned |
| M7 | All Must tests pass | Apr 9, 2027 | Planned |
| M8 | Pilot complete with real lifters and a coach | Apr 16, 2027 | Planned |
| M9 | Expo demonstration | Apr 22, 2027 | Planned |

### Readiness for CS 5002

**Least certain design element: weighing accuracy.** No measurement yet shows that shear strain gauges bonded to our bar give a side weight that holds up across bar roll, tilt, plate type and warm-up (peer review item PR-04, D2 GAP-10). The SPICE analysis shows excitation reversal cuts simulated drift error from 2.44 kg to 0.03 kg, but that is a simulation.

**Plan to resolve it.** Finish M1 first: the bench rig must read a 20 kg plate within ±2 kg over 10 logged cycles. Then run the weighing cases at M5 (March 6): TC-039 accuracy across 20 to 183 kg, TC-040 drift over 60 minutes, TC-041 bar roll and tilt, and TC-064 mixed plate types, against the ±10 kg goal (NFR-01).

**Other open items:** the ring width after the advisor review (AQ-7, NFR-08) and the rec center rack clearance (AQ-1) both move with M2 to the spring.

---

## 5. ABET Concerns Essay

**Constraints essay** (Week 3): [Constraints_Essay.md](docs/ethics/Constraints_Essay.md)

- **Economic:** the essay estimated $600 to $1,500 in total, with the shear strain gauges among the largest costs; the Requirements Document later set the hardware budget at about $500 and hosting at about $15 a month (CON-01). A free-tier database was planned, and bumper plates are borrowed from the gym for testing.
- **Security:** workout sets are tied to individual accounts. Account information stays on the phone, not on the cuff, and the phone sends workout data to the cloud over HTTPS. The NFC tap link expires, so an old link cannot be reused to start another lifter's session.
- **Ethical:** the system must not present inaccurate weights as reliable results, so calibration and post-drop checks are part of the design. Lower-cost prototype materials are used now, with the durable enclosure reserved for the final version.
- **Professional:** bonding strain gauges and calibrating across loading conditions needs engineering and lab practice, not only software skills.

**Ethics statement** (Week 11): [Week11_Ethics_Statement.pdf](docs/ethics/Week11_Ethics_Statement.pdf) covers the data the system collects and who can see it, the security self-audit of the deployed service, licensing of the libraries we use, and both members' signed statement.

**AI-use disclosure.** As recorded in section 5 of the ethics statement, the team used Claude (Anthropic) for explanations, simulation scripts, parts research, illustrations and drafting of documents and slides; the team made the design decisions and verified every output. This report was also assembled with Claude's help: it reorganized the repository, rebuilt the traceability matrix from the Week 9 and Week 10 documents, and drafted this README from the committed documents. Both members reviewed it before submission.

---

## 6. PPT Slideshow

The Fall Design Presentation, revised after the advisor review:

- **Final deck:** [SmartBarbellLoadCuffs_Presentation_Final.pdf](Presentation/SmartBarbellLoadCuffs_Presentation_Final.pdf) ([PPTX](Presentation/SmartBarbellLoadCuffs_Presentation_Final.pptx)): 10 timed slides plus backup slides with D1 and D2
- **Run sheet and rehearsal script:** [Run_Sheet.md](Presentation/Run_Sheet.md): speakers, timing, hand-off, anticipated questions
- **Draft deck and advisor feedback (Week 12):** [Week12_Presentation.pdf](Presentation/Week12_Presentation.pdf), [Advisor_Feedback.md](Presentation/Advisor_Feedback.md)
- **Deck version the advisor reviewed:** [Barbell_Load_Cuff_Blueprint.html](Presentation/Barbell_Load_Cuff_Blueprint.html)

---

## 7. Self-Assessment Essays

### Tyler Beck

> **TO BE COMPLETED by Tyler Beck:** self-assessment essay.

### Colin Hill

This semester I moved from writing features inside an existing codebase, as I did on co-op, to designing a system from nothing and owning its software side end to end. As test lead I learned to write requirements that can actually be tested: every Must requirement in our plan has at least three test cases, including an edge or failure case, and writing those cases often exposed gaps in the design itself. I also learned to treat outside review as input rather than criticism; the two peer-review items I owned changed my designs for the better.

The decision I am proudest of is how the app keeps sets with the right lifter. After the peer review I defined how both rings' events are matched into one set by the right ring's set number instead of arrival order, required a network connection to start a session, and made every queued set carry its session ID (PR-02 and PR-03). Together with the server allowing only one open session per bar, this protects our privacy story: a set recorded offline or uploaded hours later still lands in the right account. The decision I would make differently is my schedule. I planned the server data model and Google sign-in (T7 and T9) for the end of the fall, made only minimal progress on T7, and T9 has not started, so M2 slipped to the spring. I should have started the server work earlier, in parallel with the documents.

The least certain part of our design is weighing accuracy. Our goal is total load within ±10 kg, but there is no bench measurement yet showing that strain gauges bonded to our bar hold that across bar roll, tilt, plate type and warm-up; the SPICE result is only a simulation. The plan is to finish the M1 bench test first (a 20 kg plate within ±2 kg over 10 cycles), then run the weighing test cases TC-039 to TC-041 at the M5 prototype on March 6. On my side, the 5-second tap-to-session target is also unproven until the app exists, and I will measure it at M4.

---

## 8. Professional Biographies

### Tyler Beck

<img src="bios/tyler_beck.jpg" alt="Tyler Beck" width="160">

**Email:** becktc@mail.uc.edu

Hello! My name is Tyler Beck and I am a 5th year Computer Science student at the University of Cincinnati. Some projects I've worked on include a Python stock tracker, a custom ML location service model, and many others.

I have over 2 years working for Siemens as an AI Engineer. For my job we would create LLM models to facilitate translation duties and refine language processing. The main tools I used were Java, Azure and SQL.

With my partner, we have discussed doing a capstone project based around a user having an easier time logging in their workouts. This capstone would be a physical device/attire which the user would use to help automate the logging process for their workouts.

### Colin Hill

<img src="bios/colin_hill.jpg" alt="Colin Hill" width="160">

**Email:** hill4ci@mail.uc.edu

Hello! My name is Colin Hill and I am a 5th year Computer Science student at the University of Cincinnati. I've had a couple projects under my belt including an EV3 Mindstorm Project, an Augmented Reality Distance Measuring App, a Blogging Site, as well as an Automated Pill Dispenser. These projects were done with various programming languages that I have grown accustomed to over the years including Java, Python, C++, and JavaScript.

I have over a year's worth of experience working on co-op, starting back in May of 2025 and ending in August of 2026. This experience was mainly with a company called Discount Drug Mart, where I worked on their Software Development Team. The work I did consisted of adding new features or fixing bugs in the software that the Drug Mart employees were already using (Sales, Receiving, Pharmacy, etc.). The codebase mainly worked with Java's Web Servlets and other web development languages. This co-op has increased my proficiency in Java, SQL, HTML/CSS, and JavaScript.

With my partner, we have discussed doing a capstone project based around a user having an easier time logging in their workouts. This capstone would be a physical device/attire which the user would use to help automate the logging process for their workouts.

---

## 9. Budget

**Expenses to date: about $300.** These are the sensor and ring parts: the IMU, the strain gauges, the charging port and related components. The barbell for our instrumented Rev E bar has not been bought yet.

| Item | Status | Cost to date |
|---|---|---|
| Sensor and ring parts (IMU, strain gauges, charging port and related components) | Purchased | about $300 |
| Barbell for the instrumented Rev E bar | Not yet purchased | $0 |
| Hosting (Render web service and database, about $14/month planned) | Not yet started (M2 moved to spring) | $0 |
| **Total** | | **about $300** |

**Donated items:** none to date.

The planned limits are about $500 for hardware and about $15 per month for hosting (CON-01), which leaves about $200 of the hardware budget for the barbell and remaining parts.

---

## 10. Appendix

### References

**Project documents** (all in this repository)

- [User Stories and Use Cases](docs/design/User_Stories.md) · [D0](docs/design/D0_High_Level_Design.pdf) · [D1](docs/design/D1_Detailed_Design.pdf) · [D2](docs/design/D2_Detailed_Design.md)
- [Requirements Document](docs/requirements/Week9_Requirements_Document.pdf) · [Technical Specification](docs/requirements/Week9_Technical_Specification.pdf) · [Traceability Matrix](docs/requirements/Traceability_Matrix.md)
- [Task List and Plan](docs/planning/Week8_Task_List_and_Plan.pdf) · [Test Plan](docs/testing/Week10_Test_Plan.pdf)
- [Constraints Essay](docs/ethics/Constraints_Essay.md) · [Ethics Statement](docs/ethics/Week11_Ethics_Statement.pdf)

**Hardware and software we build on**

- Seeed Studio XIAO nRF52840 Sense: https://wiki.seeedstudio.com/XIAO_BLE/
- Analog Devices ADA4528-2 amplifier: https://www.analog.com/en/products/ada4528-2.html
- Texas Instruments TS5A23157 analog switch: https://www.ti.com/product/TS5A23157
- Avia Semiconductor HX711 24-bit ADC for weigh scales (datasheet)
- Nordic Semiconductor Android-BLE-Library: https://github.com/NordicSemiconductor/Android-BLE-Library
- AppAuth for Android: https://github.com/openid/AppAuth-Android
- Android App Links: https://developer.android.com/training/app-links
- FastAPI: https://fastapi.tiangolo.com/
- PostgreSQL 16: https://www.postgresql.org/docs/16/
- Render: https://render.com/docs
- Kinovea video analysis (velocity reference in the test plan): https://www.kinovea.org/

### Repository links

- Repository: https://github.com/MrChillFireXIV/Senior-Design
- Commit history: https://github.com/MrChillFireXIV/Senior-Design/commits/main
- Final release tag: `cs5001-final`

### Meeting notes

| Date | Meeting | Attendees | Record |
|---|---|---|---|
| Week 7 (Oct 2026) | Peer design review | Jason Galanie, Soham Das, Tyler Beck, Colin Hill | [Peer_Review_Notes.md](docs/design/Peer_Review_Notes.md): five items, three must-fix, applied in D2 |
| Oct 22, 2026 | Advisor review of the requirements, specification and presentation draft (Teams, about 30 min) | Vesna Novak, Tyler Beck, Colin Hill | [Advisor_Feedback.md](Presentation/Advisor_Feedback.md) and Technical Specification §7: battery life, ring width, ring placement, two-ring design |

### Evidence of effort (45 hours per member)

| Member | Hours, Weeks 1 to 14 | Meets 45 h | Notebook |
|---|---|---|---|
| Colin Hill | 131 (estimated) | Yes | [hill_notebook.md](notebooks/hill_notebook.md) |
| Tyler Beck | *To be completed from his notebook* | — | [beck_notebook.md](notebooks/beck_notebook.md) |

Each member's hours come from their design notebook, which was reconstructed in December 2026 from the repository history and the team's dated documents. The work behind those hours can be cross-checked against the records below.

| Member | Work on record |
|---|---|
| Colin Hill | Author of Requirements Document v0.2 and v1.1 and Technical Specification v0.2 and v0.3 (change logs); test lead and author of the C4, C5, C6, G1, G2 and G4 test cases ([Test Plan](docs/testing/Week10_Test_Plan.pdf)); owner of D2 sections 2.4 to 2.8 and 2.10 ([D2](docs/design/D2_Detailed_Design.md)); owner of peer-review items PR-02 and PR-03; constraints essay; Google sign-in decision AQ-5 (Nov 23); rehearsal script (Dec 2); advisor review (Oct 22) |
| Tyler Beck | Author of Requirements Document v0.1, v0.3 and v1.0 and Technical Specification v0.1, v1.0 and v1.1 (change logs); documentation lead and Week 11 ethics statement; owner of D2 sections 2.1 to 2.3 and 2.9; Rev E amplifier design and SPICE analysis; owner of peer-review items PR-01, PR-04 and PR-05; presentation decks; advisor review (Oct 22) |

Meeting records: [Peer_Review_Notes.md](docs/design/Peer_Review_Notes.md) (Week 7) and [Advisor_Feedback.md](Presentation/Advisor_Feedback.md) (Oct 22, 2026). Commit history: https://github.com/MrChillFireXIV/Senior-Design/commits/main
