# Optimizing Eco-Tech/Qwen4-35B-A3B-w4a8 Inference on ASCEND-910B4-1: Experimental Evaluation

## Conclusion

The Baseline and Optimized runs on BFCL V4 are comparable, and both configurations cleared the recorded requirements for accuracy, TTFT p50, per-request speed and uptime. At its selected eligible case concurrency of 21, the Baseline reached 63.50% accuracy with a measured total TPM of 829,649 TPM and 238 cases/hour; at its selected eligible case concurrency of 16, the Optimized configuration reached 62.50% accuracy, 1.00 percentage points lower, with a measured total TPM of 1,042,882 TPM (+25.7%) and 294 cases/hour (+23.7%). Both configurations are ranking eligible, with configured ranking values (normalized total TPM) of 3,318,596 TPM for the Baseline and 4,171,527 TPM for the Optimized configuration. The recorded recommendation is the Optimized configuration.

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

The Optimized configuration changes batching by raising --max-num-seqs 32 → 64 and --max-num-batched-tokens 4096 → 16384, changes memory by raising --gpu-memory-utilization 0.9 → 0.95, and adds the environment setting VLLM_USE_V2_MODEL_RUNNER=1.

### 1.3 Scenario definitions

| Scenario | Workload | What it stands for |
| --- | --- | --- |
| Agentic dataset | Fixed question set · bfcl-v4-multi-turn-long-context-v1 · 200 cases per category | Replays frozen multi-turn tool-use cases from the agentic benchmark, where each turn feeds long tool results back and the model must issue the correct tool calls. |

## 2. Experimental results

### 2.1 Agentic dataset · BFCL V4

![Figure 1 · BFCL V4](bfcl-1-en.svg)

**BFCL V4** uses a frozen official subset. Concurrency counts cases. Rates exclude grading time.

× Optimized (concurrency 24) · Request uptime 92.47% \< 99.00%

× Optimized (concurrency 32) · Request uptime 72.84% \< 99.00%

Figure 1 summarizes the BFCL V4 results. Both configurations ran a complete concurrency scan over 200 cases per point, with 4 of 4 planned points valid, no failed or canceled runs, and both are ranking eligible. The Baseline's selected eligible point is case concurrency 21: 63.50% accuracy, a measured total TPM of 829,649 TPM, 238 cases/hour, TTFT p50 of 2,641.92 ms, per-request speed of 12.26 tok/s and 100.00% uptime. The Optimized configuration's selected eligible point is case concurrency 16: 62.50% accuracy (1.00 percentage points lower), a measured total TPM of 1,042,882 TPM (+25.7%), 294 cases/hour (+23.7%), TTFT p50 of 2,301.08 ms, per-request speed of 14.16 tok/s and 100.00% uptime. At both selected points all four effective gates passed: accuracy ≥ 53.50%, TTFT p50 ≤ 20.0 s, per-request speed ≥ 10.0 tok/s and uptime ≥ 99.00%. The remaining recorded points were valid but not eligible: the Baseline at case concurrency 35 and 48 recorded per-request speeds of 8.468 and 6.044 tok/s, below the 10.0 tok/s gate, and the Optimized configuration at case concurrency 24 and 32 recorded accuracies of 30.00% and 10.50% with uptime of 92.47% and 72.84%, below the accuracy and uptime gates. Telemetry coverage was 100.00% for input, output and cache usage on every point; TTFT coverage was 100.00% except 99.96% at the Baseline's selected point and at its case concurrency 35, and 99.77% at the Optimized configuration's case concurrency 32, with no other telemetry unavailable.

| Selected-point metrics | Baseline (concurrency 21) | Optimized (concurrency 16) |
| --- | ---: | ---: |
| Passed cases/hour | 238 | 294 |
| TTFT p50 (ms) | 2,641.92 | 2,301.08 |
| Per-request output speed | 12.26 tok/s | 14.16 tok/s |
| Request uptime | 100.00% | 100.00% |

#### All concurrency points (8)

| Scenario | Configuration | Accuracy | TTFT p50 (ms) | Per-request output speed | Request uptime | Case concurrency | Measured total TPM | Total TPM normalized to 8 GPUs |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Agentic dataset | Baseline | 63.00% | 1,749.13 | 22.45 tok/s | 99.95% | 8 | 814,457 | 3,257,827 |
| Agentic dataset | Baseline | 63.50% | 2,641.92 | 12.26 tok/s | 100.00% | 21 | 829,649 | 3,318,596 |
| Agentic dataset | Baseline | 60.50% | 4,457.74 | 8.468 tok/s | 100.00% | 35 | 924,033 | 3,696,134 |
| Agentic dataset | Baseline | 63.00% | 11,131.4 | 6.044 tok/s | 99.96% | 48 | 1,238,088 | 4,952,354 |
| Agentic dataset | Optimized | 61.50% | 1,830.11 | 21.22 tok/s | 100.00% | 8 | 874,408 | 3,497,631 |
| Agentic dataset | Optimized | 62.50% | 2,301.08 | 14.16 tok/s | 100.00% | 16 | 1,042,882 | 4,171,527 |
| Agentic dataset | Optimized | 30.00% | 2,441.73 | 9.393 tok/s | 92.47% | 24 | 467,345 | 1,869,381 |
| Agentic dataset | Optimized | 10.50% | 2,691.69 | 14.82 tok/s | 72.84% | 32 | 118,346 | 473,386 |

**Threshold** Accuracy ≥ 53.50% · TTFT p50 ≤ 20,000 ms · Per-request output speed ≥ 10 tok/s · Request uptime ≥ 99.00%

| Configuration | Status | Valid / planned points | Reason |
| --- | --- | --- | --- |
| Baseline | Complete | 4 / 4 | — |
| Optimized | Complete | 4 / 4 | — |

### 2.2 Answer quality

**Table 1 Answer quality on the fixed question set.**

| Metric | Baseline | Optimized | Absolute change | Relative change |
| --- | ---: | ---: | ---: | ---: |
| Accuracy | 63.50% | 62.50% | -1.00 percentage points | -1.6% |

On BFCL V4 accuracy (Table 1), the Baseline scored 63.50% and the Optimized configuration scored 62.50%, a change of **-1.00 percentage points (−1.6%)**.

## Appendix: serving commands

### Baseline

```command
config: baseline
```
