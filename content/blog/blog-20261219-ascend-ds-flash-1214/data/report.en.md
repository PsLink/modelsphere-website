# Optimizing Eco-Tech/DeepSeek-V4.1-Flash-1214-w4a8 Inference on ASCEND-910B4-1: Experimental Evaluation

## Conclusion

The Baseline and Optimized runs are comparable. Both configurations cleared the recorded requirements, so both are ranking eligible. Official accuracy moved from 58.00% to 62.00% (+4.00 percentage points), measured total TPM from 892,022 TPM to 1,274,564 TPM (+42.9%) and passed cases/hour from 367 cases/hour to 573 cases/hour (+56.4%). Both runs were complete scans, and selection used measured total TPM over valid eligible points: the selected eligible case concurrency was 24 for Baseline and 48 for Optimized, with a configured ranking value of 892,022 TPM and 1,274,564 TPM respectively, matching the measured totals at each selection. The recorded recommendation is the Optimized configuration.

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

The Optimized configuration raises the batching limits, --max-num-batched-tokens 8192 → 16384 and --max-num-seqs 32 → 48, and raises memory utilization, --gpu-memory-utilization 0.9 → 0.95.

### 1.3 Scenario definitions

| Scenario | Workload | What it stands for |
| --- | --- | --- |
| Agent long-context | Fixed question set · bfcl-v4-multi-turn-long-context-v1 · 50 cases per category | A frozen multi-turn tool-calling workload with long conversation context in and a short agent tool-call answer out. |

## 2. Experimental results

### 2.1 Agent long-context · BFCL V4

![Figure 1 · BFCL V4](bfcl-1-en.svg)

**BFCL V4** uses a frozen official subset. Concurrency counts cases. Rates exclude grading time.

Both runs (50 cases each) are ranking eligible and passed all recorded gates at the selected points: for Baseline and Optimized respectively, accuracy 58.00% and 62.00% above the 54.00% minimum, TTFT p50 2,521 ms and 2,213.03 ms under 20,000 ms, output speed 20.68 and 18.53 tok/s above 10 tok/s, and uptime 100.00% above the 99.00% minimum. The Baseline scan completed all five planned points, all valid and eligible: concurrency 1 (60.00%, 181,966 TPM), 9 (64.00%, 627,405 TPM), 17 (58.00%, 817,311 TPM), 24 (58.00%, 892,022 TPM, 367 cases/hour, selected as the highest measured total TPM) and 32 (54.00%, 401,637 TPM). The Optimized scan completed all six planned points, all valid and eligible: concurrency 1 (60.00%, 107,732 TPM), 10 (60.00%, 315,286 TPM), 20 (64.00%, 336,382 TPM), 29 (62.00%, 791,171 TPM), 39 (64.00%, 1,161,981 TPM) and 48 (62.00%, 1,274,564 TPM, 573 cases/hour, selected as the highest measured total TPM). Selection used measured total TPM, and the configured ranking values match: 892,022 TPM and 1,274,564 TPM. Versus Baseline, the Optimized selection moved accuracy 58.00% → 62.00% (+4.00 percentage points), measured total TPM 892,022 TPM → 1,274,564 TPM (+42.9%) and passed cases/hour 367 cases/hour → 573 cases/hour (+56.4%). Telemetry coverage at the selected points was 100.00% across TTFT, input usage, output usage and cache usage; the only sub-100.00% readings in the scans were TTFT coverage at Baseline concurrency 32 (99.85%) and Optimized concurrency 10 and 20 (99.85% and 99.86%). No point failed and neither scan was canceled.

| Selected-point metrics | Baseline (concurrency 24) | Optimized (concurrency 48) |
| --- | ---: | ---: |
| Passed cases/hour | 367 | 573 |
| TTFT p50 (ms) | 2,521 | 2,213.03 |
| Per-request output speed | 20.68 tok/s | 18.53 tok/s |
| Request uptime | 100.00% | 100.00% |

#### All concurrency points (11)

| Scenario | Configuration | Accuracy | TTFT p50 (ms) | Per-request output speed | Request uptime | Case concurrency | Measured total TPM | Total TPM normalized to 8 GPUs |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Agent long-context | Baseline | 60.00% | 847.948 | 71.51 tok/s | 100.00% | 1 | 181,966 | 181,966 |
| Agent long-context | Baseline | 64.00% | 1,840.93 | 31.35 tok/s | 100.00% | 9 | 627,405 | 627,405 |
| Agent long-context | Baseline | 58.00% | 2,324.21 | 22.94 tok/s | 100.00% | 17 | 817,311 | 817,311 |
| Agent long-context | Baseline | 58.00% | 2,521 | 20.68 tok/s | 100.00% | 24 | 892,022 | 892,022 |
| Agent long-context | Baseline | 54.00% | 2,584.66 | 18.69 tok/s | 100.00% | 32 | 401,637 | 401,637 |
| Agent long-context | Optimized | 60.00% | 1,185.94 | 55.53 tok/s | 100.00% | 1 | 107,732 | 107,732 |
| Agent long-context | Optimized | 60.00% | 1,810.17 | 29.17 tok/s | 100.00% | 10 | 315,286 | 315,286 |
| Agent long-context | Optimized | 64.00% | 2,487.87 | 20.7 tok/s | 100.00% | 20 | 336,382 | 336,382 |
| Agent long-context | Optimized | 62.00% | 2,692.65 | 19.03 tok/s | 100.00% | 29 | 791,171 | 791,171 |
| Agent long-context | Optimized | 64.00% | 3,077.02 | 15.79 tok/s | 100.00% | 39 | 1,161,981 | 1,161,981 |
| Agent long-context | Optimized | 62.00% | 2,213.03 | 18.53 tok/s | 100.00% | 48 | 1,274,564 | 1,274,564 |

**Threshold** Accuracy ≥ 54.00% · TTFT p50 ≤ 20,000 ms · Per-request output speed ≥ 10 tok/s · Request uptime ≥ 99.00%

| Configuration | Status | Valid / planned points | Reason |
| --- | --- | --- | --- |
| Baseline | Complete | 5 / 5 | — |
| Optimized | Complete | 6 / 6 | — |

### 2.2 Answer quality

**Table 1 Answer quality on the fixed question set.**

| Metric | Baseline | Optimized | Absolute change | Relative change |
| --- | ---: | ---: | ---: | ---: |
| Accuracy | 58.00% | 62.00% | +4.00 percentage points | +6.9% |

On BFCL accuracy, Baseline scored 58.00% and Optimized scored 62.00%, a change of **+4.00 percentage points (+6.9%)**.

## Appendix: serving commands

### Baseline

```command
config: baseline
```
