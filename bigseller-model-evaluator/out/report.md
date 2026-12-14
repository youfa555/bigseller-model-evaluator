# BigSeller NVIDIA Stable Model Evaluation Report

- Updated: 2026-12-14T17:28:33.979Z
- Source runs: 3
- Winner: `poolside/laguna-xs-2.1`
- Fallbacks: `nvidia/riva-translate-4b-instruct-v2`, `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`, `z-ai/glm-5.3-flash`
- Runtime selection policy: runtime-eligible-quality-warning
- Runtime eligible models: 4
- Warning: no runtime-eligible model reached the hard-pass quality threshold; selected models are fast enough but need manual title-quality review before production use.

## Stable Ranking

| # | Model | Runtime | Final | Quality | Hard Pass | Success | Runtime Stable | Avg Latency | Max Latency | Runs |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `poolside/laguna-xs-2.1` | yes | 55 | 57 | 0.0% | 100.0% | 100.0% | 1029ms | 4677ms | 3/3 |
| 2 | `nvidia/riva-translate-4b-instruct-v2` | yes | 18 | 5 | 0.0% | 100.0% | 100.0% | 671ms | 776ms | 3/3 |
| 3 | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 1837ms | 5304ms | 3/3 |
| 4 | `z-ai/glm-5.3-flash` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 2647ms | 7180ms | 3/3 |
| 5 | `nvidia/ising-calibration-1.5-31b` | no | 58 | 78 | 0.0% | 2.6% | 0.0% | 9617ms | 9617ms | 3/3 |
| 6 | `thinkingmachines/inkling-2-mini` | no | 12 | 0 | 0.0% | 100.0% | 66.7% | 1557ms | 11018ms | 3/3 |
| 7 | `nvidia/nemotron-3.5-lightning-30b-a3b` | no | 12 | 0 | 0.0% | 100.0% | 66.7% | 1622ms | 9638ms | 3/3 |
| 8 | `nvidia/nemotron-3-ultra-550b-a55b` | no | 9 | 0 | 0.0% | 97.4% | 33.3% | 5805ms | 10284ms | 3/3 |
| 9 | `minimaxai/minimax-m3.1-flash` | no | 4 | 0 | 0.0% | 48.7% | 0.0% | 6798ms | 12633ms | 3/3 |
| 10 | `thinkingmachines/inkling-2-small` | no | 3 | 0 | 0.0% | 25.6% | 0.0% | 10537ms | 14259ms | 3/3 |
| 11 | `moonshotai/kimi-k3.1-pro` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 12 | `nvidia/nemotron-3.5-bolt-e4b` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 13 | `google/gemma-3-12b-it` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 14 | `google/gemma-3-4b-it` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 15 | `fastino/gliner2-pii` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 16 | `perplexity-ai/pplx-decider-v1.3` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 17 | `stepfun-ai/step-5-preview` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 18 | `mistralai/mistral-large-4-1t-a52b` | no | 2 | 0 | 0.0% | 7.7% | 0.0% | 12378ms | 14834ms | 3/3 |

## Runtime Exclusions
- `nvidia/ising-calibration-1.5-31b`: avg latency 9617ms > 6000ms; max latency 9617ms > 8000ms; success rate 0.026 < 0.8; timeout failure rate 0.256 > 0.1; runtime eligible rate 0.000 < 0.5
- `thinkingmachines/inkling-2-mini`: max latency 11018ms > 8000ms
- `nvidia/nemotron-3.5-lightning-30b-a3b`: max latency 9638ms > 8000ms
- `nvidia/nemotron-3-ultra-550b-a55b`: max latency 10284ms > 8000ms; runtime eligible rate 0.333 < 0.5
- `minimaxai/minimax-m3.1-flash`: avg latency 6798ms > 6000ms; max latency 12633ms > 8000ms; success rate 0.487 < 0.8; runtime eligible rate 0.000 < 0.5
- `thinkingmachines/inkling-2-small`: avg latency 10537ms > 6000ms; max latency 14259ms > 8000ms; success rate 0.256 < 0.8; timeout failure rate 0.410 > 0.1; runtime eligible rate 0.000 < 0.5
- `moonshotai/kimi-k3.1-pro`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `nvidia/nemotron-3.5-bolt-e4b`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `google/gemma-3-12b-it`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `google/gemma-3-4b-it`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `fastino/gliner2-pii`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `perplexity-ai/pplx-decider-v1.3`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `stepfun-ai/step-5-preview`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `mistralai/mistral-large-4-1t-a52b`: avg latency 12378ms > 6000ms; max latency 14834ms > 8000ms; success rate 0.077 < 0.8; timeout failure rate 0.333 > 0.1; runtime eligible rate 0.000 < 0.5
