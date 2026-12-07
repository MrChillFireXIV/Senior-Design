# Run Sheet: Fall Design Presentation

**Project:** Smart Barbell Load Cuffs · **Team:** Tyler Beck, Colin Hill · **Advisor:** Vesna Novak
**Deck:** `Presentation/SmartBarbellLoadCuffs_Presentation_Final.pptx` · **Time limit:** 10:00 presenting, then 5:00 of questions
**Timekeeper:** Colin Hill

This file is the team's rehearsal script. It replaces the Dec 2 rehearsal draft.

## Speaking roles

| Member | Role in the talk | Slides | Time |
|---|---|---|---|
| Colin Hill | Opens; problem, team, abstract, user stories, system design. Keeps time. | 1–5 | 4:45 |
| Tyler Beck | Constraints, progress, end of term, division of work, Expo demo; closes and opens questions | 6–10 | 5:15 |

The two parts are 30 seconds apart. Colin checks the clock at the hand-off (4:45) and at slide 10 (8:35). If the talk is more than 20 seconds behind at either mark, cut the slide 7 advisor-review sentence and shorten the slide 9 critical-path line.

Whoever is driving the clicker keeps it through the hand-off. When recording with PowerPoint Record Slide Show, the person not speaking stays quiet and off-mic.

## Slides

| Slide | Title | Speaker | Start | Seconds | Hand-off line (last line before the next slide) |
|---|---|---|---|---|---|
| 1 | Fall Design Presentation | Colin | 0:00 | 40 | "…log every set's weight, reps and bar speed to the right lifter, starting from one tap of a phone on the bar." |
| 2 | Team and advisor | Colin | 0:40 | 30 | "Our contact details are on the slide if you want to follow up." |
| 3 | Project abstract | Colin | 1:10 | 60 | "Our targets: plus or minus 10 kilograms, a session in five seconds from the tap, and two weeks between charges." |
| 4 | User stories | Colin | 2:10 | 60 | "That's the reason a session ends the moment someone else taps in, and it shaped most of our design." |
| 5 | How a set gets from the bar to an account | Colin | 3:10 | 95 | **Hand-off to Tyler.** Colin: "That's how the system fits together. Tyler's going to take you through the constraints that shaped it, where we are now, and what we'll show at the Expo." Tyler: "Thanks, Colin." |
| 6 | Constraints | Tyler | 4:45 | 60 | "That's why the phone is the gateway and the firmware sleeps whenever the bar is idle." |
| 7 | Design complete; build starting | Tyler | 5:45 | 70 | "…and we added a rest mode so the ring sleeps when the bar isn't moving." |
| 8 | Where we stand at the end of term | Tyler | 6:55 | 60 | "…so M2 moves to the spring with milestones M3 through M9 from our week 8 plan." |
| 9 | Division of work: 284 planned hours | Tyler | 7:55 | 40 | "If the hardware slips, Colin picks up support work on tasks T4 and T13." |
| 10 | Expo demo, April 22 | Tyler | 8:35 | 85 | "That's the Smart Barbell Load Cuffs. Thank you. Colin and I are happy to take questions." |
| | **Total** | | | **600** | Colin 285 s, Tyler 315 s |

Backup slides 11 (D1 data model) and 12 (D2 state machines) are not timed. Use them only to answer a question.

## Script

### Colin: slides 1–5 (4:45)

**Slide 1 · Fall Design Presentation (0:40)**
"Hi, we're the Smart Barbell Load Cuffs team. Think about cardio for a second. Step on a treadmill or put on a smart watch, and your distance, pace and heart rate are tracked for you, automatically. Lifting has nothing like that. In a campus gym, lifters still type their sets into a phone or count reps in their head between lifts, and a lot of that data just gets lost. Our goal is simple to say: log every set's weight, reps and bar speed to the right lifter, starting from one tap of a phone on the bar."
*[Pause on the goal line, then advance.]*

**Slide 2 · Team and advisor (0:30)**
"I'm Colin Hill. I lead the app, the server and testing. My teammate Tyler Beck leads the hardware and firmware. Our faculty advisor is Dr. Vesna Novak."
*[Gesture at the slide.]* "Our contact details are on the slide if you want to follow up." *[Don't read the emails.]*

**Slide 3 · Project abstract (1:00)**
"So what are we building? Two sensor rings that clamp onto an instrumented Olympic bar. Strain gauges under each ring measure the load on that side, and a motion sensor counts reps and measures how fast the bar moves.
A lifter taps an Android phone on the ring to start a session. The rings stream over Bluetooth to the app, and the app saves each confirmed set to that lifter's account on our server.
A session ends when the lifter walks away or the next member taps in, so a shared bar never logs to the wrong person."
*[Point to the three numbers on the right.]* "Our targets: plus or minus 10 kilograms, a session in five seconds from the tap, and two weeks between charges."

**Slide 4 · User stories (1:00)**
"We designed around four people.
The lifter wants sets logged without typing, so rest time stays rest time.
The strength coach wants bar speed for every rep, so they can change the load in the same session.
The equipment manager wants low batteries flagged before the gym opens, so no bar is out of service.
*[Slow down here.]* And the fourth is the one people don't think of: the privacy officer. Their story is that no set ever lands in the wrong account. That's the reason a session ends the moment someone else taps in, and it shaped most of our design."

**Slide 5 · How a set gets from the bar to an account (1:35)**
"Let's follow one set from left to right.
*[Point to each box as you name it.]* The two sensor rings measure weight, reps and speed. They have no Wi-Fi, so the phone is the only way data leaves the bar.
The rings send each set to the Android app over Bluetooth. The app builds the set and shows the lifter a review screen.
Once the lifter confirms, the app sends it over HTTPS to our account service, which runs FastAPI and PostgreSQL on Render.
And on the right, the staff dashboard reads from that server. Coaches see per-rep speed for their athletes, and the equipment manager sees battery and faults for every bar.
The lifter is the only person who touches the bar. Coaches and staff only ever read."
*[Pause, then hand off.]*

### Hand-off at 4:45

**Colin:** "That's how the system fits together. Tyler's going to take you through the constraints that shaped it, where we are now, and what we'll show at the Expo."
**Tyler:** "Thanks, Colin." *[Advance to slide 6 yourself.]*

### Tyler: slides 6–10 (5:15)

**Slide 6 · Constraints (1:00)**
"Six constraints shaped the design, and each one forced a choice.
*[Top row, left to right.]* Budget: about 500 dollars of hardware and 15 dollars a month of hosting. That's why we use an off-the-shelf XIAO board and host on Render. Schedule: two people, two semesters, and a demo at the Expo on April 22. Equipment: we're building our own instrumented bar that works with 45 and 25 pound plates.
*[Bottom row.]* Privacy: student-data rules apply, so sign-in goes through Google, and we store no passwords. Safety: lithium cells on a bar that gets dropped, so nothing sits in the grip. And power: a small battery and Bluetooth only, no Wi-Fi. That's why the phone is the gateway and the firmware sleeps whenever the bar is idle."

**Slide 7 · Design complete; build starting (1:10)**
"Every design deliverable for the fall is done. *[Sweep across the timeline.]* Constraints in week 3, user stories in week 4, our three design levels and peer review in week 7, the plan in week 8, requirements and spec in week 9, a 64-case test plan in week 10, and the ethics statement in week 11.
*[Point to the big number.]* This is our key analysis result. In our SPICE simulation of the amplifier, temperature drift caused 2.44 kilograms of error. Reversing the excitation polarity every sample cut that to 0.03 kilograms. That's the reason our weight accuracy target is reachable at all.
Our advisor review on October 22 changed three things: we made the cuffs narrower and fixed their placement on the bar, we kept two cuffs for accuracy and precision, and we added a rest mode so the ring sleeps when the bar isn't moving."

**Slide 8 · Where we stand at the end of term (1:00)**
"Here's where we stand at the end of the term. First, milestone M1: a bench rig where one side reads a 20 kilogram plate within plus or minus 2 kilograms over 10 cycles. The rig is built, and the full ten-cycle test isn't finished yet. Second, the Final Design Report, due in Week 14, which pulls every fall document and this deck into one report. Third, milestone M2: sign-in on the deployed server and a printed ring that fits the bar. We haven't started it, so M2 moves to the spring with milestones M3 through M9 from our week 8 plan."

**Slide 9 · Division of work (0:40)**
"We planned 284 hours, split evenly, 142 each. I own the hardware and firmware: the strain gauges and amplifier, the ring firmware, and the housing. Colin owns the software: the server, the Android app and the dashboard. The real risk isn't the totals, it's the critical path. If the hardware slips, Colin picks up support work on tasks T4 and T13."

**Slide 10 · Expo demo, April 22 (1:25)**
"Here's what you'll see at the Expo, in four steps. *[Count them on your fingers or point.]* One, tap: a visitor taps a phone on the ring. Two, lift: three reps with 45 pound plates. Three, log: the set appears on the phone with weight, reps and speed. Four, hand over: a second phone taps in, and the first session ends on its own. Those four steps are our test cases TC-001 and TC-029.
*[Shift to the lower box.]* Live demos fail, so we have a fallback. We'll have a recorded run of the same four steps on the laptop, offline. And the bench rig still shows live weight from reference plates, even if the bar or the phone has a problem.
*[Close.]* That's the Smart Barbell Load Cuffs. Thank you. Colin and I are happy to take questions."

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

The assignment requires at least one timed full-group rehearsal. Colin records the times.

| Date | Who attended | Colin, slides 1–5 (target 4:45) | Tyler, slides 6–10 (target 5:15) | Total (target 10:00) | Notes and cuts |
|---|---|---|---|---|---|
| | | | | | |
