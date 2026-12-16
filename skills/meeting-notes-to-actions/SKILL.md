---
name: meeting-notes-to-actions
description: Turn messy meeting notes into a clean decision log with owners, dates and open questions. Use after a client call, kickoff or status meeting when you need to send a recap or track who owes what.
license: Free to use and share. See LICENSE.txt
metadata:
  author: Studio Kit
  version: "1.0"
---

# Meeting notes to actions

Most meeting notes fail the same way: they record what was said, not what was decided. A reader who missed the call cannot tell whether the budget was approved or just discussed.

This skill turns raw notes into a recap with four sections and nothing else.

## The four sections

1. **Decisions** — what was actually settled, in one line each, with who decided.
2. **Actions** — who does what by when. Owner is a name, not a team.
3. **Open questions** — what is still unresolved, and who has to answer it.
4. **Parked** — raised but deliberately not discussed now.

If a section is empty, write `None` rather than deleting the heading. A reader needs to know the difference between "we decided nothing" and "the writer forgot".

## Rules that matter

**Separate discussion from decision.** "We talked about moving the launch" is not a decision. "Launch moves to March 4 — decided by Dana" is. If the notes do not say who decided, write `owner unclear` and put it in Open questions.

**One owner per action.** Two names on an action means nobody does it. If the notes name two people, pick the one who does the work and note the other as `informed`.

**Dates, not durations.** "In two weeks" becomes a date. If you cannot tell the meeting date, ask before guessing.

**Never invent an owner or a date.** An action without an owner goes in Open questions as `unassigned`, not under a plausible name.

**Keep it under one page.** If the recap needs two pages, the meeting tried to do too much. Say so in a single line at the top.

## Format

```
# <Meeting name> — <date>

**Attendees:** names
**Goal:** one line, why this meeting happened

## Decisions
- <decision> — decided by <name>

## Actions
- [ ] <task> — <owner>, due <date>

## Open questions
- <question> — needs <name>

## Parked
- <topic> — revisit <when or condition>
```

## Worked example

Input notes: "call w/ Dana + Sam re: Q1 campaign. Dana wants to push launch, Sam worried about ad spend already committed. agreed to move to Mar 4. Sam to check if the ad platform will let us shift budget. need to decide on the creative refresh — Dana says later. also Sam mentioned the client asked for a weekly report, someone should handle."

Output:

```
# Q1 campaign call — 2026-02-11

**Attendees:** Dana, Sam
**Goal:** settle the Q1 launch date and ad budget

## Decisions
- Launch moves to March 4 — decided by Dana

## Actions
- [ ] Confirm whether the ad platform allows shifting committed budget — Sam, due 2026-02-14
- [ ] Set up the client's weekly report — unassigned, due 2026-02-18

## Open questions
- Creative refresh timing — needs Dana
- Who owns the weekly report — needs Dana to assign

## Parked
- Creative refresh — revisit after the March 4 launch
```

Note what the output did not do: it did not say "the team discussed the launch". It said what changed.

## When the notes are too thin

If the notes are a wall of transcript with no decisions visible, do not invent structure. Return the four headings with what you can extract and one line at the top: `Notes contain discussion but no explicit decisions. Confirm with attendees before sending.`

Sending a recap that invents a decision is worse than sending none.

## What this skill will not do

- It does not join your calls or read your recording. You paste or attach the notes.
- It does not know your team. If an action has no owner in the notes, it stays unassigned.
- It does not send the recap. You read it and send it yourself.

---

Built by Studio Kit. If you want the same treatment for the other three documents freelancers rewrite every week — the client report, the update email, and the spreadsheet cleanup — see the paid pack in the repository README.
