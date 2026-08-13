---
type: map
scope: ATLAS
audience: agent
updated: 2026-08-13
---

# Atlas Map

Index of `ATLAS/` — durable reference knowledge. Things that stay true after the
task that produced them is over. Parent: [[Vault Map]].

Not for: work in progress (that's [[Effort Map]]), unprocessed capture (`@INBOX/`),
or dated events (`CALENDAR/`).

## AI

- [[Ralph Wiggum Loop]] — the autonomous build-loop pattern
- [[mcp-examples]] — MCP server examples

## AWS

- [[AWS CLI Tools]]
- [[AWS vs Azure]] — comparison; lives at `ATLAS/` root, not in `AWS/`

## Messaging

- [[NATS-Discover]] — the `nats-discover` CLI for finding services and endpoints
- [[NATS - Creating a Service User]]
- [[Kafka Lag Alert Reasons]] — what a lag alert actually means before you page someone

## RedSail Domain

- [[Pharmacy Business Terminology]] — start here if a term is unfamiliar
- [[Pharmacy Claim Routing]]
- [[NCPDP - Transaction Codes Explained]]
- [[ePrescribing Transactions]]
- [[Red Sail - Privacy and Security Officials]] — who to contact for PHI/privacy questions

## Platform Notes

- [[CPE Stage Notification]]
- [[Saga Secret]]

## Prompts

Reusable prompt text lives in `ATLAS/PROMPTS/`.

- [[Prompt - PHI Research]]

## Research Output

`ATLAS/RESEARCH/` holds generated research writeups. Filenames are
`YYYYMMDD-HHMMSS-kebab-topic.md` — timestamped, so they sort chronologically and
never collide.

- [[20260402-104104-snowflake-email-integration-sns]]

New research notes go here with that same filename shape, and get a link added
to this section.

## Other Folders

- `ATLAS/Excalidraw/` — drawings. Currently empty.
- `ATLAS/Fitness Bonus/` — quarterly fitness bonus tracking (`2026 - Q1`, `2026 - Q2`).
  Personal, not work reference; grouped here only because it is durable.

## Conventions

- Subject folders are `Title Case`, one per domain (`AWS/`, `Kafka/`, `NATS/`).
- A note that spans two subjects sits at `ATLAS/` root rather than being duplicated.
- Note titles are the plain thing being explained, not a slug.
- Add new subject folders sparingly — a folder with one note is usually a root note.
