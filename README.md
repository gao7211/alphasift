# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2027-01-01T23:02:13+00:00 · 231 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 14 | 45 | +0.82% | 47% | 0 | – | – |
| cn | 蓝筹收益质量 | 14 | 45 | +1.70% | 71% | 0 | – | – |
| cn | 资金热度 | 14 | 45 | -2.90% | 31% | 0 | – | – |
| cn | 双低选股 | 14 | 45 | +1.67% | 67% | 0 | – | – |
| cn | 低波质量 | 14 | 45 | +0.77% | 58% | 0 | – | – |
| cn | 趋势质量 | 14 | 45 | -0.11% | 33% | 0 | – | – |
| cn | 超跌反转 | 14 | 45 | -0.78% | 44% | 0 | – | – |
| cn | 稳健价值 | 14 | 45 | +2.22% | 64% | 0 | – | – |
| cn | 缩量回踩 | 14 | 45 | -0.11% | 47% | 0 | – | – |
| cn | 放量突破 | 14 | 36 | +0.92% | 47% | 0 | – | – |
| hk | 全球低估值 | 13 | 40 | +2.03% | 80% | 0 | – | – |
| in | 全球低估值 | 14 | 45 | +0.53% | 58% | 0 | – | – |
| jp | 全球低估值 | 13 | 40 | +2.07% | 70% | 0 | – | – |
| kr | 全球低估值 | 12 | 35 | +0.78% | 54% | 0 | – | – |
| tw | 全球低估值 | 13 | 40 | +1.83% | 75% | 0 | – | – |
| us | 全球低估值 | 13 | 40 | +0.67% | 57% | 0 | – | – |
| us | US Momentum Quality | 13 | 40 | -0.36% | 42% | 0 | – | – |

## Latest session

- **asia** finished 2027-01-01T11:16:14+00:00: 1/1 strategies ok (14 skipped)
- **us** finished 2027-01-01T23:01:49+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
