---
id: blog-20261203-ascend-qwen
title: 昇腾 910B4 上部署 Qwen3.6-27B W8A8：多轮工具调用吞吐提升 29.0%
summary: 在单机 4 张昇腾 910B4-1 上，Qwen3.6-27B W8A8 的优化配置在题目并发 32 时满足 BFCL V4 全部评测门槛，实测总吞吐量提升 29.0%，每小时通过题数提升 29.3%。
kind: internal
slug: ascend-qwen-36-27b-w8a8-optimization
publishedAt: 2026-12-03
updatedAt: 2026-12-03T15:17:34+08:00
evidenceIds: []
categoryId: performance
tagIds:
  - ascend
  - vllm
  - benchmarks
technicalKeywords:
  - Qwen3.6-27B
  - ASCEND-910B4
---

## 昇腾 910B4 上部署 Qwen3.6-27B W8A8：多轮工具调用吞吐提升 29.0%

**导语：** 在单机 4 张昇腾 910B4-1 上，使用 vLLM-Ascend 部署 `Eco-Tech/Qwen3.6-27B-w8a8`，并以 BFCL V4 多轮长上下文题集评测。将部署从 TP4 调整为 TP2 × DP2，并配合异步调度、批处理和运行时参数调整后，两套配置在题目并发 32 时均满足全部评测门槛，优化配置取得以下结果。

![8 卡归一化总吞吐量对比](qwen27b.png)

- **实测总吞吐量提升 29.0%**
- **每小时通过题数提升 29.3%**

### 背景：智能体任务对推理吞吐的要求

智能体完成一次任务，往往要让模型多次选择工具、读取返回结果，再决定下一步。例如处理一张工单，可能先查询记录，再根据查询结果更新状态。每一步都会触发新的推理请求，多任务并发时，这些请求会争用同一套推理资源。

因此，在工具调用准确率和延迟满足要求的前提下提升推理吞吐量，可以让同样的硬件在单位时间内支撑更多智能体任务。

### 为什么选择 BFCL V4 多轮长上下文题集

BFCL（Berkeley Function Calling Leaderboard）是评估大模型工具调用能力的公开基准。本次使用的 `bfcl-v4-multi-turn-long-context-v1` 包含官方多轮长上下文类别的固定 200 题。该类别由研究团队构造并人工核验，在模拟工具环境中加入大量文件或预订记录等数据，还原智能体从长上下文中提取信息并连续调用工具的场景。[BFCL 论文](https://openreview.net/pdf?id=2GmDdhBdDk) · [官方数据集说明](https://huggingface.co/datasets/gorilla-llm/Berkeley-Function-Calling-Leaderboard/blob/main/README.md#bfcl-v3)

选择它的原因有三点。

1. **可复测、可对比。** 固定题目和统一评分规则，使基线与优化配置能在相同任务下比较。
2. **同时考察性能与正确性。** 多轮任务会把先前的对话与工具返回结果带入后续请求，既考验服务处理长输入的性能，也考验模型能否正确完成整道题。
3. **能判断吞吐提升是否有实际价值。** 结合每小时通过题数与准确率门槛，可以看出吞吐提升是否转化为单位时间内更多正确完成的任务。[BFCL 多轮评测方法](https://gorilla.cs.berkeley.edu/blogs/13_bfcl_v3_multi_turn.html)

### 优化方案：调整并行布局与请求调度

基线采用 TP4 × DP1，由一个 4 卡实例处理所有请求。优化配置把同样的 4 张卡分成两个 2 卡实例，并调整各实例的调度、批处理和运行时配置。

- **并行布局与异步调度。** 将 `--tensor-parallel-size` 从 4 降到 2，将 `--data-parallel-size` 从 1 提到 2。每个请求由其中一个 2 卡实例处理，不同请求可分配到两个实例并行执行。同时启用 `--async-scheduling`，让主机侧调度与设备侧计算重叠，减少设备等待调度的空档。
- **批处理与显存预算。** 将 `--max-num-seqs` 从 32 提到 64，提高每个实例单轮可调度的序列数上限。将 `--gpu-memory-utilization` 从 0.85 提到 0.92，扩大引擎可用的显存预算，为长输入和并发序列的 KV 缓存留出更多空间。
- **通信与运行时设置。** 将 `HCCL_BUFFSIZE` 从 512 提到 1024，设置 `HCCL_OP_EXPANSION_MODE=AIV`，并通过 `TASK_QUEUE_ENABLE=1` 启用任务队列。CPU 侧将 OpenMP 和 OpenBLAS 的线程数均设为 1，设置 `OMP_PROC_BIND=false`。优化配置也在 `--additional-config` 中加入 `multistream_overlap_shared_expert`，实验以整套配置衡量这些调整的合计效果。

调度、批处理和显存参数的含义可参见 [vLLM 引擎参数文档](https://docs.vllm.ai/en/stable/configuration/engine_args/)。

### 测试结果

| 题目并发 32 的指标 | 基线 | 优化配置 | 达标门槛 |
| --- | --- | --- | --- |
| BFCL V4 准确率 | 59.00% | 63.50% | ≥ 49.00% |
| 首 token 延迟中位数 | 8,875.02 ms | 9,163.59 ms | ≤ 20,000 ms |
| 单请求输出速度 | 18.05 token/秒 | 20.59 token/秒 | ≥ 10 token/秒 |
| 请求可用率 | 99.44% | 99.81% | ≥ 99.00% |
| 实测总吞吐量 | 474,585 token/分钟 | 612,210 token/分钟 | — |
| 每小时通过题数 | 147 | 190 | — |

在题目并发 32 下，两套配置均满足四项门槛。优化配置的实测总吞吐量提升 29.0%，每小时通过题数提升 29.3%，准确率提高 4.50 个百分点，首 token 延迟中位数增加约 289 毫秒。

两套配置均完成了题目并发 32、64、96、128 四档测试。基线仅并发 32 达标。优化配置在并发 64 也满足全部门槛，实测总吞吐量为 515,135 token/分钟，因此并发 32 仍是实测总吞吐量最高的达标点。并发 96 和 128 时，两套配置的首 token 延迟和单请求输出速度均未达标。

### 指标说明与结论边界

- 实测总吞吐量按每分钟处理的输入与输出 token 总数计算。配图采用报告的 8 卡归一化口径，基线为 949,170 token/分钟，优化配置为 1,224,419 token/分钟。
- 并发按同时运行的题目数统计，每小时通过题数的速率计算不包含评分时间。
- 本次实验比较的是整套优化配置与基线，吞吐和准确率的变化均为这组配置在固定题集上的整体测量结果。

开发者可以查看昇腾 910B4 的部署参数及该模型在其他负载下的性能记录。[昇腾 910B4 优化配置](https://github.com/modelsphere/model-catalog/blob/master/models/qwen3.6-27b-w8a8/vllm-tp2-dp2-ascend-910b4-1-optimized.yaml) · [模型元数据](https://github.com/modelsphere/model-catalog/blob/master/models/qwen3.6-27b-w8a8/metadata.yaml)

## 开始使用

欢迎访问 [ModelSphere](https://modelsphere.github.io/model-catalog/) 模型目录浏览模型部署方案，也欢迎通过 [GitHub 仓库](https://github.com/modelsphere/model-catalog)了解项目并参与社区贡献，共同完善国产算力上的模型适配与性能优化实践。
