# Run Sheet: Fall Design Presentation

**Project:** Smart Barbell Load Cuffs · **Team:** Tyler Beck, Colin Hill · **Advisor:** Vesna Novak
**Deck:** `Presentation/SmartBarbellLoadCuffs_Presentation_Final.pptx` · **Time limit:** 10:00 presenting, then 5:00 of questions
**Script source:** Colin's rehearsal script, Dec 2, 2026, with slide 8 brought up to date on Dec 7

## Speaking roles

| Member | Role in the talk | Slides | Time |
|---|---|---|---|
| Colin Hill | Opens; problem, team, abstract, user stories, system design | 1–5 | 4:30 |
| Tyler Beck | Constraints, progress, end of term, division of work, Expo demo; closes and opens questions | 6–10 | 5:30 |
| Timekeeper | **TBD: name one person before the rehearsal.** Shows the 4:30 and 9:00 marks | — | — |

Whoever is driving the clicker keeps it through the hand-off. When recording with PowerPoint Record Slide Show, the person not speaking stays quiet and off-mic.

## Slides

| Slide | Title | Speaker | Start | Seconds | Hand-off line (last line before the next slide) |
|---|---|---|---|---|---|
| 1 | Fall Design Presentation | Colin | 0:00 | 40 | "…log every set's weight, reps and bar speed to the right lifter, starting from one tap of a phone on the bar." |
| 2 | Team and advisor | Colin | 0:40 | 30 | "Our contact details are on the slide if you want to follow up." |
| 3 | Project abstract | Colin | 1:10 | 60 | "Our targets: plus or minus 10 kilograms, a session in five seconds from the tap, and two weeks between charges." |
| 4 | User stories | Colin | 2:10 | 60 | "That's the reason a session ends the moment someone else taps in, and it shaped most of our design." |
| 5 | How a set gets from the bar to an account | Colin | 3:10 | 80 | **Hand-off to Tyler.** Colin: "That's how the system fits together. Tyler's going to take you through the constraints that shaped it, where we are now, and what we'll show at the Expo." Tyler: "Thanks, Colin." |
| 6 | Constraints | Tyler | 4:30 | 60 | "That's why the phone is the gateway and the firmware sleeps whenever the bar is idle." |
| 7 | Design complete; build starting | Tyler | 5:30 | 70 | "…and we added a rest mode so the ring sleeps when the bar isn't moving." |
| 8 | Where we stand at the end of term | Tyler | 6:40 | 60 | "M2 moves to the spring with milestones M3 through M9 from our week 8 plan." |
| 9 | Division of work: 284 planned hours | Tyler | 7:40 | 40 | "If the hardware slips, Colin picks up support work on tasks T4 and T13." |
| 10 | Expo demo, April 22 | Tyler | 8:20 | 100 | "That's the Smart Barbell Load Cuffs. Thank you. Colin and I are happy to take questions." |
| | **Total** | | | **600** | Colin 270 s, Tyler 330 s |

Backup slides 11 (D1 data model) and 12 (D2 state machines) are not timed. Use them only to answer a question.

### Slide 8 script (updated Dec 7)

"Here's where we stand at the end of the term. First, milestone M1: a bench rig where one side reads a 20 kilogram plate within plus or minus 2 kilograms over 10 cycles. The rig is built, and the full ten-cycle test isn't finished yet. Second, the Final Design Report, due in Week 14, which pulls every fall document and this deck into one report. Third, milestone M2: sign-in on the deployed server and a printed ring that fits the bar. We haven't started it, so M2 moves to the spring with milestones M3 through M9 from our week 8 plan."

## Anticipated questions

| # | Question | Owner | Short answer |
|---|---|---|---|
| Q1 | How accurate is the weight? | Tyler | The goal is ±10 kg for the first iteration, measured with 45 lb and 25 lb plates. Excitation reversal cut simulated drift error from 2.44 kg to 0.03 kg; the bench rig is the first real test. |
| Q2 | What if two people tap at once? | Colin | The server allows one open session per bar, so one wins and the other sees "bar in use." |
| Q3 | What happens if the phone loses signal mid-set? | Colin | The ring stores up to 20 sets and the phone queues uploads, so nothing is lost; each set keeps its session. |
| Q4 | Why Android only? | Colin | A native app opens straight from the NFC tap; the browser version needed a device picker every time and couldn't hit the 5 s target. |
| Q5 | How do both rings know they're on the same bar? | Tyler | They're paired at assembly; the right ring checks the tag and gives the phone a token the left ring accepts. |
| Q6 | What about privacy? | Colin | Google sign-in, no stored passwords, coaches see an athlete only after the athlete accepts their invite. |
| Q7 | How long does the battery last? | Tyler | The target is 14 days between charges; the ring sleeps whenever the bar is still. |
| Q8 | **Not fully answered yet:** has the bench rig actually measured a plate? | Tyler | Not to spec yet. The rig is built, but the 20 kg, ±2 kg, 10-cycle test isn't finished. Next step: finish that test and log the results in the repo. |
| Q9 | **Not fully answered yet:** what happens if the bar is dropped? | Tyler | The firmware ignores readings for 1 s after any shock over 8 g, and nothing sits in the grip. We haven't printed or drop-tested the housing yet; that starts with M2 in the spring. |
| Q10 | When will the server be live? | Colin | M2, sign-in on the deployed server, hasn't started and moves to the spring. The design and API are finished in D1 and D2. |

## Rehearsal log

The assignment requires at least one timed full-group rehearsal. Fill in after each run.

| Date | Who attended | Colin, slides 1–5 (target 4:30) | Tyler, slides 6–10 (target 5:30) | Total (target 10:00) | Notes and cuts |
|---|---|---|---|---|---|
| | | | | | |
