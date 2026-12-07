# Advisor Feedback: Fall Design Presentation

**Project:** Smart Barbell Load Cuffs · **Team:** Tyler Beck, Colin Hill · **Advisor:** Vesna Novak  
**Deck:** `Presentation/Week12_Presentation.pptx` (PDF: `Presentation/Week12_Presentation.pdf`)

## 1. Meeting record

| Item | Record |
|---|---|
| Date | October 22, 2026 |
| Duration | About 30 minutes |
| Attendees | Vesna Novak, Tyler Beck, Colin Hill |
| Format | Microsoft Teams call |
| Deck version reviewed | Our Barbell Load Cuff Blueprint deck, the earlier version of this presentation (committed as `Presentation/Barbell_Load_Cuff_Blueprint.html`), together with the Requirements Document and Technical Specification drafts sent Oct 12. We discussed the design changes and what we would present. The current slide deck (`Week12_Presentation.pptx`) was rebuilt from that reviewed version on Nov 23–25. |

## 2. Feedback log

Response is Accepted, Modified or Declined (with a reason). Status is Done, In progress or Open.

| # | Slides | What the advisor said | Response | Change made | Owner | Status |
|---|---|---|---|---|---|---|
| F-01 | 7 | Improve the battery life of the rings | Accepted | Each ring now sleeps whenever the bar is at rest (Requirements NFR-03); slide 7 lists it under the advisor review | Tyler | Done |
| F-02 | 7 | The cuffs are too wide | Accepted | Ring width is being reduced (Requirements AQ-7); slide 7 shows "Cuffs made narrower" | Tyler | In progress |
| F-03 | 7 | Where the cuffs sit on the bar | Declined, with a reason: we kept each ring just inside its collar, which keeps it out of the grip (CON-06) and beside the J-hook (D0 DL-2) | None to the design; slide 7 lists the placement review | Tyler | Done |
| F-04 | 5, 7 | Use two cuffs for better accuracy and precision | Accepted | Two rings, one per side, each weighing its own side (D0 DL-4); slides 5 and 7 show it | Tyler | Done |

## 3. Summary of changes

Our advisor reviewed the Blueprint deck, the earlier version of this presentation, on October 22, and we discussed the design changes and what we would present. Two comments changed the design: each ring now sleeps whenever the bar is at rest to extend battery life, and the rings are being made narrower. We kept the ring placement just inside each collar because it stays out of the lifter's grip and fits beside the J-hook. The two-ring design was confirmed. Slide 7 summarizes these outcomes, and slide 5 shows the two rings.

## 4. Open items

| Item | Owner | Expected close |
|---|---|---|
| Set the new ring width and update NFR-08 (F-02, AQ-7) | Tyler | M2, moved to the spring term |
| Test recording to check both microphones | Colin | Before recording the final video |
| Add backup slides with the full D1 and D2 after slide 10 | Tyler | Done Dec 6, in the final deck |
| Record the final video and post the deck and video links to the team spreadsheet | Tyler | Week 13 |

## Slide outline, speakers and timing

| Slide | Title | Content cues | Visual | Speaker | Seconds |
|---|---|---|---|---|---|
| 1 | Title | Purpose, goal | Barbell graphic | Colin | 40 |
| 2 | Team and advisor | Roles, contacts | Person cards | Colin | 30 |
| 3 | Project abstract | ~100 words, key terms | Target numbers | Colin | 60 |
| 4 | User stories | US-01 to US-04 | Story cards | Colin | 60 |
| 5 | How a set gets from the bar to an account | One set, left to right | Redrawn D0 | Colin | 95 |
| 6 | Constraints | What each forced | Constraint cards | Tyler | 60 |
| 7 | Design complete; build starting | Deliverables, SPICE, advisor | Timeline, stat | Tyler | 70 |
| 8 | Where we stand at the end of term | M1 in progress, report Week 14, M2 moved | Status cards | Tyler | 60 |
| 9 | Division of work: 284 planned hours | 50/50 hours, ownership | Bar chart | Tyler | 40 |
| 10 | Expo demo, April 22 | Four steps, fallback | Numbered steps | Tyler | 85 |
| **Total** | | | | **Colin 285 (slides 1–5), Tyler 315 (slides 6–10)** | **600 (10:00)** |

Backup slides 11 (D1 data model) and 12 (D2 state machines) are in `SmartBarbellLoadCuffs_Presentation_Final.pptx` and are not timed. One hand-off, after slide 5 at 4:45; the full run sheet is in `Run_Sheet.md`.

## Recording plan

| Item | Plan |
|---|---|
| Presenters | Colin Hill (slides 1–5, 4:45), then Tyler Beck (slides 6–10, 5:15); Colin keeps time |
| Software | PowerPoint Record Slide Show |
| Target length | 9:30 to 10:00 |
| Where the link lives | Kaltura My Media, shared link |
| Posts deck and video links to the team spreadsheet (Week 13) | Tyler |
| Test recording | This week, to check both microphones |
| Expo demo | Tap a phone on the ring, lift 3 reps with 45 lb plates, the set appears (weight, reps, speed), a second phone taps and the first session ends |
| If the demo fails | Play our recorded run of the same four steps from the laptop; the bench rig still shows live weight from reference plates |

## AI use

Claude (Anthropic) drafted the deck layout and condensed text from our Week 3–11 documents, and drafted this file's structure. The feedback, responses and decisions recorded here are the team's.
