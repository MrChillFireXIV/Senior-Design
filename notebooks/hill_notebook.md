# Design Notebook: Colin Hill

**Project:** Smart Barbell Load Cuffs · **Team:** Tyler Beck, Colin Hill · **Advisor:** Dr. Vesna Novak · **Course:** CS 5001, Fall 2026

**My role:** I own the phone app, server and dashboard (C4, C5, C6) and the glue components G1 Authentication, G2 Notifications and G4 Logging and health, and I am the team's test lead.

## Week 1 (to about Sep 2): Course start and team formed

- **Worked on:** I formed the team with Tyler Beck and created the repository README with my professional biography and photo.
- **Decisions made:** Tyler and I chose a capstone around making it easier for lifters to log their workouts with a physical device on the bar.
- **Hours:** 6 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** my commits `33476d1` "Uploaded Bio Image" and `fa2feac` "Create README.md" on Sep 2, 2026 (GitHub account MrChillFireXIV).
- **Entry type:** Reconstructed

## Week 2 (to about Sep 9): Project idea and biographies

- **Worked on:** I finished my biography and the project idea paragraph in the README, which Tyler and I share.
- **Decisions made:** None beyond Week 1.
- **Hours:** 6 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** my README biography (now in README section 8).
- **Entry type:** Reconstructed

## Week 3 (to about Sep 16): Constraints essay

- **Worked on:** I wrote the constraints essay on our economic, security, ethical and professional constraints, as first author.
- **Decisions made:** To control cost we use a free database and borrow bumper plates from the gym. I kept account information on the phone rather than on the cuff, with data sent over HTTPS, and chose an expiring NFC tap link so an old link cannot start another user's session.
- **Hours:** 8 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** [Constraints_Essay.md](../docs/ethics/Constraints_Essay.md), byline "Colin Hill, Tyler Beck". I committed it on Oct 26, 2026 (`ac383e6`, `1f169ce`), after the week I wrote it.
- **Entry type:** Reconstructed

## Week 4 (to about Sep 23): User stories and use cases

- **Worked on:** With Tyler, I worked on the user stories, the stakeholder map, use cases UC-01 and UC-02 and their acceptance criteria. *[To add: which parts I wrote.]*
- **Decisions made:** We included the hidden stakeholders, especially the university data privacy officer (US-04), whose story drives the shared-bar session rules.
- **Hours:** 9 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** [User_Stories.md](../docs/design/User_Stories.md); the ethics statement's AI-use table lists me as a co-user of the drafting tool for the User Stories.
- **Entry type:** Reconstructed

## Week 5 (to about Sep 30): D0 high-level design

- **Worked on:** With Tyler, I worked on the D0 block and data-flow diagrams and the component responsibility table.
- **Decisions made:** I took ownership of C4 Lifter phone app, C5 Account service and C6 Staff dashboard.
- **Hours:** 10 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** [D0_High_Level_Design.pdf](../docs/design/D0_High_Level_Design.pdf), component table (owner column).
- **Entry type:** Reconstructed

## Week 6 (to about Oct 7): D1 detailed design

- **Worked on:** I worked on the D1 data model for the account service (Figure 1) and the technology choices for the app and the backend.
- **Decisions made:** I chose a native Android app in Kotlin with Nordic's Android-BLE-Library for C4, and Python 3.12 with FastAPI for C5. I moved the phone app from a browser app to native Android (D2 rationale R1, gap GAP-4).
- **Hours:** 11 (estimated)
- **Blocking me:** D1 left an open note to confirm my Kotlin/Java and Android experience for C4.
- **Evidence:** [D1_Detailed_Design.pdf](../docs/design/D1_Detailed_Design.pdf) section 6; [D2](../docs/design/D2_Detailed_Design.md) GAP-4, owner Colin.
- **Entry type:** Reconstructed

## Week 7 (to about Oct 14): D2 component design and peer design review

- **Worked on:** I wrote the D2 sections for my components: 2.4 C4 Lifter phone app, 2.5 C5 Account service, 2.6 C6 Staff dashboard, 2.7 G1 Authentication, 2.8 G2 Notifications and 2.10 G4 Logging and health. I co-presented our design at the Week 7 peer review.
- **Decisions made:** I owned and applied two must-fix review items: PR-02 (event identity and matching between the two rings, with conflicting data flagged) and PR-03 (a session needs a connection to start, and every queued set keeps its session identity). I also took GAP-5 (the 30 s vs 12 s auto-accept mismatch, to fix in the Week 9 requirements) and GAP-7 (no iOS this term).
- **Hours:** 12 (estimated)
- **Blocking me:** The reviewers asked how sets behave offline and after a handover (PR-03), and how both rings' events become one reliable set (PR-02).
- **Evidence:** [D2_Detailed_Design.md](../docs/design/D2_Detailed_Design.md) section owners and GAP table; [Peer_Review_Notes.md](../docs/design/Peer_Review_Notes.md).
- **Entry type:** Reconstructed

## Week 8 (to about Oct 21): Task list, milestones and effort plan

- **Worked on:** I planned my seven tasks and gave three-point estimates for each: T7 C5 data model and deploy, T8 C5 endpoints, T9 G1 Authentication, T10 C4 tap-to-session, T11 C4 sets, queue and G2, T12 C6 dashboard and G4, and T13 system test. My planned share is 145 of 284 hours.
- **Decisions made:** I became the test lead, and I agreed to take the support share of T4 and T13 early if Tyler's hardware tasks slip past a buffer.
- **Hours:** 9 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** [Week8_Task_List_and_Plan.pdf](../docs/planning/Week8_Task_List_and_Plan.pdf); the ethics statement's AI-use table ("each member estimated the time for every task individually").
- **Entry type:** Reconstructed

## Week 9 (to about Oct 28): Requirements Document, Technical Specification, advisor review

- **Worked on:** I wrote Requirements Document v0.2 and Technical Specification v0.2 and v0.3. I sent the drafts to our advisor on Oct 12 and attended the advisor review with Dr. Novak on Oct 22 (Teams, about 30 minutes).
- **Decisions made:** I withdrew NFR-06 (cost) and moved it to constraint CON-01, and added NFR-11 (task-based usability). I logged the design changes since D0 in the specification (native Android app, 20-byte Bluetooth packets, session `bound_at`, versioned `/v1` API) and added test case IDs TC-001 to TC-064 to the traceability matrix.
- **Hours:** 12 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** change logs in the [Requirements Document](../docs/requirements/Week9_Requirements_Document.pdf) (v0.2) and the [Technical Specification](../docs/requirements/Week9_Technical_Specification.pdf) (v0.2, v0.3, and section 7 for the advisor review).
- **Entry type:** Reconstructed

## Week 10 (to about Nov 4): Test plan

- **Worked on:** As test lead, I put together the Week 10 test plan and wrote the test cases for C4, C5, C6, G1, G2 and G4.
- **Decisions made:** Every Must requirement gets at least three cases, including an edge or failure case, and core flows and data integrity are tested first (M3 to M5).
- **Hours:** 11 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** [Week10_Test_Plan.pdf](../docs/testing/Week10_Test_Plan.pdf), header ("Test lead: Colin Hill") and section 1.
- **Entry type:** Reconstructed

## Week 11 (to about Nov 11): Ethics statement

- **Worked on:** I checked the ethics statement sections that cover my components (C4, C5, C6, G1, G2, G4).
- **Decisions made:** I listed my use of AI drafting tools in the AI-use disclosure.
- **Hours:** 7 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** [Week11_Ethics_Statement.pdf](../docs/ethics/Week11_Ethics_Statement.pdf), header and section 5.
- **Entry type:** Reconstructed

## Week 12 (to about Nov 18): Presentation draft and advisor feedback

- **Worked on:** Tyler and I prepared the Week 12 presentation draft and the advisor feedback record. *[To add: my part.]* My task T7 (C5 data model and deployment) was scheduled for Nov 11 to 20. *[To add: T7 progress.]*
- **Decisions made:** None recorded.
- **Hours:** 8 (estimated)
- **Blocking me:** Nothing recorded.
- **Evidence:** [Advisor_Feedback.md](../Presentation/Advisor_Feedback.md); Week 8 plan schedule.
- **Entry type:** Reconstructed

## Week 13 (to about Nov 25): Fall Design Presentation and the sign-in decision

- **Worked on:** I resolved open question AQ-5 on Nov 23. Tyler and I rebuilt the presentation deck Nov 23 to 25. *[To add: my part.]* My task T9 (G1 Authentication) was scheduled to start Nov 23. *[To add: T9 progress.]*
- **Decisions made:** Campus sign-in is not available to every member, so I decided lifters create accounts in the app with Google sign-in, and we store no passwords (AQ-5, CON-05).
- **Hours:** 10 (estimated)
- **Blocking me:** Campus sign-in was not available to every member, which the AQ-5 decision resolved.
- **Evidence:** [Requirements Document](../docs/requirements/Week9_Requirements_Document.pdf) AQ-5; [Advisor_Feedback.md](../Presentation/Advisor_Feedback.md) meeting record.
- **Entry type:** Reconstructed

## Week 14 (to about Dec 2): Requirements v1.1, rehearsal script, signed ethics statement

- **Worked on:** I wrote Requirements Document v1.1 and the Fall Presentation rehearsal script (Dec 2), in which I present slides 1 to 5. I signed the ethics statement on Dec 2, and Test Plan v1.1 was issued under my test lead role.
- **Decisions made:** I revised CON-03 for our own instrumented Rev E bar read with 45 lb and 25 lb plates, updated the scope, glossary and AQ-1 to match, and added AQ-7 for the narrower ring after the advisor review.
- **Hours:** 12 (estimated)
- **Blocking me:** M2 (sign-in on the deployed server, due Dec 4) had not started, so it moved to the spring term.
- **Evidence:** Requirements change log v1.1 (author Colin Hill); my rehearsal script dated Dec 2, 2026; [Run_Sheet.md](../Presentation/Run_Sheet.md) (I present slides 1 to 5 and keep time); my ethics statement signature.
- **Entry type:** Reconstructed

## Total

**Total hours, Weeks 1 to 14:** 131 (estimated)

I did not keep a time log this semester. Each week's hours are my estimate from memory, between about 6 and 12 hours a week, weighted by what I produced that week.

## Summary

This semester I owned the software side of the Smart Barbell Load Cuffs: the lifter phone app (C4), the account service (C5), the staff dashboard (C6) and the authentication, notification and logging components, and I was the team's test lead. My main contributions were the D2 designs for those components, the two peer-review fixes that define how both rings' events become one set and how sessions behave offline (PR-02, PR-03), the requirements and specification revisions in Weeks 9 and 14, the 64-case test plan, and the Google sign-in decision (AQ-5). The server and sign-in milestone (M2) moved to the spring, so my first build work, the C5 data model, deployment and G1 authentication, starts the CS 5002 term.
