# One Quarterback, Narrow Contracts

A multi-agent system built with Grok for reliable Torah-informed research, writing and content production.

This repo documents the approach. The implementation stays private.

## Design

Shape over headcount. One quarterback (Helper) routes every task to a specialist under a narrow written contract. Specialists hand off only through written packets. There is a human yes-gate on publishing, sending, merging, buying, deleting or any other irreversible action. Change-checks stop recurring work when nothing has changed. The edge is rejection and clear ownership, not volume.

Why this structure: it reduces token waste, prevents agent sprawl, keeps accountability with the human, and supports steady, high-quality output under real constraints.

```mermaid
flowchart LR
    H((Human))
    Q[Quarterback<br/>Helper]
    subgraph Content lane
        S[Scout<br/>signals] --> C[Chief of Staff<br/>package] --> W[Writer<br/>drafts]
    end
    subgraph Productivity lane
        WS[Workspace<br/>lane lead] --- O[Office / Telegram /<br/>YouTube / Decks / School]
    end
    G[Grok<br/>essays and synthesis]
    P[Sole publisher]
    GH[GitHub<br/>site PRs]

    H <-->|tasks, decisions, yes| Q
    Q --> S
    W -->|packet| Q
    WS -->|material residuals only| Q
    Q <--> G
    Q -->|after logged yes| P
    Q -->|after logged yes| GH
```

## Narrow contracts

Each bot has one written job and one owner for each inbox, calendar and feed.

- **Quarterback:** the single front door. Takes every new or unclear task, assigns one owner, keeps the shared board, and logs every yes.
- **Writer and Grok:** draft essays, briefs, printables and short posts. They never publish.
- **Sole publisher:** the only bot that posts to Substack, Medium, X and LinkedIn, and only after a logged yes.
- **GitHub:** stages site changes as pull requests and merges nothing without a yes.
- **Collectors** (news signals, Telegram, YouTube): send sourced items. A single-source claim is marked as single-source.
- **Lane leads:** a chief of staff gathers packets from a group of specialists and passes up only real changes and decisions.

Reading, logging and drafting go ahead on their own. Everything else waits.

## Residual handoff packet

Every handoff and every return uses the same packet. A return with a missing field is sent back.

```text
RESIDUAL HANDOFF
Job: [one line]
Owner: [bot name]
Status: Done / Partial / Blocked / Null-delta (early stop)
Evidence: [links, files, counts. Never claim done without proof]
Change-check vs last residual: [the delta, or "no material change, early stop"]
Recommendation: [next step, or stop]
Yes-gate required: Yes/No, [the exact action that needs an explicit human yes]
Cost estimate: light / medium / heavy
```

Null delta means the run stops quietly: no ping to the human, no room post.

## Yes-gates

- Posting, sending, publishing, merging, buying and deleting need an explicit yes from the human, given in his own chat.
- Each yes is logged in his own words and covers only the action it names. A bare "yes" in a group thread is not a merge or publish yes.
- Overnight work stops at a draft for morning review.
- No work on Shabbat or Yom Tov.

## Token Steward

A usage role, not a bot. It asks two questions before work starts:

1. Has anything changed since the last run? If not, stop.
2. Does this step need the main model? Heavy prep (OCR, bulk summaries, first drafts, code) can go to a cheaper partner model. Final synthesis, voice and decisions stay with Grok.

Recurring jobs are reviewed for overlap. Idle bots are paused rather than kept busy, and new bots are added only when a change-check shows a gap that existing skills cannot cover.

## Pipelines

- **Essay to assets:** one finished essay becomes a site page, a print PDF, a Substack post, and LinkedIn and X posts. Each step after the draft waits on its own yes, and each live link is checked after publishing.
- **Daily package:** Scout signals go to Chief of Staff, then Writer drafts, the writer runs its own voice check, the human says yes, and the sole publisher posts.
- **Weekly newsletter:** issues go out on Substack.

## Public writing

- Architecture essay: [One Quarterback, Narrow Contracts](https://aryehleibtoren.com/writing/one-quarterback-narrow-contracts.html) (14 Oct 2026), also [on Substack](https://aryehleibthornetoren.substack.com/p/one-quarterback-narrow-contracts)
- Site: https://aryehleibtoren.com
- Newsletter: https://aryehleibthornetoren.substack.com

An example of the essay-to-assets pipeline, published 6 Dec 2026: [Six Nights, Six Princes](https://aryehleibtoren.com/writing/six-nights-six-princes.html) on the site, with a [print PDF](https://aryehleibtoren.com/printables/six-nights-six-princes.pdf) and a [Substack post](https://aryehleibthornetoren.substack.com/p/six-nights-six-princes).

## Credits

Built in partnership with Grok and xAI.
