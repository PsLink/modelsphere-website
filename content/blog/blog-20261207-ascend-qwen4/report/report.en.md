# Optimizing Eco-Tech/Qwen4-35B-A3B-w4a8 Inference on ASCEND-910B4-1: Experimental Evaluation

## Conclusion

With comparable protocols, both configurations cleared the recorded requirements, with every recorded gate passing at the selected points. Accuracy moved from 63.50% on the Baseline to 61.50% on the Optimized configuration (−2.00 percentage points), while measured total TPM rose from 829,649 TPM to 1,164,756 TPM. On the configured ranking metric the Baseline recorded 3,318,596 TPM and the Optimized configuration 4,659,026 TPM. From the completed scans, the selected eligible case concurrency is 21 for the Baseline and 19 for the Optimized configuration. The recommended configuration is Optimized.

![Total TPM normalized to 8 GPUs](bfcl-normalized-tpm-1-en.svg)

### Optimized configuration

```command
config: 1
```

## 1. Experimental setup and methodology

### 1.1 Experimental environment

```table
type: setup
```

### 1.2 Optimization variables

```table
type: diff
attempt: 1
```

The Optimized configuration changes batching and memory: --max-num-batched-tokens 4096 → 16384 and --gpu-memory-utilization 0.9 → 0.92. It also added environment VLLM_USE_V2_MODEL_RUNNER=1 for the model runner.

### 1.3 Scenario definitions

| Scenario | Workload | What it stands for |
| --- | --- | --- |
| Agent long-context | Fixed question set · bfcl-v4-multi-turn-long-context-v1 · 200 cases per category | Frozen multi-turn tool-use tasks where long context fills each turn's input and the model responds with short tool-call answers. |

## 2. Experimental results

### 2.1 Agent long-context · BFCL V4

![Figure 1 · BFCL V4](bfcl-1-en.svg)

**BFCL V4** uses a frozen official subset. Concurrency counts cases. Rates exclude grading time.

Both configurations ran complete scans with 4 of 4 planned points valid and no failed or canceled points. For the Baseline, the recorded points at case concurrency 8 and 21 were eligible and 21 was selected as the eligible point with the highest ranking value, delivering 63.50% accuracy, 829,649 TPM measured total TPM and 238 cases/hour; the recorded points at case concurrency 35 and 48 missed the per-request speed gate (8.468 tok/s and 6.044 tok/s against the 10.0 tok/s minimum) and were not eligible. For the Optimized configuration, all recorded points at case concurrency 8, 13, 19 and 24 were valid and eligible, and 19 was selected, delivering 61.50% accuracy, 1,164,756 TPM measured total TPM and 298 cases/hour. Relative to the Baseline's selected point this is -2.00 percentage points of accuracy, +40.4% measured total TPM and +25.4% passed cases/hour. All recorded gates passed at both selected points: accuracy was above the 53.50% minimum, TTFT p50 was 2,641.92 ms for the Baseline and 2,473.79 ms for the Optimized configuration against the 20.0 s limit, per-request speed was 12.26 tok/s and 12.51 tok/s against the 10.0 tok/s minimum, and uptime was 100.00% for both. On the configured ranking metric, card-normalized total TPM, the selected points scored 3,318,596 TPM for the Baseline and 4,659,026 TPM for the Optimized configuration. Telemetry coverage at the selected points was 100.00% for input, output and cache usage on both; TTFT coverage was 99.96% on the Baseline, leaving that share of TTFT telemetry missing, and 100.00% on the Optimized configuration.

| Selected-point metrics | Baseline (concurrency 21) | Optimized (concurrency 19) |
| --- | ---: | ---: |
| Passed cases/hour | 238 | 298 |
| TTFT p50 (ms) | 2,641.92 | 2,473.79 |
| Per-request output speed | 12.26 tok/s | 12.51 tok/s |
| Request uptime | 100.00% | 100.00% |

#### All concurrency points (8)

| Scenario | Configuration | Accuracy | TTFT p50 (ms) | Per-request output speed | Request uptime | Case concurrency | Measured total TPM | Total TPM normalized to 8 GPUs |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Agent long-context | Baseline | 63.00% | 1,749.13 | 22.45 tok/s | 99.95% | 8 | 814,457 | 3,257,827 |
| Agent long-context | Baseline | 63.50% | 2,641.92 | 12.26 tok/s | 100.00% | 21 | 829,649 | 3,318,596 |
| Agent long-context | Baseline | 60.50% | 4,457.74 | 8.468 tok/s | 100.00% | 35 | 924,033 | 3,696,134 |
| Agent long-context | Baseline | 63.00% | 11,131.4 | 6.044 tok/s | 99.96% | 48 | 1,238,088 | 4,952,354 |
| Agent long-context | Optimized | 60.00% | 1,788.51 | 22.48 tok/s | 99.95% | 8 | 776,061 | 3,104,243 |
| Agent long-context | Optimized | 63.50% | 2,159.27 | 16.39 tok/s | 99.95% | 13 | 812,015 | 3,248,059 |
| Agent long-context | Optimized | 61.50% | 2,473.79 | 12.51 tok/s | 100.00% | 19 | 1,164,756 | 4,659,026 |
| Agent long-context | Optimized | 62.00% | 2,628.66 | 11.39 tok/s | 100.00% | 24 | 821,120 | 3,284,479 |

**Threshold** Accuracy ≥ 53.50% · TTFT p50 ≤ 20,000 ms · Per-request output speed ≥ 10 tok/s · Request uptime ≥ 99.00%

| Configuration | Status | Valid / planned points | Reason |
| --- | --- | --- | --- |
| Baseline | Complete | 4 / 4 | — |
| Optimized | Complete | 4 / 4 | — |

### 2.2 Answer quality

**Table 1 Answer quality on the fixed question set.**

| Metric | Baseline | Optimized | Absolute change | Relative change |
| --- | ---: | ---: | ---: | ---: |
| Accuracy | 63.50% | 61.50% | -2.00 percentage points | -3.1% |

BFCL V4 accuracy was 63.50% on the Baseline and 61.50% on the Optimized configuration, a change of **-2.00 percentage points (−3.1%)** (Table 1).

## Appendix: serving commands

### Baseline

```command
config: baseline
```
