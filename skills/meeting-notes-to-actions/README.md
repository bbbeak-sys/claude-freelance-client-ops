# meeting-notes-to-actions

A free Claude skill that turns messy meeting notes into a decision log with owners, dates and open questions.

## The problem

Most meeting notes record what was said, not what was decided. Someone who missed the call reads "we discussed moving the launch" and still does not know whether it moved.

This skill produces four sections and nothing else:

- **Decisions** — what was settled, with who decided
- **Actions** — who does what by when, one owner each
- **Open questions** — what is unresolved and who has to answer
- **Parked** — raised but deliberately not discussed now

## Why it is different from a prompt

The rules are in the file, not in your head:

- Discussion is never reported as a decision. If the notes do not say who decided, the output says `owner unclear`.
- One owner per action. Two names means nobody does it, so the skill picks the doer and marks the other as informed.
- Dates, not durations. "In two weeks" becomes a calendar date.
- No invented owners. An action without an owner goes to Open questions as `unassigned`.
- If the notes are a transcript with no visible decisions, it says so at the top instead of inventing structure.

## Install

**Claude app** — Settings → Capabilities, turn on code execution. Then Customize → Skills → Create skill → Upload a skill, and upload `meeting-notes-to-actions.zip`.

**Claude Code** — copy the folder into your skills directory:

```bash
cp -r meeting-notes-to-actions ~/.claude/skills/
```

## Use

Paste your notes and ask for the recap:

```
Turn these meeting notes into a recap I can send to the client.
```

## What it will not do

- It does not join calls or read recordings. You paste or attach the notes.
- It does not know your team. An action with no owner stays unassigned.
- It does not send anything. You read the recap and send it.

## The paid pack

This skill covers one of four documents freelancers rewrite every week. The other three are in the paid pack:

| Skill | What it does |
|---|---|
| `weekly-client-report` | Metrics export → one-page report that opens with whether the goal is on track |
| `client-update-email` | The delay / scope / bad-news email, with the news in the first two lines |
| `metrics-cleanup` | Merge tabs, dedupe, repair formulas, and always output a change log |

Three skills, USD 29: https://beakster5.gumroad.com/l/kesws

## License

Free to use, edit and share. Not for resale. See `LICENSE.txt`.
