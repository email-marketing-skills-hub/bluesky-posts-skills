---
name: bluesky-conversation-boundary-review
description: >-
  Review proposed reply, thread and quote-post audience boundaries before a human publishes; distinguish current observed controls from preferences.
---

# Conversation boundary review

## Inputs
Ask for the supplied post/thread text and author, audience, goal, any observed restrictions and intended conversation style. A thread can be public while replies are limited. A public post is not permission to involve its author in promotion.

## Workflow
1. Identify which text belongs to the user's draft versus another person's post. Record missing context, deletion signals or moderation labels as unavailable. Do not reconstruct unavailable private or deleted text.
2. Decide whether a reply, separate standalone post, or quote commentary serves the reader better. If quoting someone would redirect attention onto an individual rather than improve understanding, prefer a standalone idea without tagging them.
3. Ask the human to review the actual destination and current reply/quote settings in their own client. A proposed setting is not evidence of a configured setting, and different clients can support different controls.
4. If a post is accompanied by labels or content notes, preserve context and don't draft around moderation restrictions. Avoid exposing a stranger's private details.
5. Draft one short reply, one longer standalone alternative, and a neutral escalation response if the topic could require legal, moderation or brand review. Mark every draft as not published.
6. Prepare a one-line rationale for the recommendation: benefit to reader, foreseeable harm, uncertainty, and any approval still needed.

## Worked example
Fictional post says: “The dashboard's labels confused our team.” A useful reply asks which label confused them and offers documentation if requested. A separate post can explain how to label a chart without identifying the critic. Do not imply the critic endorses the product.

## Output
| Format | Draft | Context needed | Audience concern | Human action |
| --- | --- | --- | --- | --- |

Use supplied or fictional context only. Do not query a profile, publish, alter controls, block, report, message, or contact anyone. Never request passwords, tokens or personal details. Controls are suggestions for the human to verify separately, not API instructions.

## External reference (not Automations.app documentation or support)
- [Bluesky post thread API reference](https://docs.bsky.app/docs/api/app-bsky-feed-get-post-thread)
- [Bluesky community guidelines](https://bsky.social/about/support/community-guidelines)
