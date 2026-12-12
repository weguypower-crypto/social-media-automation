# Working notes for Claude Code

Read this before touching anything in this repo.

## What this project is

A comment auto-reply and follow-up engine for Facebook and Instagram, for small businesses. It is sold as a setup service, so it has two audiences: the client who receives `docs/setup.md`, and the developer (me) who configures it.

## Rules that are not negotiable

1. **Free tier only.** Every component must run on a free plan. If a change would require a paid tier, an ad account, or business verification, do not make it - say so instead.
2. **Never message someone twice.** Every send path must check whether this person already received that message, and whether they replied. The sequence stops on a reply, on a purchase, and on any request to stop.
3. **The client approves the wording before it goes live.** Do not add a code path that sends anything without an explicit approval flag set per client.
4. **No secrets in the repo.** Meta app secrets, page tokens and webhook verify tokens live in environment configuration, never in source. `.env` is gitignored. If you find a token committed anywhere, stop and flag it.
5. **Do not invent a client's business facts.** Prices, delivery terms and claims come from the client, not from us.

## Where the real complexity is

- **Meta webhook verification** - the GET handshake with `hub.verify_token` and `hub.challenge` has to be exact, or Meta refuses the subscription and you get silence with no error.
- **Comment to DM transition** - a public comment reply and a private message are different API surfaces with different permissions. The public reply is cheap; the DM needs a messaging permission and only works inside the allowed window.
- **Idempotency** - Meta retries webhooks. Without a de-duplication key on the comment or message id, the same person gets the same message twice. This is the most common way these systems embarrass a client.
- **Time zones** - the sequence is measured in days, and the client's days, not the server's.

## Testing expectations

Do not report a feature as working because the code compiles or because a request returned 200. Drive it: post a real comment on a test post, confirm the reply lands, confirm the DM lands, confirm the sequence stops when you reply as the user. If you cannot test something, say which part and why, rather than implying it works.

## What to do when blocked

Stop and report. A half-wired automation that silently does nothing is worse than an unstarted one, because the client believes it is running.
