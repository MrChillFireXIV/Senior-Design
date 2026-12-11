# Peer Review Notes: Smart Barbell Load Cuffs

**Assignment 4 · Week 7 peer design review** · **Team:** Tyler Beck, Colin Hill

These notes are the final section of the consolidated Assignment 4 PDF. Must-fix items PR-01 to PR-03 are applied in `D2_Detailed_Design.md`; PR-04 and PR-05 are tracked there as GAP-10 and GAP-11.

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
