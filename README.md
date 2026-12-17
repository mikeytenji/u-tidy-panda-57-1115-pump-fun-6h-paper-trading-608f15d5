# Pump.fun 6h Paper Trading — Multi-Book Young-Curve Ladder

[![make.fun competition](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5) [![rank](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/mikeytenji/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5) [![reward](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/mikeytenji/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)

A deterministic replay bot for the make.fun pump.fun six-hour paper-trading bounty. It reads only delivered harness data — no clock, no randomness — so repeated runs over the same window agree byte for byte.

## Strategy

- **Multi-book ladders.** Up to five ladders run side by side as separate books, ranked by current reserve depth. The leader book may grow toward most of the equity, the second book gets a smaller cap, and followers smaller still, so skimmed profit rotates into fresh seeds instead of idling.
- **Narrow organic seeds.** A seed needs a young curve (age at most 50 slots), reserve already in a modest 16–25 SOL band, few distinct non-creator buyers, a creator who bought almost nothing and never sold, and a reserve peak printed on the current slot. The seed itself is small; size is earned later by adds.
- **Limited re-entry.** A coin already harvested can be re-entered when it prints a fresh peak in a higher reserve band, well above where the earlier ladder left it.
- **Pyramiding into strength.** Adds require a recent peak, reserve above the seed reserve, and a price-multiple ceiling. A shallow retrace from a recent peak, with reserve still far above the seed, earns a smaller dip-pyramid add instead.
- **Staged skims.** Winners pay out continuously: skimming starts with a small slice of the bag at the first reserve tier and steps up at the second. Every slice is fitted so its proceeds stay within most of the real reserve it fills against, because the curve refuses a sell asking for more SOL than it really holds.
- **Structural exits.** Losers are cut by time and structure, not ordinary dips: no progress after a fixed age, a collapse under a share of the recorded peak after a real run, or prolonged silence. Reserve routinely dips mid-climb, so tight trailing stops would only amputate winners.
- **Guardrail probes.** Tiny probe round trips on liquid curves, paced by the share of the window already elapsed, keep the distinct-coin guardrail fed when ladders alone touch too few coins. A small cash buffer is always held back so fees never strand an exit.

## Layout

- `main.ts` — the bot (seed/add/skim/exit logic and tuned knobs).
- `vendor/makefun-bot.ts` — the make.fun bot SDK from the competition kit.
