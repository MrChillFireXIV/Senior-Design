# Design Notebook: Colin Hill

**Project:** Smart Barbell Load Cuffs · **Team:** Tyler Beck, Colin Hill · **Advisor:** Dr. Vesna Novak · **Course:** CS 5001, Fall 2026

**Role:** owner of the phone app, server and dashboard (C4, C5, C6) and the glue components G1 Authentication, G2 Notifications and G4 Logging and health; team test lead.

> **About this notebook.** Every entry below is **Reconstructed** on Dec 11, 2026 from the repository history and the team's dated documents (change logs, ownership tables, meeting records). Each entry lists its evidence so it can be cross-checked. **Hours are left blank for Colin to fill in from his own records; nothing has been estimated for him.**
>
> Week dates are inferred from the assignment due dates (Week 11 due Nov 11, Week 12 due Nov 18, Week 14 due Dec 2) and are approximate.

## Week 1 (to about Sep 2): Course start and team formed

- **Worked on:** Formed the team with Tyler Beck. Created the repository README with his professional biography and photo.
- **Decisions made:** With Tyler, chose a capstone around making it easier for lifters to log workouts with a physical device on the bar.
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** commits `33476d1` "Uploaded Bio Image" and `fa2feac` "Create README.md", Sep 2, 2026, under Colin's GitHub account (MrChillFireXIV).
- **Entry type:** Reconstructed

## Week 2 (to about Sep 9): Project idea and biographies

- **Worked on:** Biography and the project idea paragraph in the README (shared with Tyler's bio).
- **Decisions made:** None recorded beyond Week 1.
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** README biography (now in README section 8).
- **Entry type:** Reconstructed

## Week 3 (to about Sep 16): Constraints essay

- **Worked on:** The constraints essay on economic, security, ethical and professional constraints; listed as first author.
- **Decisions made:** Use a free database and borrow bumper plates from the gym to control cost; keep account information on the phone rather than on the cuff and send data over HTTPS; use an expiring NFC tap link so an old link cannot start another user's session.
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** [Constraints_Essay.md](../docs/ethics/Constraints_Essay.md), byline "Colin Hill, Tyler Beck"; committed by Colin on Oct 26, 2026 (`ac383e6`, `1f169ce`), after the week it was written.
- **Entry type:** Reconstructed

## Week 4 (to about Sep 23): User stories and use cases

- **Worked on:** User stories, stakeholder map, use cases UC-01 and UC-02 and acceptance criteria, with Tyler.
- **Decisions made:** Included the hidden stakeholders, especially the university data privacy officer (US-04), whose story drives the shared-bar session rules.
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** [User_Stories.md](../docs/design/User_Stories.md); ethics statement section 5 lists Colin as a co-user of the drafting tool for the User Stories.
- **Entry type:** Reconstructed. *Colin to confirm which parts he wrote.*

## Week 5 (to about Sep 30): D0 high-level design

- **Worked on:** D0 block and data-flow diagrams and the component responsibility table, with Tyler.
- **Decisions made:** Took ownership of C4 Lifter phone app, C5 Account service and C6 Staff dashboard in the D0 component table.
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** [D0_High_Level_Design.pdf](../docs/design/D0_High_Level_Design.pdf), component table (owner column).
- **Entry type:** Reconstructed

## Week 6 (to about Oct 7): D1 detailed design

- **Worked on:** D1 data model for the account service (Figure 1) and the technology choices for the app and the backend.
- **Decisions made:** Native Android app in Kotlin with Nordic's Android-BLE-Library for C4; Python 3.12 with FastAPI for C5. The phone app moved from a browser app to native Android (D2 rationale R1, gap GAP-4, owner Colin).
- **Hours:** 
- **Blocking me:** D1 left an open note to confirm Colin's Kotlin/Java and Android experience for C4.
- **Evidence:** [D1_Detailed_Design.pdf](../docs/design/D1_Detailed_Design.pdf) section 6; [D2](../docs/design/D2_Detailed_Design.md) GAP-4.
- **Entry type:** Reconstructed

## Week 7 (to about Oct 14): D2 component design and peer design review

- **Worked on:** D2 sections for his components: 2.4 C4 Lifter phone app, 2.5 C5 Account service, 2.6 C6 Staff dashboard, 2.7 G1 Authentication, 2.8 G2 Notifications and 2.10 G4 Logging and health. Co-presented at the Week 7 peer review.
- **Decisions made:** Owned and applied two must-fix review items: PR-02 (event identity and matching between the two rings, flagging conflicting data) and PR-03 (require a connection to start a session; keep session identity on every queued set). Owned GAP-5 (the 30 s vs 12 s auto-accept mismatch, to fix in the Week 9 requirements) and GAP-7 (no iOS this term).
- **Hours:** 
- **Blocking me:** Reviewers raised how sets behave offline and after a handover (PR-03), and how both rings' events become one reliable set (PR-02).
- **Evidence:** [D2_Detailed_Design.md](../docs/design/D2_Detailed_Design.md) section owners, GAP table; [Peer_Review_Notes.md](../docs/design/Peer_Review_Notes.md).
- **Entry type:** Reconstructed

## Week 8 (to about Oct 21): Task list, milestones and effort plan

- **Worked on:** His seven tasks and their three-point estimates: T7 C5 data model and deploy, T8 C5 endpoints, T9 G1 Authentication, T10 C4 tap-to-session, T11 C4 sets, queue and G2, T12 C6 dashboard and G4, T13 system test. Planned share: 145 of 284 hours.
- **Decisions made:** Became test lead. Agreed to take the support share of T4 and T13 early if Tyler's hardware tasks slip past a buffer.
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** [Week8_Task_List_and_Plan.pdf](../docs/planning/Week8_Task_List_and_Plan.pdf); ethics statement section 5 ("each member estimated the time for every task individually").
- **Entry type:** Reconstructed

## Week 9 (to about Oct 28): Requirements Document, Technical Specification, advisor review

- **Worked on:** Requirements Document v0.2 and Technical Specification v0.2 and v0.3. Sent the drafts to the advisor on Oct 12 and attended the advisor review with Dr. Novak on Oct 22 (Teams, about 30 minutes).
- **Decisions made:** Withdrew NFR-06 (cost) and moved it to constraint CON-01; added NFR-11 (task-based usability). Logged the design changes since D0 in the specification (native Android app, 20-byte Bluetooth packets, session `bound_at`, versioned `/v1` API). Added test case IDs TC-001 to TC-064 to the traceability matrix.
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** change logs in the [Requirements Document](../docs/requirements/Week9_Requirements_Document.pdf) (v0.2) and [Technical Specification](../docs/requirements/Week9_Technical_Specification.pdf) (v0.2, v0.3, section 7 advisor review).
- **Entry type:** Reconstructed

## Week 10 (to about Nov 4): Test plan

- **Worked on:** As test lead, the Week 10 test plan; wrote the test cases for C4, C5, C6, G1, G2 and G4.
- **Decisions made:** Every Must requirement gets at least three cases, including an edge or failure case; core flows and data integrity are tested first (M3 to M5).
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** [Week10_Test_Plan.pdf](../docs/testing/Week10_Test_Plan.pdf), header ("Test lead: Colin Hill") and section 1.
- **Entry type:** Reconstructed

## Week 11 (to about Nov 11): Ethics statement

- **Worked on:** Checked the ethics statement sections that cover his components (C4, C5, C6, G1, G2, G4).
- **Decisions made:** Listed his use of AI drafting tools in the AI-use disclosure.
- **Hours:** 
- **Blocking me:** Nothing recorded.
- **Evidence:** [Week11_Ethics_Statement.pdf](../docs/ethics/Week11_Ethics_Statement.pdf), header and section 5.
- **Entry type:** Reconstructed

## Week 12 (to about Nov 18): Presentation draft and advisor feedback; T7 scheduled

- **Worked on:** Week 12 presentation draft and advisor feedback record (team deliverable; *Colin to confirm his part*). His task T7 (C5 data model and deployment) was scheduled Nov 11 to 20.
- **Decisions made:** None recorded.
- **Hours:** 
- **Blocking me:** *Colin to confirm T7 progress.*
- **Evidence:** [Advisor_Feedback.md](../Presentation/Advisor_Feedback.md); Week 8 plan schedule.
- **Entry type:** Reconstructed

## Week 13 (to about Nov 25): Fall Design Presentation; sign-in decision

- **Worked on:** Resolved open question AQ-5 on Nov 23. The team rebuilt the presentation deck Nov 23 to 25 (*Colin to confirm his part*). His task T9 (G1 Authentication) was scheduled from Nov 23.
- **Decisions made:** Campus sign-in is not available to every member, so lifters create accounts in the app with Google sign-in; no passwords are stored (AQ-5, CON-05).
- **Hours:** 
- **Blocking me:** Campus sign-in was not available to every member (resolved by the AQ-5 decision). *Colin to confirm T7 and T9 progress.*
- **Evidence:** [Requirements Document](../docs/requirements/Week9_Requirements_Document.pdf) AQ-5; [Advisor_Feedback.md](../Presentation/Advisor_Feedback.md) meeting record.
- **Entry type:** Reconstructed

## Week 14 (to about Dec 2): Requirements v1.1, rehearsal script, signed ethics statement

- **Worked on:** Requirements Document v1.1. Wrote the Fall Presentation rehearsal script (Dec 2), presenting slides 1 to 5. Signed the ethics statement on Dec 2. Test Plan v1.1 issued under his test lead role.
- **Decisions made:** Revised CON-03 for the team's own instrumented Rev E bar read with 45 lb and 25 lb plates, and updated the scope, glossary and AQ-1 to match; added AQ-7 for the narrower ring after the advisor review.
- **Hours:** 
- **Blocking me:** M2 (sign-in on the deployed server, due Dec 4) had not started and was moved to the spring term.
- **Evidence:** Requirements change log v1.1 (author Colin Hill); rehearsal script dated Dec 2, 2026; [Run_Sheet.md](../Presentation/Run_Sheet.md) (Colin presents slides 1 to 5 and keeps time); ethics statement signature.
- **Entry type:** Reconstructed

## Total

**Total hours, Weeks 1 to 14:** *Colin to fill in* (the report needs at least 45).

## Summary

This semester I owned the software side of the Smart Barbell Load Cuffs: the lifter phone app (C4), the account service (C5), the staff dashboard (C6) and the authentication, notification and logging components, and I was the team's test lead. My main contributions were the D2 designs for those components, the two peer-review fixes that define how both rings' events become one set and how sessions behave offline (PR-02, PR-03), the requirements and specification revisions in Weeks 9 and 14, the 64-case test plan, and the Google sign-in decision (AQ-5). The server and sign-in milestone (M2) moved to the spring, so my first build work, the C5 data model, deployment and G1 authentication, starts the CS 5002 term.

> *Colin to review and rewrite this summary in his own words.*
