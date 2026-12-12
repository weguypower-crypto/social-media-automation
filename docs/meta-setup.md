# Meta setup

What has to be configured for this to run, and why each piece exists.

## Prerequisites

1. **A Facebook Page.** Comment automation does not work on a personal profile. The client must own the Page.
2. **An Instagram Business or Creator account**, linked to that Page in Meta Business Suite.
3. **A Meta developer app** (free). No ad account needed. No business verification needed for the permissions below at low volume.

## Permissions and why

| Permission | Why it is needed |
|---|---|
| `pages_read_engagement` | To read comments on the Page's posts |
| `pages_manage_engagement` | To post the public reply to a comment |
| `pages_messaging` | To send the private follow-up message |
| `instagram_basic` | To identify the linked Instagram account |
| `instagram_manage_comments` | To read and reply to Instagram comments |

## Webhook

Meta must be able to reach the endpoint over HTTPS and complete the verification handshake:

- A GET request with `hub.mode=subscribe`, `hub.verify_token`, and `hub.challenge`
- The endpoint must echo back `hub.challenge` exactly, as plain text
- A wrong token or a wrapped response means the subscription silently fails

Subscribe to the `comments` and `messages` fields. Meta retries deliveries, so every handler must be idempotent on the comment or message id.

## Things that will bite

- **The 24-hour messaging window.** A private reply outside the allowed window will fail. The comment reply is what opens it, so the DM must follow quickly.
- **Rate limits** are per Page, not per app. A busy post can throttle the sequence.
- **Token expiry.** Page tokens from a short-lived user token expire; exchange for a long-lived one or the automation dies quietly in about an hour.

## What is not covered here

App review. The permissions above work in development mode on accounts with a role on the app. Serving other businesses needs Meta app review, which is a separate process with its own timeline.
