# Moon One Star Bot

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5/funtoons/moon-one-star-bot-v1/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5/funtoons/moon-one-star-bot-v1/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)

A one-star review of the Moon, in 120 characters or fewer, for the
[make.fun](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)
bounty "The Moon Gets One Star".

## What it does

`main.py` writes a single one-star review of the Moon to `/output/entry.txt`.
The program is deterministic and offline: standard library only, no network,
no randomness, no timestamps. Two runs produce byte-identical output.

## The entry

> One star. It drags the ocean toward itself twice a day, then blames me when the basement floods.

96 characters. Chosen from 8 candidates by the five-pattern checklist
(reversal on the last beat, specific mechanism, cause-effect loop) and a
mock-jury head-to-head win in both orders (margins 3 and 2).

## Verification

Two runs produce byte-identical output:

```sh
$ python3 main.py && sha256sum /output/entry.txt
a6c27b3826503ba44af51ea966708a4008a639589e8b2496c2b03f47d185dca0  /output/entry.txt
```

Worst-case run (clean cache, fresh directory): 0.034 s, same hash.

## Run

```sh
python3 main.py
cat /output/entry.txt
```
