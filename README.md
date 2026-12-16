# Studio Kit — Claude skills for freelance client ops

Free Claude skill: **meeting-notes-to-actions** turns messy meeting notes into a decision log with owners, dates and open questions.

## What is in this repo

- `skills/meeting-notes-to-actions` — the free skill (SKILL.md, README, license)

## Install

**Claude Code**

```bash
claude plugin marketplace add bbbeak-sys/claude-freelance-client-ops
claude plugin install freelance-client-ops@studio-kit
```

Or copy the skill folder:

```bash
cp -r skills/meeting-notes-to-actions ~/.claude/skills/
```

**Claude app** — Customize → Skills → Create skill → Upload a skill, and upload the `meeting-notes-to-actions` folder as a zip.

## Use

Paste your notes and ask:

```
Turn these meeting notes into a recap I can send to the client.
```

## The paid pack

Three more freelancer workflows — weekly client report, client update email, and spreadsheet cleanup — are in the paid pack (USD 29):

https://beakster5.gumroad.com/l/kesws

## License

Free to use, edit and share. Not for resale. See `skills/meeting-notes-to-actions/LICENSE.txt`.

Studio Kit · 2026
