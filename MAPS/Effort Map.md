---
type: map
scope: EFFORT
audience: agent
updated: 2026-08-13
---

# Effort Map

Index of `EFFORT/` — active work and the daily log archive. Time-bound things.
Parent: [[Vault Map]]. For knowledge that outlives the work, see [[Atlas Map]].

## Daily Log

**Today's note is `YYYY-MM-DD.md` at the vault root — not in `EFFORT/@LOG/`.**
That is where new entries get appended.

`EFFORT/@LOG/` is the *archive*. Past daily notes move into `EFFORT/@LOG/YYYY/MM/`
once the month is done, keeping the vault root to the current few days. So:

| Need | Look in |
|---|---|
| Write today's entry | `<vault>/YYYY-MM-DD.md` |
| Read something from this week | vault root |
| Read anything older | `EFFORT/@LOG/YYYY/MM/YYYY-MM-DD.md` |

The archive runs from `2026/01/` to `2026/08/`. Weekdays only — gaps are days
off, not missing notes.

Entry format (colored `<span>` header, `---` separators, type tags) is defined by
the `obsidian-log-update` skill, not here.

### Searching the log

Grep the archive plus the root, or you will silently miss the last few days:

```bash
grep -rl "<term>" "<vault>/EFFORT/@LOG" "<vault>"/20*.md
```

### Attachments

`EFFORT/@LOG/@ATTACHMENTS/` holds pasted screenshots (`Pasted image <timestamp>.png`),
spreadsheets, and Excalidraw drawings referenced by log entries. Only the user adds
screenshots — never fabricate an image link.

## Active Work

- [[GTD]] — the Getting Things Done capture list. Currently empty; when it fills,
  it is the authority on what is open, not the log.

There are no per-project effort notes yet. When one is created, it goes at
`EFFORT/<Project Name>.md` and gets linked from this section.

## Where Things Go

| Kind | Destination |
|---|---|
| Today's session writeup | `<vault>/YYYY-MM-DD.md` |
| An open loop / next action | [[GTD]] |
| Something learned that stays true | `ATLAS/` — see [[Atlas Map]] |
| Unprocessed capture | `@INBOX/` |

## TODO

- [ ] Confirm what triggers the root → `@LOG/YYYY/MM/` archive move (manual? script?)
- [ ] Resolve the duplicate `2026-06-19 1.md` in `@LOG/2026/06/`
- [ ] Note why `2026-04-03.md` sits under `@LOG/2026/03/`
