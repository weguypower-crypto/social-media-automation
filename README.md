# Social Media Automation

A comment auto-reply and six-step follow-up engine for Facebook and Instagram, built to run on free-tier services only.

When someone comments a keyword on a post or reel, they get a reply within seconds and are moved into a DM or WhatsApp thread. From there a fixed six-message sequence runs over 14 days. Any reply stops the sequence and marks the person warm.

## What is in here

| Path | What it is |
|---|---|
| `docs/setup.md` | The client-facing setup document. What it does, what the client supplies, timeline. |
| `docs/sequence.md` | The six follow-up messages and the rules for when each fires. |
| `docs/meta-setup.md` | What has to be configured in Meta for this to work, and why each permission is needed. |
| `CLAUDE.md` | Working notes for Claude Code. Read this before changing anything. |

## Design constraints

- **Free tier only.** No paid SaaS, no paid API, no subscription. If a step needs money, it is the wrong step.
- **Reply detection is the core feature.** A sequence that keeps messaging someone who already answered is worse than no automation.
- **Nothing goes live without the client approving the wording.**
- **Stop on reply, stop on purchase, stop on any request to stop.** Three separate exit conditions, all tested.

## Status

Engine logic exists from an earlier build (`comment-followup-engine`, Google Apps Script). This repo is the packaged, documented version meant to be handed to a client and worked on with Claude Code.

Not yet wired to a live Meta app. See `docs/meta-setup.md` for what that requires.
