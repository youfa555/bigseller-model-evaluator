# BigSeller NVIDIA Stable Model Evaluation Report

- Updated: 2026-12-07T11:39:14.524Z
- Source runs: 3
- Winner: `nvidia/nemotron-3.5-bolt-e4b`
- Fallbacks: `poolside/laguna-xs-2.1`, `nvidia/riva-translate-4b-instruct-v2`, `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`, `nvidia/nemotron-3.5-lightning-30b-a3b`
- Runtime selection policy: runtime-eligible-quality-warning
- Runtime eligible models: 5
- Warning: no runtime-eligible model reached the hard-pass quality threshold; selected models are fast enough but need manual title-quality review before production use.

## Stable Ranking

| # | Model | Runtime | Final | Quality | Hard Pass | Success | Runtime Stable | Avg Latency | Max Latency | Runs |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `nvidia/nemotron-3.5-bolt-e4b` | yes | 55 | 57 | 0.0% | 100.0% | 100.0% | 427ms | 501ms | 3/3 |
| 2 | `poolside/laguna-xs-2.1` | yes | 55 | 57 | 0.0% | 100.0% | 100.0% | 859ms | 7379ms | 3/3 |
| 3 | `nvidia/riva-translate-4b-instruct-v2` | yes | 18 | 5 | 0.0% | 100.0% | 100.0% | 1324ms | 2638ms | 3/3 |
| 4 | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 1549ms | 3797ms | 3/3 |
| 5 | `nvidia/nemotron-3.5-lightning-30b-a3b` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 1684ms | 6592ms | 3/3 |
| 6 | `nvidia/ising-calibration-1.5-31b` | no | 51 | 55 | 0.0% | 94.9% | 66.7% | 2511ms | 13304ms | 3/3 |
| 7 | `nvidia/nemotron-3-ultra-550b-a55b` | no | 11 | 0 | 0.0% | 94.9% | 66.7% | 4298ms | 12290ms | 3/3 |
| 8 | `thinkingmachines/inkling-2-small` | no | 5 | 0 | 0.0% | 69.2% | 0.0% | 8564ms | 13552ms | 3/3 |
| 9 | `mistralai/mistral-large-4-1t-a52b` | no | 3 | 0 | 0.0% | 25.6% | 0.0% | 9770ms | 14238ms | 3/3 |
| 10 | `stepfun-ai/step-5-preview` | no | 3 | 0 | 0.0% | 15.4% | 0.0% | 13615ms | 14841ms | 3/3 |
| 11 | `moonshotai/kimi-k3.1-pro` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 12 | `z-ai/glm-5.3-flash` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 13 | `google/gemma-3-12b-it` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 14 | `google/gemma-3-4b-it` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 15 | `fastino/gliner2-pii` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 16 | `perplexity-ai/pplx-decider-v1.3` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 17 | `minimaxai/minimax-m3.1-flash` | no | 2 | 0 | 0.0% | 2.6% | 0.0% | 9836ms | 9836ms | 3/3 |

## Runtime Exclusions
- `nvidia/ising-calibration-1.5-31b`: max latency 13304ms > 8000ms
- `nvidia/nemotron-3-ultra-550b-a55b`: max latency 12290ms > 8000ms
- `thinkingmachines/inkling-2-small`: avg latency 8564ms > 6000ms; max latency 13552ms > 8000ms; success rate 0.692 < 0.8; timeout failure rate 0.308 > 0.1; runtime eligible rate 0.000 < 0.5
- `mistralai/mistral-large-4-1t-a52b`: avg latency 9770ms > 6000ms; max latency 14238ms > 8000ms; success rate 0.256 < 0.8; timeout failure rate 0.436 > 0.1; runtime eligible rate 0.000 < 0.5
- `stepfun-ai/step-5-preview`: avg latency 13615ms > 6000ms; max latency 14841ms > 8000ms; success rate 0.154 < 0.8; timeout failure rate 0.282 > 0.1; runtime eligible rate 0.000 < 0.5
- `moonshotai/kimi-k3.1-pro`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.154 > 0.1; runtime eligible rate 0.000 < 0.5
- `z-ai/glm-5.3-flash`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `google/gemma-3-12b-it`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `google/gemma-3-4b-it`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `fastino/gliner2-pii`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `perplexity-ai/pplx-decider-v1.3`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `minimaxai/minimax-m3.1-flash`: avg latency 9836ms > 6000ms; max latency 9836ms > 8000ms; success rate 0.026 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
