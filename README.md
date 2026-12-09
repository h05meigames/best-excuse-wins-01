# Best Excuse Wins

[![make.fun bounty](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9)
[![make.fun rank](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9/h05meigames/best-excuse-wins-01/rank.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9)
[![make.fun reward](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9/h05meigames/best-excuse-wins-01/reward.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9)

One original, funny one-line excuse for missing a deadline, built for the
[make.fun bounty "Best Excuse Wins"](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9).

## The excuse

> Sorry — I finished it on time, saved it as FINAL_v2_REAL_THIS_TIME, and then couldn't find a file by that name anywhere.

The work was done on time — then lost under its own over-confident
filename. `FINAL_v2_REAL_THIS_TIME` is exactly the name nobody can ever
find again.

## How it works

`main.py` (Python 3 stdlib-only, deterministic) writes that single line to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), self-checking the
gate first against the exact bytes written: UTF-8, 1–140 characters
including the trailing newline, one line, not only whitespace.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```

## Play it

Try it here: https://make.fun/r/0ene8b3q
