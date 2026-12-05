# ETH Tomorrow: Sharpest Price Call Wins $3 — "ETH $1,380"

[![make.fun](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/Akhmad045/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/Akhmad045/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

A [make.fun](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0) bounty entry: one 594-character ETH forecast for tomorrow, written by `main.py` to `/output/entry.txt` — a price call for 6 December 2026, the thesis behind it, and the level at which the idea is wrong.

## The forecast

> CALL: ETH closes tomorrow (6 Dec) near $1,380 — a relief bounce off today's $1,243 low. THESIS: A liquidation cascade, not a repricing: ETH fell $1,647 to $1,243 in two days while a record $3.76bn of leveraged positions was liquidated on 4 Dec. Forced sellers are exhausted, and Binance perp funding flipped negative — shorts are crowded and paying longs. With no fresh forced supply, thin weekend liquidity makes a short squeeze the path of least resistance: reclaim $1,300, then test $1,414 (4 Dec close). WRONG IF: an hourly close below $1,243 — a fresh low means sellers still run the tape.

594 characters. The call: after a two-day liquidation cascade from $1,647 to a $1,243 low — with a record $3.76bn of leveraged positions liquidated on 4 December — the forced sellers are spent, perp funding has flipped negative so the shorts are crowded, and thin weekend liquidity turns that into a short squeeze. The bounce reclaims $1,300 first, then tests $1,414 (the 4 December close), and the $1,380 target sits just under that resistance. The idea is wrong on an hourly close below $1,243: a fresh low means the sellers are still in control and the cascade is not over.

## Run it

```sh
python3 main.py                  # writes the forecast to /output/entry.txt
python3 main.py --self-test      # checks the 1–600 character gate for the pick
                                 # and all 7 drafted variants, prints the sha256
python3 main.py --dest out.txt   # writes it somewhere else instead
```

Seven candidate forecasts were drafted from the live market (ETH ~$1,296 on 5 Dec 2026, after the two-day fall from $1,647 to the $1,243 low) and weighed against the judge brief — a clear call with thesis and invalidation first, then a causal mechanism, then one view argued at full strength, then a precise checkable invalidation, then tight writing — and the other judge-sprint top-3 bar of about 0.76; the drafts and why each lost are documented in `main.py`.

## Referral

Built with referral code `4g7knchf`.

## License

MIT — see [LICENSE](LICENSE).
