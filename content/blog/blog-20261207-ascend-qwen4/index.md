---
id: blog-20261207-ascend-qwen4
title: ModelSphere 首发支持 Qwen4-35B-A3B，昇腾 910B4 双卡工具调用吞吐提升 25.7%
summary: ModelSphere 首发支持 Qwen4-35B-A3B W4A8 量化权重在昇腾 910B4-1 上的推理部署。基于 vLLM-Ascend 官方 TP2×DP1 单机部署示例二次调优后，使用 BFCL V4 官方 200 道多轮长上下文题目、对比各配置吞吐最高的达标测点，实测总吞吐量提升 25.7%，每小时通过题数提升 23.7%，首 token 延迟中位数从 2.64 秒降至 2.30 秒。
kind: internal
slug: ascend-qwen4-35b-a3b-w4a8-optimization
publishedAt: 2026-12-07
updatedAt: 2026-12-07T22:17:00+08:00
evidenceIds: []
categoryId: performance
tagIds:
  - ascend
  - vllm
  - benchmarks
technicalKeywords:
  - Qwen4-35B-A3B
  - W4A8
  - ASCEND-910B4-1
  - BFCL V4
  - vLLM-Ascend
  - TP2xDP1
---

## ModelSphere 首发支持 Qwen4-35B-A3B

ModelSphere 在昇腾 910B4-1 上首发支持 Qwen4-35B-A3B 的 W4A8 量化版本，并在 vLLM-Ascend 官方 TP2×DP1 单机部署示例基础上完成双卡推理调优。在 BFCL V4 多轮长上下文工具调用测试中，对比基线与优化配置各自吞吐最高的达标测点，实测总吞吐量从 829,649 提升到 1,042,882 token/分钟，增幅为 **25.7%**；每小时通过题数从 238 提升到 294，增幅为 **23.7%**；首 token 延迟中位数从 2.64 秒降至 2.30 秒。

### Qwen4-35B-A3B 模型简介

通义千问团队于 2026 年 12 月 4 日发布 Qwen4 系列首个开放权重模型 Qwen4-35B-A3B。这是一款原生多模态混合专家（MoE）模型，语言模型主体约有 350 亿参数，每个 token 激活约 30 亿参数，另有约 200 亿参数的 N-gram 嵌入表和约 20 亿参数的多 token 预测（MTP）模块。[Qwen4 发布记录](https://github.com/QwenLM/Qwen4#news) · [官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B)

模型原生支持 1,048,576 token 的上下文窗口。40 层语言模型中，30 层 Gated DeltaNet 用固定大小的状态保存历史信息，另外 10 层 Qwen 稀疏注意力（QSA）保留 KV 缓存。这种结构降低了长上下文的缓存开销。[vLLM 首发技术文章](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b#model-architecture)

本次实测使用面向昇腾部署的 `Eco-Tech/Qwen4-35B-A3B-w4a8` 量化权重，评测范围为多轮文本工具调用。截至发文时，vLLM-Ascend 官方文档将该模型标注为用于评估验证的首发实验性适配。[vLLM-Ascend 部署文档](https://docs.vllm.ai/projects/ascend/en/main/tutorials/models/Qwen4-35B-A3B.html)

## BFCL V4 实测：每小时多通过约 56 道题

智能体处理一张业务工单时，可能先查询历史记录，再读取工具返回的详情，最后调用另一个工具更新工单。每轮请求都会带上已有的对话与工具返回，服务既要处理不断增长的输入，也要生成正确的工具调用。我们用 BFCL V4 官方题集的多轮长上下文类别评估这种负载，每次跑完同一组 200 道题（`bfcl-v4-multi-turn-long-context-v1`）。[BFCL V4 官方榜单](https://gorilla.cs.berkeley.edu/leaderboard.html)

### 评测方法

两套配置均在 2 张昇腾 910B4-1 上运行，各测试 4 个题目并发档位。每套配置先筛选同时满足准确率、首 token 延迟、单请求输出速度和请求可用率门槛的测点，再从中选取实测总吞吐量最高的一点。总吞吐量统计每分钟处理的输入和输出 token 总数，每小时通过题数根据通过题数和推理用时计算，评分时间单独统计。

### 实测结果

| 指标 | 基线（题目并发 21） | 优化配置（题目并发 16） | 达标门槛 |
| --- | ---: | ---: | ---: |
| 实测总吞吐量 | 829,649 token/分钟 | 1,042,882 token/分钟 | — |
| 每小时通过题数 | 238 | 294 | — |
| BFCL V4 准确率 | 63.50% | 62.50% | ≥ 53.50% |
| 首 token 延迟中位数 | 2,641.92 ms | 2,301.08 ms | ≤ 20,000 ms |
| 单请求输出速度 | 12.26 token/秒 | 14.16 token/秒 | ≥ 10 token/秒 |
| 请求可用率 | 100.00% | 100.00% | ≥ 99.00% |

在选中的达标点，优化配置每小时多通过约 56 道题，首 token 延迟中位数缩短约 341 毫秒，单请求输出速度也提升到 14.16 token/秒。准确率下降 1.00 个百分点至 62.50%，仍高于 53.50% 的门槛。每小时通过题数的增幅按取整前的速率计算。


### 优化手段

两套配置均以 vLLM-Ascend 官方 A2 单机部署示例为起点，使用相同的 W4A8 权重、TP2×DP1、专家并行、前缀缓存和 `FULL_DECODE_ONLY` 解码图捕获。两套配置都启用 MTP，每步提出 3 个候选 token 交给主模型验证，也都通过 Engram CPU 卸载把 N-gram 嵌入表放在主机内存中，为设备侧腾出空间。[vLLM 首发技术文章](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b#serving-qwen4-in-vllm) · [vLLM-Ascend 部署文档](https://docs.vllm.ai/projects/ascend/en/main/tutorials/models/Qwen4-35B-A3B.html)

- 将 `--max-num-seqs` 从 32 提高到 64，将 `--max-num-batched-tokens` 从 4,096 提高到 16,384，为同一轮调度中的多轮历史、工具返回和生成请求留出更大的批处理预算。
- 将 `--gpu-memory-utilization` 从 0.90 提高到 0.95，增加引擎可用的显存预算。
- 通过 `VLLM_USE_V2_MODEL_RUNNER=1` 启用 vLLM-Ascend Model Runner V2。

本次吞吐增幅来自整套配置的对比。部署清单中的上下文长度也由基线的 1,048,576 token 调整为优化配置的 262,144 token。

## 在 ModelSphere 中查看 Qwen4 部署方案

想在昇腾 910B4 上复测，可以从 W4A8 优化配置入手。评测配置通过 `--enable-auto-tool-choice` 启用自动工具选择，并使用 `--tool-call-parser qwen4` 和 `--reasoning-parser qwen4` 解析工具调用和推理内容。[昇腾 910B4 优化配置](https://github.com/modelsphere/model-catalog/blob/master/models/qwen4-35b-a3b-w4a8/vllm-tp2-ascend-910b4-1-optimized.yaml) · [模型元数据](https://github.com/modelsphere/model-catalog/blob/master/models/qwen4-35b-a3b-w4a8/metadata.yaml)

也欢迎浏览 ModelSphere 模型目录。如果你在不同并发或长上下文负载下测到了新的结果，欢迎带上硬件、引擎版本和负载配置，到 GitHub 仓库交流。[ModelSphere 模型目录](https://modelsphere.github.io/model-catalog/) · [GitHub 仓库](https://github.com/modelsphere/model-catalog)
