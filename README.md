# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-23T23:07:26+00:00 · 136 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 8 | 15 | +0.50% | 47% | 0 | – | – |
| cn | 蓝筹收益质量 | 8 | 15 | +1.01% | 60% | 0 | – | – |
| cn | 资金热度 | 8 | 15 | -1.27% | 40% | 0 | – | – |
| cn | 双低选股 | 8 | 15 | +0.68% | 47% | 0 | – | – |
| cn | 低波质量 | 8 | 15 | -0.76% | 40% | 0 | – | – |
| cn | 趋势质量 | 8 | 15 | +0.58% | 33% | 0 | – | – |
| cn | 超跌反转 | 8 | 15 | +0.06% | 40% | 0 | – | – |
| cn | 稳健价值 | 8 | 15 | +0.85% | 53% | 0 | – | – |
| cn | 缩量回踩 | 8 | 15 | -2.06% | 27% | 0 | – | – |
| cn | 放量突破 | 8 | 8 | -2.28% | 25% | 0 | – | – |
| hk | 全球低估值 | 8 | 10 | +1.31% | 70% | 0 | – | – |
| in | 全球低估值 | 8 | 10 | +0.09% | 50% | 0 | – | – |
| jp | 全球低估值 | 8 | 10 | +0.45% | 50% | 0 | – | – |
| kr | 全球低估值 | 8 | 10 | -2.47% | 30% | 0 | – | – |
| tw | 全球低估值 | 8 | 10 | +0.87% | 70% | 0 | – | – |
| us | 全球低估值 | 8 | 10 | +1.32% | 80% | 0 | – | – |
| us | US Momentum Quality | 8 | 10 | -0.03% | 30% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-23T11:14:23+00:00: 15/15 strategies ok
- **us** finished 2026-12-23T23:07:13+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
