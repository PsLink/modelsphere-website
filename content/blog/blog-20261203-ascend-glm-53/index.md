---
id: blog-20261203-ascend-glm-53
title: 昇腾 910B4 上部署 GLM-5.3-Flash：多轮工具调用吞吐提升 17.0%
summary: 在 8 张昇腾 910B4-1 上，GLM-5.3-Flash W8A8 的优化配置在满足 BFCL V4 评测门槛的题目上，将实测总吞吐量提升 17.0%，每小时通过题数提升 31.7%。
kind: internal
slug: ascend-glm-53-flash-optimization
publishedAt: 2026-12-03
updatedAt: 2026-12-03T11:49:21+08:00
evidenceIds: []
categoryId: performance
tagIds:
  - ascend
  - vllm
  - benchmarks
technicalKeywords:
  - GLM-5.3-Flash
  - ASCEND-910B4
---

## 昇腾 910B4 上部署 GLM-5.3-Flash W8A8：三项编译优化使多轮工具调用吞吐提升 17.0%

**导语：** 在单机 8 张昇腾 910B4-1 上，使用 vLLM-Ascend 部署 `Eco-Tech/GLM-5.3-Flash-w8a8`，并以 BFCL V4 多轮长上下文题集评测。启用 Npugraph_ex、Static Kernel、Super Kernel 三项编译优化后，在满足全部达标门槛下：

![归一化总吞吐量对比](glm53.png)

- **实测总吞吐量提升 17.0%**
- **每小时通过题数提升 31.7%**

### 背景：智能体任务对推理吞吐的要求

智能体完成一次任务，往往要让模型多次选择工具、读取返回结果，再决定下一步。例如处理一张工单，可能先查询记录，再根据查询结果更新状态。每一步都会触发新的推理请求，多任务并发时，这些请求会争用同一套推理资源。

因此，在工具调用准确率和延迟满足要求的前提下提升推理吞吐量，可以让同样的硬件在单位时间内支撑更多智能体任务。

### 为什么选择 BFCL V4 多轮长上下文题集

BFCL（Berkeley Function Calling Leaderboard）是评估大模型工具调用能力的公开基准。本次使用的 `bfcl-v4-multi-turn-long-context-v1`，是从官方多轮长上下文类别中选取的固定 50 题。该类别由研究团队构造并人工核验，在模拟工具环境中加入大量文件或预订记录等数据，还原智能体从长上下文中提取信息并连续调用工具的场景。[BFCL 论文](https://openreview.net/pdf?id=2GmDdhBdDk) · [官方数据集说明](https://huggingface.co/datasets/gorilla-llm/Berkeley-Function-Calling-Leaderboard/blob/main/README.md#bfcl-v3)

选择它的原因有三点：

1. **可复测、可对比。** 固定题目和统一评分规则，使基线与优化配置能在相同任务下比较。
2. **同时考察性能与正确性。** 多轮任务会把先前的对话与工具返回结果带入后续请求，既考验服务处理长输入的性能，也考验模型能否正确完成整道题。
3. **能判断吞吐提升是否有实际价值。** 结合每小时通过题数与准确率门槛，可以看出吞吐提升是否转化为单位时间内更多正确完成的任务。[BFCL 多轮评测方法](https://gorilla.cs.berkeley.edu/blogs/13_bfcl_v3_multi_turn.html)


### 优化方案：降低推理过程中的执行开销

大模型推理由大量算子组成。除算子本身的计算外，频繁的算子启动、调度和中间结果处理也会带来开销。本次方案结合了三项昇腾编译优化，三者可以叠加使用：

- **Npugraph_ex：** 一种编译期的 FX 计算图优化层，与运行时的 ACLGraph 配合工作——Npugraph_ex 先在编译阶段优化模型的计算图，再由 ACLGraph 对优化后的图进行捕获和回放。它的性能收益主要来自把多个算子融合成单个 kernel（例如将 add 与 rms_norm 融合为 npu_add_rms_norm），从而减少 kernel 启动开销。在支持该特性的硬件上，当图模式设为 FULL 或 FULL_DECODE_ONLY 时，Npugraph_ex 默认开启。

- **Static Kernel：** 一项可选特性，在编译期针对固定计算形状预先编译好算子二进制，从而降低计算形状固定或变化很小的网络在运行时的开销。该特性默认关闭，需要手动开启。开启后会在服务启动阶段的图捕获过程中触发一次编译，根据需要编译的算子数量和模型复杂度不同，可能使启动时间增加数分钟到数十分钟；编译完成后，不影响后续请求的处理速度。

- **Super Kernel：** 一项可选的算子二进制融合优化，与前两者在源码层面的融合不同，它直接作用于已编译好的 kernel 二进制：先识别符合条件的子图，把其中的子 kernel 合并成一个更大的 kernel，再按计算图的依赖关系插入必要的同步。相比逐个启动算子，这样可以减少任务调度等待、启动开销以及单个算子的头部开销。Super Kernel 在 ACLGraph 捕获阶段生效，且依赖 Static Kernel 和 Npugraph_ex 同时开启（三者的依赖顺序是 Super Kernel → Static Kernel → Npugraph_ex）；由于 Static Kernel 默认关闭，Super Kernel 在默认配置下也不生效。并非所有算子都支持这种融合，遇到不支持的算子会中断融合范围，因此实际能融合多少、带来多大收益，取决于具体模型和算子的排列顺序。

三项技术的作用机制可参考 [vLLM-Ascend 图模式文档](https://docs.vllm.ai/projects/ascend/en/v0.30.0/user_guide/feature_guide/graph_mode.html)。


### 测试结果

| 并发 2 的指标 | 基线 | 优化配置 | 达标门槛 |
| --- | --- | --- | --- |
| BFCL V4 准确率 | 48.00% | 54.00% | ≥ 38.00% |
| 首 token 延迟中位数 | 5,125.79 ms | 5,002.85 ms | ≤ 20,000 ms |
| 单请求输出速度 | 10.54 token/秒 | 10.75 token/秒 | ≥ 10 token/秒 |
| 请求可用率 | 99.82% | 100.00% | ≥ 99.00% |
| 实测总吞吐量 | 38,580 token/分钟 | 45,121 token/分钟 | — |
| 每小时通过题数 | 19 | 25 | — |

在并发 2 下，两套配置的准确率、首 token 延迟、单请求输出速度和请求可用率均满足门槛。在此前提下，优化配置的总吞吐量提升 17.0%，每小时通过题数提升 31.6%。当并发提高到 4、6、8 时，两套配置的单请求输出速度均低于 10 token/秒，未达门槛，因此上述提升对应的是并发 2 这一达标测点。

### 指标说明与结论边界

- 总吞吐量按每分钟处理的输入与输出 token 总数计算。两套配置均使用 8 张卡，因此 8 卡归一化总吞吐量与实测值一致。
- 每小时通过题数的速率计算不包含评分时间。
- 本次比较的是整套优化配置与基线的整体结果，不能将性能提升单独归因于其中某一项优化。

基线和优化配置均已收录在 ModelSphere 中。开发者可以查看[昇腾 910B4 优化方案](https://github.com/modelsphere/model-catalog/blob/master/models/glm-5.3-flash/vllm-dp4-tp2-950dt-optimized.yaml)，并通过[模型元数据](https://github.com/modelsphere/model-catalog/blob/master/models/glm-5.3-flash/metadata.yaml)了解更多不同负载下的性能记录。


## 开始使用

欢迎访问 [ModelSphere](https://modelsphere.github.io/model-catalog/) 模型目录浏览模型部署方案，也欢迎通过 [GitHub 仓库](https://github.com/modelsphere/model-catalog)了解项目并参与社区贡献，共同完善国产算力上的模型适配与性能优化实践。
