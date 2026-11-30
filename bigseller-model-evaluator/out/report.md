# BigSeller NVIDIA Stable Model Evaluation Report

- Updated: 2026-11-30T11:32:07.809Z
- Source runs: 3
- Winner: `nvidia/nemotron-3.5-bolt-e4b`
- Fallbacks: `poolside/laguna-xs-2.1`, `nvidia/nemotron-3.5-lightning-30b-a3b`, `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`, `stepfun-ai/step-5-preview`
- Runtime selection policy: runtime-eligible-quality-warning
- Runtime eligible models: 5
- Warning: no runtime-eligible model reached the hard-pass quality threshold; selected models are fast enough but need manual title-quality review before production use.

## Stable Ranking

| # | Model | Runtime | Final | Quality | Hard Pass | Success | Runtime Stable | Avg Latency | Max Latency | Runs |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `nvidia/nemotron-3.5-bolt-e4b` | yes | 55 | 57 | 0.0% | 100.0% | 100.0% | 407ms | 501ms | 3/3 |
| 2 | `poolside/laguna-xs-2.1` | yes | 54 | 56 | 0.0% | 100.0% | 100.0% | 657ms | 1254ms | 3/3 |
| 3 | `nvidia/nemotron-3.5-lightning-30b-a3b` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 1121ms | 2588ms | 3/3 |
| 4 | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 1446ms | 5957ms | 3/3 |
| 5 | `stepfun-ai/step-5-preview` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 3353ms | 6978ms | 3/3 |
| 6 | `nvidia/ising-calibration-1.5-31b` | no | 53 | 57 | 0.0% | 100.0% | 66.7% | 1453ms | 8256ms | 3/3 |
| 7 | `nvidia/riva-translate-4b-instruct-v2` | no | 13 | 5 | 0.0% | 100.0% | 33.3% | 4906ms | 7495ms | 3/3 |
| 8 | `nvidia/nemotron-3-ultra-550b-a55b` | no | 12 | 0 | 0.0% | 100.0% | 66.7% | 3993ms | 10926ms | 3/3 |
| 9 | `mistralai/mistral-large-4-1t-a52b` | no | 5 | 0 | 0.0% | 53.8% | 0.0% | 6919ms | 13678ms | 3/3 |
| 10 | `moonshotai/kimi-k3.1-pro` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 11 | `z-ai/glm-5.3-flash` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 12 | `google/gemma-3-12b-it` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 13 | `google/gemma-3-4b-it` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 14 | `fastino/gliner2-pii` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 15 | `minimaxai/minimax-m3.1-flash` | no | 2 | 0 | 0.0% | 2.6% | 0.0% | 14365ms | 14365ms | 3/3 |

## Runtime Exclusions
- `nvidia/ising-calibration-1.5-31b`: max latency 8256ms > 8000ms
- `nvidia/riva-translate-4b-instruct-v2`: runtime eligible rate 0.333 < 0.5
- `nvidia/nemotron-3-ultra-550b-a55b`: max latency 10926ms > 8000ms
- `mistralai/mistral-large-4-1t-a52b`: avg latency 6919ms > 6000ms; max latency 13678ms > 8000ms; success rate 0.538 < 0.8; timeout failure rate 0.205 > 0.1; runtime eligible rate 0.000 < 0.5
- `moonshotai/kimi-k3.1-pro`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `z-ai/glm-5.3-flash`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `google/gemma-3-12b-it`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `google/gemma-3-4b-it`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `fastino/gliner2-pii`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `minimaxai/minimax-m3.1-flash`: avg latency 14365ms > 6000ms; max latency 14365ms > 8000ms; success rate 0.026 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
