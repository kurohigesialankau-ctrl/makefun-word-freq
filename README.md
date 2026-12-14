# Fastest Top-10 Word Frequency Sprint in Node

[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/kurohigesialankau-ctrl/makefun-word-freq/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/kurohigesialankau-ctrl/makefun-word-freq/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

Top-10 word frequency for lowercase ASCII text, built for speed in Node 22 for make.fun's "Fastest Top-10 Word Frequency Sprint in Node" bounty ($2 USDC, top 3). Bounty: https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636

## How it works

`main.ts` (Node 22, standard library only) reads the only file in `/input`, scans the raw buffer once, and counts words in a custom open-addressing hash table (one interleaved `Int32Array`), verifying every hash hit byte for byte so collisions never merge distinct words. A single final pass keeps only the top ten (count descending, then lexicographic ascending) and writes them to `/output/<id>.out`. No per-occurrence string allocation, no full sort, deterministic, no network.

Run it with:

```sh
node main.ts
```
