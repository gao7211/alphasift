# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-29T11:19:57+00:00 · 196 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 12 | 35 | +0.42% | 49% | 0 | – | – |
| cn | 蓝筹收益质量 | 12 | 35 | +1.89% | 74% | 0 | – | – |
| cn | 资金热度 | 12 | 35 | -2.59% | 37% | 0 | – | – |
| cn | 双低选股 | 12 | 35 | +1.79% | 66% | 0 | – | – |
| cn | 低波质量 | 12 | 35 | +0.91% | 63% | 0 | – | – |
| cn | 趋势质量 | 12 | 35 | -0.53% | 31% | 0 | – | – |
| cn | 超跌反转 | 12 | 35 | -0.02% | 46% | 0 | – | – |
| cn | 稳健价值 | 12 | 35 | +2.82% | 69% | 0 | – | – |
| cn | 缩量回踩 | 12 | 35 | -0.33% | 49% | 0 | – | – |
| cn | 放量突破 | 12 | 28 | +1.00% | 46% | 0 | – | – |
| hk | 全球低估值 | 11 | 30 | +1.79% | 77% | 0 | – | – |
| in | 全球低估值 | 11 | 30 | +0.47% | 57% | 0 | – | – |
| jp | 全球低估值 | 12 | 35 | +2.24% | 71% | 0 | – | – |
| kr | 全球低估值 | 11 | 30 | +0.82% | 57% | 0 | – | – |
| tw | 全球低估值 | 11 | 30 | +2.23% | 77% | 0 | – | – |
| us | 全球低估值 | 10 | 25 | +1.12% | 68% | 0 | – | – |
| us | US Momentum Quality | 10 | 25 | -0.11% | 44% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-29T11:19:13+00:00: 15/15 strategies ok
- **us** finished 2026-12-28T23:08:57+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
