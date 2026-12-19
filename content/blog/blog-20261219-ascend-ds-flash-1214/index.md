---
id: blog-20261219-ascend-ds-flash-1214
title: DeepSeek-V4.1-Flash-1214 昇腾八卡实测，多轮工具调用吞吐提升 42.9%
summary: ModelSphere 参考 vLLM-Ascend 官方 A3 单机示例，在单机 8 张昇腾 910B4-1 上建立 DeepSeek-V4.1-Flash-1214 W4A8 的 TP8×DP1 基线。使用 BFCL V4 官方多轮长上下文题集中的固定 50 题，对比两套配置各自吞吐最高的达标测点，优化后总吞吐提升 42.9%，每小时通过题数提升 56.4%。
kind: internal
slug: ascend-deepseek-v4-1-flash-1214-w4a8-optimization
publishedAt: 2026-12-19
updatedAt: 2026-12-19T18:05:00+08:00
evidenceIds: []
categoryId: performance
tagIds:
  - ascend
  - vllm
  - benchmarks
technicalKeywords:
  - DeepSeek-V4.1-Flash-1214
  - W4A8
  - ASCEND-910B4-1
  - BFCL V4
  - vLLM-Ascend
  - TP8×DP1
---

## 同一台昇腾八卡机器，每小时多通过约 206 道工具调用题

ModelSphere 在单机 8 张昇腾 910B4-1 上完成了 DeepSeek-V4.1-Flash-1214 W4A8 的推理调优。基线由 vLLM-Ascend 官方 A3 单机示例适配而来。在 BFCL V4 多轮长上下文工具调用负载下，对比两套配置各自吞吐最高的达标测点，实测总吞吐从 892,022 提升到 1,274,564 token/分钟，增幅为 **42.9%**。按推理用时折算，每小时通过题数从约 367 道提升到 573 道，增幅为 **56.4%**。

【建议配图：并列展示两个达标测点的总吞吐和每小时通过题数，标注基线题目并发 24、优化配置题目并发 48。】

## 从 vLLM-Ascend 官方 A3 单机示例适配八卡基线

DeepSeek 于 2026 年 12 月 14 日发布 V4.1-Flash-1214，并开放模型权重。本次部署使用面向昇腾的 `Eco-Tech/DeepSeek-V4.1-Flash-1214-w4a8` 量化版本，在同一台机器上对比两套配置。[DeepSeek 官方发布公告](https://api-docs.deepseek.com/news/news261214/)

vLLM-Ascend 官方文档为 A2 的 1214 W4A8 版本提供了双节点部署示例，单机示例则面向配有 16 个逻辑设备的 A3，采用 TP4×DP4。为适配本次单机 8 张昇腾 910B4-1 的环境，ModelSphere 以 A3 单机示例为起点，将并行布局改为 **TP8×DP1**，由单个模型副本使用全部 8 张卡做张量并行。[vLLM-Ascend 官方部署文档](https://docs.vllm.ai/projects/ascend/zh-cn/v0.34.0rc/tutorials/models/DeepSeek-V4.1-Flash.html)

实测基线沿用 A3 示例的三项设置，每轮调度最多处理 8,192 个 token（`--max-num-batched-tokens`），最多调度 32 条序列（`--max-num-seqs`），设备内存利用率设为 90%（`--gpu-memory-utilization`）。基线和优化配置都采用 TP8×DP1 和专家并行，使用同一份 W4A8 权重和 vLLM-Ascend `v0.34.0rc1` 镜像，并启用前缀缓存、Engram CPU 卸载和 DSpark 推测解码。后续调优集中在上述三项设置。

## 用真实题目跑多轮工具调用负载

智能体处理一个请求时，可能先查历史记录，再根据工具返回定位问题，最后调用另一个工具更新状态。模型每轮都要结合已有对话、工具定义和返回结果决定下一步。为了实测这类请求，ModelSphere 使用 BFCL V4 官方题集的多轮长上下文类别（`bfcl-v4-multi-turn-long-context-v1`），每个并发档位都运行相同的 50 道题。[BFCL V4 官方评测](https://gorilla.cs.berkeley.edu/leaderboard.html)

两个入选测点各处理了约 **710 次模型请求**，累计输入均超过 **400 万 token**。这组请求包含多轮对话和长上下文，输出以简短的工具调用为主。评测既记录实际处理的输入、输出 token，也按 BFCL 规则判断整道题是否通过。

两套配置共完成 11 个有效测点，基线扫描 5 档，优化配置扫描 6 档。并发按同时运行的题目数计算。两套配置分别在满足准确率、首 token 延迟、单请求输出速度和请求可用率门槛的测点中，选取实测总吞吐最高的一档。总吞吐统计每分钟处理的输入与输出 token，每小时通过题数按推理用时折算，评分用时单独统计。

## 实测结果

| 指标 | 基线（题目并发 24） | 优化配置（题目并发 48） | 达标门槛 |
| --- | ---: | ---: | ---: |
| 实测总吞吐量 | 892,022 token/分钟 | 1,274,564 token/分钟 | — |
| 每小时通过题数 | 367 | 573 | — |
| BFCL V4 子集准确率 | 58.00%（29/50） | 62.00%（31/50） | ≥ 54.00% |
| 首 token 延迟中位数 | 2,521.00 ms | 2,213.03 ms | ≤ 20,000 ms |
| 单请求输出速度 | 20.68 token/秒 | 18.53 token/秒 | ≥ 10 token/秒 |
| 请求可用率 | 100.00% | 100.00% | ≥ 99.00% |

在两个入选测点之间，优化配置的首 token 延迟中位数缩短约 308 毫秒，同一组题多通过 2 道。单请求输出速度从 20.68 降至 18.53 token/秒，仍高于 10 token/秒的门槛。每小时通过题数的增幅按取整前的速率计算。

【建议配图：绘制题目并发与实测总吞吐的关系，展示 11 个实测点并高亮各配置吞吐最高的达标点。】

## 三项调整如何支撑更高并发

- 将 `--max-num-batched-tokens` 从 8,192 提高到 16,384，为同一轮调度中的长输入和生成请求增加 token 预算。
- 将 `--max-num-seqs` 从 32 提高到 48，允许引擎同时调度更多序列。
- 将 `--gpu-memory-utilization` 从 0.90 提高到 0.95，增加引擎可用的设备内存预算。

42.9% 的吞吐提升来自三项调整同时生效时的整套配置对比。想在同规格的昇腾 910B4-1 八卡机器上复测，可以在 ModelSphere 模型目录中查看 DeepSeek-V4.1-Flash-1214 W4A8 的基线与优化部署配置，并用自己的题目并发和上下文长度重新测量。[ModelSphere 模型目录](https://modelsphere.github.io/model-catalog/) · [部署配置仓库](https://github.com/modelsphere/model-catalog)
