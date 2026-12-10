# Before / after: a merged minor's pass-through token goes to the major

Hotseat games, 4 players, seed 1. Load one with **New Game → Import hotseat game** and paste the file's content.

| File | Load on | What you see at the end |
|---|---|---|
| `before.json` (897 actions) | master and PR branch | Bot 1 has chosen to merge minor L. L holds the Star Harbor Trading Company token in Edinburgh (G26), placed at action 197. |
| `after.json` (898 actions) | master and PR branch | L merges into GSWR. On the PR branch: "GSWR takes the Star Harbor Trading Company token on G26 (Edinburgh) from L", and GSWR has Edinburgh as its pass-through city. On master the token still belongs to the closed minor L, and GSWR has none. |

Rule: RB §10.5 (the major takes the minor's tokens on the map, and declines any in a hex where it already has a token); RB §14.5 (the placed token belongs to the RR: "Put the marker on the RR's charter").

## Origin and limits

- Rule-based bots on every seat, played locally. Two moves were set by hand: action 197 (Bot 1, who owns SHTC, places its token for L) and actions 897/898 (Bot 1 merges L into GSWR). The bots never use SHTC or merge a minor on their own.
- The bot script buys a depot train in half of the cases where a bot would pass, so the phases move on.
- Checked by replaying both files in the engine (MRI, strict load) on master `563d58277` and on the PR branch `f9c3f5177`.
- Not checked: the import in a real browser, the Opal replay, and whether the other moves are rule-conform.
- Not shown here: the case where the major already has a token in the hex (the token is removed); the specs cover it.
