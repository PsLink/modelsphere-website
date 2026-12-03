---
id: blog-20261203-ascend-qwen
title: 昇腾 910B4 部署 Qwen3.6-27B W8A8：ModelSphere 将多轮工具调用吞吐提升 29.0%
summary: 面向智能体多轮工具调用场景，ModelSphere 在单机 4 张昇腾 910B4-1 上调整了 Qwen3.6-27B W8A8 的并行布局和推理配置。BFCL V4 实测中，两套配置在题目并发 32 时均达标，优化后的总吞吐量提升 29.0%，每小时通过题数提升 29.3%。
kind: internal
slug: ascend-qwen-36-27b-w8a8-optimization
publishedAt: 2026-12-03
updatedAt: 2026-12-03T16:47:41+08:00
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

## 昇腾 910B4 部署 Qwen3.6-27B W8A8：ModelSphere 将多轮工具调用吞吐提升 29.0%

当大模型进入智能体（Agent）业务场景，单次任务往往需要经历多轮“选择工具 → 读取返回结果 → 决定下一步动作”的连续推理。例如处理一张业务工单，模型可能需要先查询历史记录，再结合返回内容更新工单状态。每一轮都会触发新的推理请求，并把先前的对话与工具输出持续拼接到上下文中；多任务并发时，这些长上下文请求会共同竞争同一套算力资源。
因此，在守住工具调用准确率、首字响应和输出流畅度门槛的前提下提升推理吞吐量，就能让相同的硬件在单位时间内支撑更多智能体任务。

围绕这一需求，ModelSphere 在单机 8 张昇腾 910B4 上使用 vLLM-Ascend 部署 `Eco-Tech/Qwen3.6-27B-w8a8`，对比了 TP4 基线与采用 TP2 × DP2、异步调度等调整的优化配置。在 BFCL V4 多轮长上下文测试中，在满足性能达标门槛的基础上，对比于昇腾社区官方配置，实测总吞吐量提升 29.0%（从 474,585 增至 612,210 token/分钟）

![8 卡归一化总吞吐量对比](qwen27b.png)

### 为什么用 BFCL V4 检验优化效果？

BFCL（Berkeley Function Calling Leaderboard）是评估大模型工具调用能力的公开基准。本次使用的 `bfcl-v4-multi-turn-long-context-v1` 包含官方多轮长上下文类别的固定 200 题。该类别由研究团队构造并人工核验，在模拟工具环境中加入大量文件或预订记录等数据，还原智能体从长上下文中提取信息并连续调用工具的场景。[BFCL 论文](https://proceedings.mlr.press/v267/patil25a.html) · [BFCL V4 官方榜单](https://gorilla.cs.berkeley.edu/leaderboard.html)

1. **在相同任务下比较配置。** 两套配置跑同一批题，使用同一套评分规则。
2. **跟踪完整的工具调用过程。** 每道题包含多轮交互，可以同时观察服务处理长输入的速度，以及模型能否根据工具返回正确完成任务。
3. **统计每小时完成的正确任务。** 准确率反映答对的比例，每小时通过题数把推理耗时也计入比较。[BFCL 多轮评测方法](https://gorilla.cs.berkeley.edu/blogs/13_bfcl_v3_multi_turn.html)

### 4 张卡怎么重新分工？

多轮工具调用的请求长短不一。一道题的新一轮请求可能带着大段工具返回，正在处理的其他请求则可能已经进入逐 token 生成阶段。这次优化从请求如何分配、每个实例一轮能处理多少序列，以及计算任务如何下发三个环节入手。

- **把一个 4 卡实例改成两个 2 卡实例。** 基线采用 TP4 × DP1，一份模型权重拆到 4 张卡上，由同一个实例处理所有请求。优化配置将 `--tensor-parallel-size` 从 4 调到 2，将 `--data-parallel-size` 从 1 调到 2。两组卡各自持有一份模型副本，每份副本的权重分布在组内两张卡上。单个请求由其中一组完成，两组可以分别处理不同的请求批次。权重分摊到的卡数减少后，单卡承载的权重份额也会增大，显存预算需要一起考虑。

  实例内部启用 `--async-scheduling`，让主机准备下一轮调度的工作与设备当前一轮的计算重叠。这项调整针对的是相邻推理迭代间的等待，例如一批请求正在生成 token 时，主机可以提前准备下一轮要处理的序列。[vLLM 引擎参数文档](https://docs.vllm.ai/en/stable/configuration/engine_args/)

- **一起调整批处理上限和显存预算。** `--max-num-seqs` 从 32 提到 64，扩大了每个实例单轮可处理的序列数上限。每轮还要满足 `--max-num-batched-tokens` 的约束，本次两套配置均为 16,384。长输入会占用更多当轮 token 预算，因此实际能排进一轮的序列数随输入长度与生成阶段变化。

  多轮输入越长、同时处理的序列越多，保存注意力计算历史所需的 KV 缓存就越大。将 `--gpu-memory-utilization` 从 0.85 提到 0.92，可以提高每卡分给引擎的显存预算，为 KV 缓存提供更多可用空间。实际容量还取决于权重和运行时占用，因此序列上限和显存预算需要放在一起看。[vLLM 性能调优文档](https://docs.vllm.ai/en/stable/configuration/optimization/)

- **调整组内通信和算子下发。** 两张卡分担同一个模型副本的计算，组内仍要通过 HCCL 交换中间结果。优化配置将 `HCCL_BUFFSIZE` 从 512 提到 1024，调大通信缓冲区，并设置 `HCCL_OP_EXPANSION_MODE=AIV`，选择在设备侧的 AI Vector Core 上编排相应通信算子。

  算子下发侧通过 `TASK_QUEUE_ENABLE=1` 启用 TorchNPU 的算子下发队列。CPU 侧将 OpenMP 和 OpenBLAS 的线程数分别设为 1（`OMP_NUM_THREADS=1`、`OPENBLAS_NUM_THREADS=1`），并通过 `OMP_PROC_BIND=false` 关闭 OpenMP 的线程绑定。

  
### 实测结果：并发 32 时，两套配置均达标

| 题目并发 32 的指标 | 基线 | 优化配置 | 达标门槛 |
| --- | --- | --- | --- |
| BFCL V4 准确率 | 59.00% | 63.50% | ≥ 49.00% |
| 首 token 延迟中位数 | 8,875.02 ms | 9,163.59 ms | ≤ 20,000 ms |
| 单请求输出速度 | 18.05 token/秒 | 20.59 token/秒 | ≥ 10 token/秒 |
| 请求可用率 | 99.44% | 99.81% | ≥ 99.00% |
| 实测总吞吐量 | 474,585 token/分钟 | 612,210 token/分钟 | — |
| 每小时通过题数 | 147 | 190 | — |

并发 32 时，优化配置每小时通过的题目更多，准确率提高了 4.50 个百分点。首 token 延迟中位数增加约 289 毫秒，仍在 20 秒门槛内。

并发提高到 64 后，基线的首 token 延迟超过上限，单请求输出速度也低于门槛。优化配置仍然达标，实测总吞吐量为 515,135 token/分钟，低于它在并发 32 的实测值。到并发 96 和 128，两套配置的这两项指标均未达标。因此，并发 32 是两套配置各自吞吐量最高的达标测点。

### 实测吞吐、归一化吞吐和通过题数怎么看？

- **表格看 4 卡实测，配图看 8 卡归一化。** 实测吞吐量统计每分钟处理的输入和输出 token 总数。配图先将 4 卡实测值乘以 2，再取整，得到基线的 949,170 token/分钟和优化配置的 1,224,419 token/分钟。
- **并发按题目计，通过速率按生成用时计。** 一道题可能发起多次推理请求。每小时通过题数按正确完成的题数和推理用时计算，评分耗时单独统计。29.3% 使用取整前的速率计算。
- **收益按整套配置计。** 这次测试同时调整了并行布局、调度和运行时参数，报告给出的是整套配置在这 200 道题上的实测结果。

## 在 ModelSphere 中查看部署方案

想在昇腾 910B4 上复测，可以从优化配置入手。模型元数据也记录了 Qwen3.6-27B W8A8 在其他负载下的实测结果。[昇腾 910B4 优化配置](https://github.com/modelsphere/model-catalog/blob/master/models/qwen3.6-27b-w8a8/vllm-tp2-dp2-ascend-910b4-1-optimized.yaml) · [模型元数据](https://github.com/modelsphere/model-catalog/blob/master/models/qwen3.6-27b-w8a8/metadata.yaml)

也欢迎浏览 ModelSphere 模型目录。如果你在不同并发或长上下文负载下测到了新的结果，欢迎带上硬件、引擎版本和负载配置，到 GitHub 仓库交流。[ModelSphere 模型目录](https://modelsphere.github.io/model-catalog/) · [GitHub 仓库](https://github.com/modelsphere/model-catalog)
