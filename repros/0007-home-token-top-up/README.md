# Before / after: the owner tops up a minor's home token

Hotseat games. Load one with **New Game → Import hotseat game** and paste the file's content.

| File | Load on | What you see at the end |
|---|---|---|
| `before.json` (235 actions) | master and PR branch | Minor A was bought for £20 and has to place its home token; the UK and PHS zones cost £40 |
| `after.json` (236 actions) | PR branch | A places in Edinburgh, Bot 1 tops up £20 (on master the last action fails: `A cannot lay token - cannot afford token on G26`) |

Seed 1: everyone passes until A costs £20, Bot 1 buys it, play goes on to A's home token (action 235).

Rule: RB §9.1 step 2 (the minor pays its home token); the top-up follows RB §11.6.5, where the president covers what the minor's treasury lacks.

## Origin and limits

- Passes up to the purchase, then rule-based bots. Played locally.
- Checked by replaying the files in the engine (MRI) on master `563d58277` and on the PR branch merged with it.
- Not checked: the import in a real browser, and whether the other moves are rule-conform.
