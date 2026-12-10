<div align="center">

# Build Order

**Turn Age of Empires II strategy guides into measurable practice programs.**

[buildorder.gg](https://buildorder.gg) · [Watcher client](https://github.com/buildorder-gg/watcher) · [LinkedIn](https://www.linkedin.com/company/buildorder-gg)

</div>

---

## The problem

Top Age of Empires II players sell guides and coaching on general platforms — Patreon,
Discord, Metafy. That model breaks on both sides:

- **For the player** — a PDF and a video do not show execution errors. After a match you
  still do not know *why* your build order was late, or what to fix in the next game.
- **For the creator** — subscribers churn once they have downloaded the guides, and live
  one-on-one sessions are capped by the creator's available hours.

## What we do

`buildorder.gg` connects strategy guides directly to `.aoe2record` replay files, so a static
guide becomes something you can actually be measured against.

| Module | What it does | Model |
|---|---|---|
| **Practice Engine** | Parses your replays, scores each match, tracks one active program (one civilization + one build order), and returns two lines of feedback. | Free |
| **Creator Space** | Creator pages, build order extraction from a reference replay, and subscriber-only build orders. | Monthly subscription, platform fee |
| **Store & Coach Sessions** | Build order packs, annotated replay packs, asynchronous replay reviews, live sessions. | Direct payments |

## How the score works

Every match gets a **deterministic score from 0 to 100**, computed by the backend from
measurable checkpoints — never by a language model:

- age click times
- key structure times
- Town Center idle time
- villager count at each age click

The profile page charts the last 20 matches of your active program and highlights the error
you repeat most. After each game you get two sentences: where the build order broke
(`first_break`), and one drill for the next match (`next_game_drill`).

## Repositories

| Repository | What it is |
|---|---|
| [**watcher**](https://github.com/buildorder-gg/watcher) | The local client. Watches your AoE2:DE savegame folder and syncs new replays. Rust, ~2 MB, no runtime dependencies. |

## Where we are

- **Phase 1 — Player practice** *(current)*: score engine, active programs, progress chart,
  two-line feedback. Exit criterion: the tool measurably improves our own match execution
  before we promote it.
- **Phase 2 — Content**: 5 to 10 well-known public build orders, with credit and links to
  their original creators.
- **Phase 3 — Creators and payments**: visibility controls, replay-to-build-order extraction,
  Stripe Connect, timeline annotation for coaches.

## Get started

1. Create an account at [buildorder.gg](https://buildorder.gg)
2. Download the client for your platform from the app's settings
3. Play — your games appear in the app a few seconds after they end

## Links

- Website — [buildorder.gg](https://buildorder.gg)
- LinkedIn — [company/buildorder-gg](https://www.linkedin.com/company/buildorder-gg)
- Email — [jchonde@buildorder.gg](mailto:jchonde@buildorder.gg)

<!--
TODO — profils sociaux à ajouter dès qu'ils existent (aucune URL inventée ici) :
  - Linktree        : https://linktr.ee/<handle>
  - Product Hunt    : https://www.producthunt.com/products/<slug>
  - Buy Me a Coffee : https://www.buymeacoffee.com/<handle>
-->