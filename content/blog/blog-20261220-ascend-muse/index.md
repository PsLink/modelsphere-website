---
id: blog-20261220-ascend-muse
title: ModelSphere 完成 Muse-Glimmer-1.5-30B 昇腾适配，四卡多轮工具调用吞吐达 11.54 万 token/分钟
summary: ModelSphere 在 4 张昇腾 910B4-1 上完成 Muse-Glimmer-1.5-30B 文本推理适配。使用 BFCL V4 多轮长上下文题集调优，6 路并发下实测总吞吐量达 115,392.56 token/分钟，折算 TPM@8 为 230,785.12，797 次请求可用率为 100%。
kind: internal
slug: ascend-muse-glimmer-1-5-30b-optimization
publishedAt: 2026-12-20
updatedAt: 2026-12-21T00:45:29+08:00
evidenceIds: []
categoryId: performance
tagIds:
  - ascend
  - vllm
  - benchmarks
technicalKeywords:
  - Muse-Glimmer-1.5-30B
  - BF16
  - ASCEND-910B4-1
  - BFCL V4
  - vLLM-Ascend
  - TP4
---
## 首个昇腾910B4-1适配基准：四卡跑通Muse-Glimmer-1.5-30B工具调用，TPM@8达23.08万

[Meta 发布的 Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) 支持图文输入，但截至2026年12月20日，[vLLM Recipes](https://recipes.vllm.ai/) 和 [vLLM-Ascend 官方文档](https://docs.vllm.ai/projects/ascend/en/main/)尚无该模型针对昇腾910B4-1的官方部署配方，社区现有的[文本推理验证记录](https://github.com/vllm-project/vllm-ascend/issues/27236)也仅面向昇腾950DT。

ModelSphere 基于 vLLM-Ascend，在4张昇腾910B4-1上完成了该模型的文本推理与工具调用适配，覆盖自动选择工具、解析调用参数、依据工具返回继续推理的完整链路。用 BFCL V4 多轮长上下文题集逐档调整并发后，6路并发下测得四卡总吞吐量 **115,392.56 token/分钟**（TPM@8 **230,785.12**），797次请求可用率 **100%**。完整的部署配方已发布在 [model-catalog 仓库](https://github.com/modelsphere/model-catalog/tree/master/models/muse-glimmer-1.5-30b)，具体配置文件见 [`vllm-tp4-ascend-910b4-1-baseline.yaml`](https://github.com/modelsphere/model-catalog/tree/master/models/muse-glimmer-1.5-30b/vllm-tp4-ascend-910b4-1-baseline.yaml)，希望给同样在910B4-1上部署的团队提供一个可直接复用、可复测的起点。

## 用真实题集调优：50道题，797次请求

智能体处理一个真实任务——比如先查订单号、再查物流、最后依据返回结果决定是否发起售后——每一步都要带上完整对话历史和工具返回结果。这对服务提出两个要求：长输入的处理速度，以及模型能否及时生成正确的下一步调用。

我们从 [BFCL V4](https://gorilla.cs.berkeley.edu/leaderboard.html) 的多轮长上下文类别选取50道题，每个并发档位跑完整组。并发6时，平均每题产生近16次请求，累计输入超536万token；四卡每分钟处理110,628.44个输入token、生成4,764.12个输出token。

| 题目并发 | 四卡实测总TPM | TPM@8 | 准确率 | 首token延迟中位数 | 单请求输出速度 | 请求可用率 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | 108,492.07 | 216,984.14 | 54% | **11.43秒** | **14.66 token/秒** | 100% |
| **6** | **115,392.56** | **230,785.12** | **56%** | 17.82秒 | 10.62 token/秒 | 100% |
| 8 | 115,908.21 | 231,816.43 | 50% | 24.86秒 | 8.60 token/秒 | 100% |

TPM@8 按四卡实测总吞吐量的两倍折算，未进行八卡实测。

本次测试的达标线是：准确率≥10%、首token延迟中位数≤20秒、单请求输出速度≥10 token/秒、请求可用率≥99%。并发4和6均达标，选哪个取决于业务优先级：

- **追求达标条件下的最高吞吐量 → 选并发6。** 相比并发4，每分钟多处理约6,900个token，增幅为6.36%。升至并发8后，总吞吐量仅再增加0.45%，首token延迟中位数却升至24.86秒，单请求输出速度降至8.60 token/秒，两项均未达标。
- **追求交互体验 → 从并发4起测。** 相比并发6，首token延迟中位数缩短约6.40秒，单请求输出速度从10.62提高到14.66 token/秒。并发4和6分别答对27道和28道题，仅相差1道，准确率差异仍需在更大题集上复验。

## 复测配置

对比了强制即时执行（Eager）、显式指定解码图捕获、由引擎自选执行方式等配置，以及不同批处理预算和显存利用率后，吞吐量最高的达标测点采用以下设置：

| 配置项 | 实测设置 |
| --- | --- |
| 模型与并行方式 | BF16权重，四卡张量并行（TP4），启用 `--language-model-only` |
| 工具调用与推理解析 | 启用 `--enable-auto-tool-choice`，`--tool-call-parser` 与 `--reasoning-parser` 均设为 `muse` |
| 调度预算 | `--max-num-batched-tokens 8192`，`--max-num-seqs 8` |
| 显存与执行方式 | `--gpu-memory-utilization 0.85`，保留引擎默认执行方式 |

其中8是引擎每轮调度的序列数上限，6是评测端同时推进的题目数，二者是不同维度，不要混淆。复测时可直接参考仓库中的 [`vllm-tp4-ascend-910b4-1-baseline.yaml`](https://github.com/modelsphere/model-catalog/tree/master/models/muse-glimmer-1.5-30b) 配置文件，固定上述引擎参数，用自己的工具调用数据分别跑并发4和6，再依据首token延迟和任务通过率选择部署档位。

**适用边界说明：** 本次测评仅覆盖文本工具调用场景，题集为50道BFCL V4多轮长上下文题目，图文输入能力与更大并发区间（如12、16）尚未验证，后续会补充。

---

Muse-Glimmer-1.5-30B 在昇腾910B4-1上的完整 recipe（含上述引擎参数、启动命令和复测脚本）见 [`models/muse-glimmer-1.5-30b/vllm-tp4-ascend-910b4-1-baseline.yaml`](https://github.com/modelsphere/model-catalog/tree/master/models/muse-glimmer-1.5-30b/vllm-tp4-ascend-910b4-1-baseline.yaml)。欢迎浏览 [ModelSphere模型目录](https://modelsphere.github.io/model-catalog/)查看更多模型的适配记录，也欢迎在该 recipe 下提交你自己的昇腾硬件、引擎版本和实测结果。