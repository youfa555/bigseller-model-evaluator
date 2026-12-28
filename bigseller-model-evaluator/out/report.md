# BigSeller NVIDIA Stable Model Evaluation Report

- Updated: 2026-12-28T09:57:01.917Z
- Source runs: 3
- Winner: `nvidia/nemotron-3.5-lightning-30b-a3b`
- Fallbacks: `thinkingmachines/inkling-2-mini`
- Runtime selection policy: runtime-eligible-quality-warning
- Runtime eligible models: 2
- Warning: no runtime-eligible model reached the hard-pass quality threshold; selected models are fast enough but need manual title-quality review before production use.

## Stable Ranking

| # | Model | Runtime | Final | Quality | Hard Pass | Success | Runtime Stable | Avg Latency | Max Latency | Runs |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `nvidia/nemotron-3.5-lightning-30b-a3b` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 2233ms | 6681ms | 3/3 |
| 2 | `thinkingmachines/inkling-2-mini` | yes | 14 | 0 | 0.0% | 100.0% | 100.0% | 2771ms | 5587ms | 3/3 |
| 3 | `poolside/laguna-xs-2.1` | no | 45 | 58 | 0.0% | 28.2% | 0.0% | 9212ms | 12741ms | 3/3 |
| 4 | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | no | 12 | 0 | 0.0% | 100.0% | 66.7% | 2658ms | 10582ms | 3/3 |
| 5 | `qwen/qwen4-35b-a3b` | no | 4 | 0 | 0.0% | 33.3% | 0.0% | 3329ms | 8321ms | 3/3 |
| 6 | `minimaxai/minimax-m3.1-flash` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 7 | `moonshotai/kimi-k3.1-pro` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 8 | `z-ai/glm-5.3-flash` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 9 | `nvidia/nemotron-3-ultra-550b-a55b` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 10 | `nvidia/nemotron-3.5-bolt-e4b` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 11 | `nvidia/nemotron-3.5-decision-8b` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 12 | `google/gemma-3-12b-it` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 13 | `google/gemma-3-4b-it` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 14 | `nvidia/riva-translate-4b-instruct-v2` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 15 | `fastino/gliner2-pii` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 16 | `nvidia/ising-calibration-1.5-31b` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 17 | `perplexity-ai/pplx-decider-v1.3` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 18 | `stepfun-ai/step-5-preview` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |
| 19 | `thinkingmachines/inkling-2-small` | no | 2 | 0 | 0.0% | 0.0% | 0.0% | -ms | -ms | 3/3 |

## Runtime Exclusions
- `poolside/laguna-xs-2.1`: avg latency 9212ms > 6000ms; max latency 12741ms > 8000ms; success rate 0.282 < 0.8; timeout failure rate 0.410 > 0.1; runtime eligible rate 0.000 < 0.5
- `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`: max latency 10582ms > 8000ms
- `qwen/qwen4-35b-a3b`: max latency 8321ms > 8000ms; success rate 0.333 < 0.8; timeout failure rate 0.154 > 0.1; runtime eligible rate 0.000 < 0.5
- `minimaxai/minimax-m3.1-flash`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `moonshotai/kimi-k3.1-pro`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `z-ai/glm-5.3-flash`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `nvidia/nemotron-3-ultra-550b-a55b`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `nvidia/nemotron-3.5-bolt-e4b`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `nvidia/nemotron-3.5-decision-8b`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `google/gemma-3-12b-it`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `google/gemma-3-4b-it`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `nvidia/riva-translate-4b-instruct-v2`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `fastino/gliner2-pii`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `nvidia/ising-calibration-1.5-31b`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `perplexity-ai/pplx-decider-v1.3`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; runtime eligible rate 0.000 < 0.5
- `stepfun-ai/step-5-preview`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
- `thinkingmachines/inkling-2-small`: avg latency 0ms > 6000ms; max latency 0ms > 8000ms; success rate 0.000 < 0.8; timeout failure rate 0.231 > 0.1; runtime eligible rate 0.000 < 0.5
