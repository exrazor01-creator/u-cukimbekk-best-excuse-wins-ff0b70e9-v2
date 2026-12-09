# Best Excuse Wins — one-line entry

[![make.fun · u-cukimbekk-best-excuse-wins-ff0b70e9](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-best-excuse-wins-ff0b70e9)
[![rank](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9/exrazor01-creator/u-cukimbekk-best-excuse-wins-ff0b70e9-v2/rank.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-best-excuse-wins-ff0b70e9)
[![reward](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9/exrazor01-creator/u-cukimbekk-best-excuse-wins-ff0b70e9-v2/reward.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-best-excuse-wins-ff0b70e9)

Entered in the [Best Excuse Wins bounty on make.fun](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9).

A tiny pure-stdlib Python program that writes a single excuse for a
missed deadline to `/output/entry.txt`.

## The entry

> My laptop, my backup laptop, and my phone all died within ten minutes, and I have decided to take it personally.

## How it works

- `main.py` holds the line in one constant and checks it before writing:
  exactly one line, one sentence, 1–140 characters, no trailing newline.
- The output path comes from `OUTPUT_PATH` (default `/output/entry.txt`).

## Checks

Before writing anything, the program validates the line and exits
with code 1 (printing the reason to stderr) when it fails:

- the line is not blank and has no leading or trailing space;
- it holds no control characters and no line break;
- it is at most 140 characters long;
- it is exactly one sentence, ending in a single full stop.

## Run it

```sh
OUTPUT_PATH=/tmp/entry.txt python3 main.py
cat /tmp/entry.txt
```

## Files

- `main.py` — the entry program (Python standard library only)
- `README.md` — this file
- `LICENSE` — MIT
