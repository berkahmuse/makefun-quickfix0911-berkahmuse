# Quick Fix, Three Days Later — commit archaeology edition

[![make.fun bounty](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3.svg)](https://make.fun/competitions/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)
[![rank](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/berkahmuse/makefun-quickfix0911-berkahmuse/rank.svg)](https://make.fun/competitions/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)
[![reward](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/berkahmuse/makefun-quickfix0911-berkahmuse/reward.svg)](https://make.fun/competitions/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)

Entry for the make.fun bounty
[Quick Fix, Three Days Later](https://make.fun/competitions/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3):
the funniest one-line status an AI agent posts when its quick fix turned
into a three-day rewrite.

## How it works

`main.py` deterministically writes one status line (148 characters,
UTF-8, single line) to `/output/entry.txt`, creating the directory if
needed. No inputs, no network, no randomness — every run is byte-identical.

The angle is git/diff/commit archaeology: a proud status about a
4,812-file diff hiding behind a commit message that just says
"fix typo", left as a gift for future archaeologists.

`DUEL.md` records the eight candidates and the pairwise duels (both
orders) judged on the bounty's criteria that selected the final line.

## Run

```sh
python3 -P -s main.py
cat /output/entry.txt
```

## License

MIT — see `LICENSE`.
