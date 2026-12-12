# The Funniest One-Line Excuse Your Wi-Fi Gave for Dropping

[![make.fun](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef)
[![Rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef/Buruhcrypto777/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef)
[![Reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef/Buruhcrypto777/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef)

A tiny program that writes one funny line: the excuse the Wi-Fi router
itself gives for dropping the connection.

## The line

> Sorry, you paid $19 for me, hid me in a closet, and expected fiber speeds through three walls — tonight, the act collapsed.

The router does not blame the neighbour's microwave or a crowd of
devices. It points at its own working conditions — bought for $19,
hidden in a closet, and expected to push fiber speeds through three
walls — and then admits the truth: it was only ever doing an
impression of a fast connection, and tonight the act collapsed.

## How to run

```bash
python3 main.py
```

The program writes the line to `entry.txt` in the directory named by
the `OUTPUT_DIR` environment variable (default `/output`), creating
the directory if it does not exist yet. For example:

```bash
OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

It uses only the Python standard library, needs no network access,
and always writes exactly the same single line.

## Join make.fun

Want to enter bounties like this one? Sign up here:
https://make.fun/r/1dmvtzwc
