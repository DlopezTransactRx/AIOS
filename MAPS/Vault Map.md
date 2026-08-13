---
type: map
scope: vault-root
audience: agent
updated: 2026-08-13
---

# Vault Map

Root map for this vault. Start here. It says what lives where, what things are
named, and where new notes go. It does not summarize note contents — follow the
links for that.

## Folders

- `@INBOX/` — unsorted capture. Single ideas, tasks, questions. Titles are plain
  sentences, not slugs (`Task - Cloudwatch Log Retention Period.md`). Anything
  here is unprocessed by definition.
- `ATLAS/` — durable reference knowledge, grouped by subject. See [[Atlas Map]].
- `EFFORT/` — active work and the daily log. See [[Effort Map]].
- `CALENDAR/` / `@CALENDAR/` — dated notes and meeting material.
- `@TEMPLATES/` — note skeletons: `MEETING`, `RESEARCH`, `TASK`, `TODO`,
  `DISCUSSION`, `FOLLOW UP`. Copy the shape when creating that kind of note.
- `@ATTACHMENTS/` — images and binaries. Never write notes here.
- `AIOS/` — notes about this vault itself. Maps live in `AIOS/MAPS/`.
- `BACKUP/`, `Users/` — archival. Read-only; do not add notes.

Daily notes are `YYYY-MM-DD.md` at the vault root, not inside `CALENDAR/`.

## Where new notes go

| Kind of note | Folder |
|---|---|
| Quick capture, unprocessed | `@INBOX/` |
| Research writeup | `ATLAS/RESEARCH/` |
| Reference on a subject | `ATLAS/<Subject>/` |
| Work in progress | `EFFORT/` |
| Session log entry | today's `YYYY-MM-DD.md` at root |

After creating a note, add a link to it from the map that covers it.

## Sub-maps

- [[Atlas Map]] — reference knowledge by subject
- [[Effort Map]] — active work and logs

## TODO

- [ ] Write `Atlas Map` — one section per `ATLAS/` subject folder
- [ ] Write `Effort Map` — current efforts, link `EFFORT/GTD.md`
- [ ] Decide the split between `CALENDAR/` and `@CALENDAR/` and record it here
- [ ] Note naming conventions per folder, once they stabilize
