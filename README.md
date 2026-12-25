# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-25T23:00:42+00:00 · 164 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 10 | 25 | +0.27% | 52% | 0 | – | – |
| cn | 蓝筹收益质量 | 10 | 25 | +1.51% | 68% | 0 | – | – |
| cn | 资金热度 | 10 | 25 | -2.26% | 40% | 0 | – | – |
| cn | 双低选股 | 10 | 25 | +1.60% | 64% | 0 | – | – |
| cn | 低波质量 | 10 | 25 | +0.43% | 60% | 0 | – | – |
| cn | 趋势质量 | 10 | 25 | +0.05% | 32% | 0 | – | – |
| cn | 超跌反转 | 10 | 25 | +0.04% | 44% | 0 | – | – |
| cn | 稳健价值 | 10 | 25 | +2.82% | 68% | 0 | – | – |
| cn | 缩量回踩 | 10 | 25 | -0.51% | 48% | 0 | – | – |
| cn | 放量突破 | 10 | 18 | +1.43% | 44% | 0 | – | – |
| hk | 全球低估值 | 9 | 20 | +1.48% | 70% | 0 | – | – |
| in | 全球低估值 | 9 | 20 | +0.19% | 55% | 0 | – | – |
| jp | 全球低估值 | 10 | 20 | +0.59% | 50% | 0 | – | – |
| kr | 全球低估值 | 9 | 20 | -0.95% | 35% | 0 | – | – |
| tw | 全球低估值 | 9 | 20 | +1.14% | 70% | 0 | – | – |
| us | 全球低估值 | 9 | 20 | +1.21% | 70% | 0 | – | – |
| us | US Momentum Quality | 9 | 20 | -0.18% | 35% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-25T11:11:12+00:00: 11/11 strategies ok (4 skipped)
- **us** finished 2026-12-25T23:00:37+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
