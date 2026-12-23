# Bluesky Posts Skills - Automations.app

**If these skills help, [please give this repository a star ⭐](https://github.com/email-marketing-skills-hub/bluesky-posts-skills).**

![Bluesky Posts Skills: organic social workflows](assets/cover.png)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 practical Bluesky and AT Protocol Agent Skills for organic post writing, threads, rich text, accessibility, link previews, repurposing, reply drafts, search, listening, identity and reporting.

A Bluesky-specific companion to [Social Media & Scheduling Skills](https://github.com/email-marketing-skills-hub/social-media-and-scheduling-skills), covering the platform’s editorial constraints, identity and public-data limitations rather than generic scheduling. These are independent, instruction-only skills, not an official Bluesky product, API, connector, publishing integration or guarantee of host functionality.

Skills accept approved briefs, sanitized exports and fictional practice data. Optional live reads require a separate appropriate tool and authorization; the host and tool providers may process data according to their policies. The instructions ask for no credentials, never send or publish posts, and do not include executable scripts.

## Install

Clone or download this repository. For Claude Code where supported:

```bash
git clone https://github.com/email-marketing-skills-hub/bluesky-posts-skills.git
claude --plugin-dir ./bluesky-posts-skills
```

Try `/automations-bluesky-posts-skills:bluesky-organic-post-drafts`. Other [Agent Skills](https://agentskills.io/specification)-compatible clients can install individual skill folders according to their host instructions.

## Try it

> Draft three distinct Bluesky posts from my approved product guide, identify links and accessibility checks, and design a seven-day organic comparison. Do not publish anything or request credentials.

See the [fictional worked example](examples/organic-review.md).

## Skills

| Skill | Use it to |
|---|---|
| [Account identity and brand brief](skills/bluesky-account-identity-brief/SKILL.md) | Pin the correct Bluesky handle, DID, account identity, audience and brand voice before drafting or reporting. |
| [Organic post drafting](skills/bluesky-organic-post-drafts/SKILL.md) | Draft concise Bluesky posts for discussion, education, product announcements and updates with clear evidence and voice. |
| [Thread writing and reply structure](skills/bluesky-thread-structure/SKILL.md) | Write coherent multi-post Bluesky threads with self-contained hooks, parent/root relationships and a deliberate ending. |
| [Unicode links, mentions and tags](skills/bluesky-rich-text-facets/SKILL.md) | Validate proposed rich text facets, clickable links, verified mentions and tag offsets without writing a post. |
| [Image and video accessibility](skills/bluesky-accessible-media/SKILL.md) | Create human-readable media descriptions, alt text and visual-copy QA for organic Bluesky posts. |
| [Link previews and landing URL QA](skills/bluesky-link-preview-utm/SKILL.md) | Prepare safe editorial links, link-card metadata and campaign tagging for Bluesky organic distribution. |
| [Content repurposing and calendar](skills/bluesky-content-repurpose-calendar/SKILL.md) | Plan a balanced Bluesky editorial calendar from existing approved assets without scheduling or publishing. |
| [Replies, quote posts and response triage](skills/bluesky-reply-and-quote-drafts/SKILL.md) | Draft respectful replies and quote-post commentary grounded in public thread context, with escalation paths. |
| [Bounded public search and listening](skills/bluesky-search-and-social-listening/SKILL.md) | Capture a reproducible sample of public Bluesky conversations to understand themes, terminology and unmet needs. |
| [Public feed and thread evidence](skills/bluesky-public-feed-evidence/SKILL.md) | Build a read-only post inventory and evidence sample from Bluesky author feeds and selected public threads. |
| [Organic engagement and reporting](skills/bluesky-engagement-report/SKILL.md) | Build an honest Bluesky organic-post report from public engagement counts and optional authorized first-party data. |
| [Organic editorial experiments](skills/bluesky-editorial-experiment/SKILL.md) | Design a small human-reviewed Bluesky content experiment with defensible comparison, decision rules and integrity checks. |

## Evidence and publication safeguards

- Count the current provider text limits correctly; rich-text facet indices refer to UTF-8 bytes, and exact linked identities and destinations matter.
- Treat public counts as observed counters, not impressions, click-through rate, unique people or historical engagement unless separately supported by matching data.
- Distinguish a proposed draft, an authorized read, and publication approval. Nothing in this pack performs publication, scheduling or engagement actions.
- Respect moderation, deletion, rate limits, privacy and copyright. Never collect private or unnecessary personal details or circumvent restricted access.

## Official references

- [Bluesky posts guide](https://docs.bsky.app/docs/advanced-guides/posts)
- [Bluesky rich text](https://docs.bsky.app/docs/advanced-guides/post-richtext)
- [Bluesky HTTP API reference](https://endpoints.bsky.app/)
- [AT Protocol identity guide](https://atproto.com/guides/identity)
- [AT URI specification](https://atproto.com/specs/at-uri-scheme)
- [Handle specification](https://atproto.com/specs/handle)
- [Bluesky community guidelines](https://bsky.social/about/support/community-guidelines)
- [Bluesky Terms of Service](https://bsky.social/about/support/tos)
- [Bluesky privacy policy](https://bsky.social/about/support/privacy-policy)
- [Bluesky rate limits](https://docs.bsky.app/docs/advanced-guides/rate-limits)
- [Search posts reference](https://docs.bsky.app/docs/api/app-bsky-feed-search-posts)
- [Author feed reference](https://docs.bsky.app/docs/api/app-bsky-feed-get-author-feed)
- [Post thread reference](https://docs.bsky.app/docs/api/app-bsky-feed-get-post-thread)
- [Profile reference](https://docs.bsky.app/docs/api/app-bsky-actor-get-profile)
- [Get posts reference](https://docs.bsky.app/docs/api/app-bsky-feed-get-posts)
