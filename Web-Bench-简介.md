
⭐️ [教程：从零设计一个项目](https://github.com/bytedance/web-bench/wiki/Project-Tutorial-CN)：Web-Bench 开源的目标之一是借助社区力量补齐项目，预计在 Web-Bench 2.0 中将新增 50 项目，使项目总数达到 100（2000 任务）。在此邀请更多同学参与 Web-Bench 的开源建设！

# Web-Bench 概要
新基准 Web-Bench 用于评估 LLM 在真实 Web 项目 🌐 上的编程表现，相关成果已发表在 [arXiv](https://arxiv.org/abs/2505.07473)、[GitHub](https://github.com/bytedance/web-bench) 和 [HuggingFace](https://huggingface.co/datasets/bytedance-research/Web-Bench)。也发布了公开的 [Leaderboard](https://huggingface.co/spaces/bytedance-research/Web-Bench-Leaderboard)。
- 结构：50 个独立开发的真实 Web 项目 🌐；这些项目覆盖较常见的业务场景（购物/博客/表格/画板/小游戏/..），包括核心的 Web Standards（DOM/BOM/CSS/SVG/Canvas/EcmaScript/Typescript/..） 和常用的 Frameworks（React/Vue/Redux/Tailwind/Nextjs/Prisma/..）。
- 评估实验：让各种 LLM 在我们开发的基准 Agent 上跑，并用 Playwright E2E cases 验证结果的正确性。LLM 一次通过率（Pass@1）最高也仅有 25.1%（claude-3-7-sonnet），即 LLM 平均能完成项目的前 5 步（总 20）；Pass@2（带着 error context 再运行一次） 最高仅 35.3%。 
- 复杂度：以前端工程视角看，这些项目属于中低复杂度。显然 LLM Coding 在真实项目中还有很大的提升空间 💪🏻，做这件事的初衷也是希望结合前端的工程经验探索一套基准，为 LLM 编程这个细分领域添砖加瓦。

## 背景
2024 下半年在广泛阅读 LLM 编码基准论文后，发现一些共性问题和机会：

| 基准要素 | 现有问题 | Web-Bench |
|---|---|---|
| 人员结构 | Top 基准中，大部分研究者是职业研究者或在校硕博，大部分没有深度参与到行业内的项目开发。也可能是这个原因，几乎所有基准都是直接用竞赛题或现成的开源项目（另一个原因：数据是现成的）。 | 我们是一群前端，有工程经验上的相对优势，能够构造项目级 Bench，尤其熟悉经典的 Browser-Server Web Projects。 |
| 基准结构 | SWE-Bench 和我们目标较接近，数据来源于 Github 开源项目 PR，数据集是一系列离散的任务集合。 | 通过人工构造的项目可以让我们更加关注在产品所需要的能力方面。评测的过程中难度逐渐提高，类似游戏的闯关模式；同时尽量覆盖 Web 开发中所用到的协议和框架，能较全面验证 LLM Web Coding 能力。 |
| 基准饱和 | 早期（2022 年前）的代码基准逐渐饱和，对大模型的评价和引导作用在减弱，如 HumanEval Pass@1 已达到 99.4%，MBPP 94.2%。 | 在我们给定的基准 Agent 上，SOTA（Claude 3.7 Sonnet）Pass@1 仅有 25.1%，显著优于 SWE-Bench 的值 65.4% (Verified) 和 33.8% (Full) ，给未来留出足够的空间；通过有一定复杂度的软件工程任务能较准确区分出模型间的差异。 |

# Web-Bench 论文简介

## 摘要
> 大语言模型在编程领域的应用在快速迭代：从代码助手、发展到自主编程代理 、再到通过自然语言生成完整项目。早期的大模型代码基准主要关注代码生成的准确性，但这些基准逐渐饱和，对大模型的评价和引导作用在减弱，如 HumanEval Pass@1 已达到 99.4%，MBPP 94.2%。在解决基准饱和问题的各种尝试中，软件工程方向脱颖而出，但现存的软件工程基准的饱和度也在快速上升。为此，本文提出了一种新的基准 Web-Bench，包含 50 个项目，每个项目包含 20 个有时序依赖关系的任务，他们依次实现了项目的各个特性，逼真模拟了人类开发项目的过程。Web-Bench 在设计时考虑了如何覆盖 Web 应用开发所依赖的基础：Web Standards 和 Web Frameworks。由于它们的庞大规模和复杂度，以及设计项目的工程师具备 5-10 年开发经验，最终设计出来的项目对于人类资深工程师而言都具有一定的复杂度（单项目平均 4-8 小时完成）。在我们给定的基准 Agent（Web-Agent）上，SOTA（Claude 3.7 Sonnet）Pass@1 仅有 24.1%，显著优于 SWE-Bench 的值 65.4% (Verified) 和 33.8% (Full) 。最后讨论了在任何开发领域中，Standards 和 Frameworks 分别代表着基础知识和效率工具，LLM 需要面向 Standards 和 Frameworks 做训练数据的优化。

## 基准结构

目标：Dataset = 50 Projects * 20 Tasks/Project，Projects 覆盖核心前端标准、主流前端框架。

1. Dataset（数据集）：Projects 合集，提供 Full Dataset，未来有需要可提供 Lite Dataset。
2. Project（项目）：Dataset 中的一项。
3. Task（任务）：含需求描述、E2E 测试用例；20 个有时序递进关系的 Task 组成一个 Project。平均每个任务有 3.6 个测试用例，平均每个项目有 72.4 个测试用例。

20 个有时序递进关系的 Task 组成一个 Project。如下图，Task-2 依赖 Task-1 的执行结果（'main' 元素）：

<img width="500" src="https://github.com/user-attachments/assets/0fe13b4e-2567-4639-a8fd-0946990d027e" alt="benchmark-construction" />

## 校准项目
引入了人工校准过程排除 tests、tasks 中的 bug。经过校准的项目成为“稳定项目”，目前开源了 50 个稳定项目。

以下是部分稳定项目的标准解（人类写的代码）。从这些视频也能看出，这些项目仍然属于人类开发的大型项目中的某个模块，但即使如此对现有 LLM 来说，也足够有挑战。未来随着 LLM 能力的提升，Web-Bench 也应该适时升级。

<table>
<tr>  
<td width="300">
 <img width="300" src="https://github.com/user-attachments/assets/17b69b6e-2780-4c41-b75b-f7b00b1c71ab" alt="canvas-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/40cb609c-b9ab-49c8-92c9-f68b62f0bbc1" alt="threejs-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/d5a69cae-aa86-4a6e-b5e6-b51ab4a5a1c0" alt="calculator-3x" /> 
</td>  
<td width="300">
 <img width="300" src="https://github.com/user-attachments/assets/e025c84e-a2c1-40f0-96d0-7806df321370" alt="svg-solar-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/e66cc1bb-bcde-4cba-916b-1f81f47e2638" alt="svg-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/97c8205d-dfc4-47de-ab3f-85635f677597" alt="react-new-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/ca8f467f-58dd-4f19-9434-0307662d0735" alt="survey-3x" />
</td>  
<td width="300">
 <img width="300" src="https://github.com/user-attachments/assets/4645efaf-6c62-4c4d-85d0-2752487b3f89" alt="chart-builder-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/8726b2c1-26ec-4658-a964-90b6393b9674" alt="grid-tailwind-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/20387863-69ef-4d8d-8a3e-e5f23fcbc399" alt="table-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/408127a2-ecf1-4b5a-b353-d0a5b37dd912" alt="expression-3x" /> 
 <img width="300" src="https://github.com/user-attachments/assets/361b151a-54da-4bb4-8e3e-d7b455fc340d" alt="bom-3x" /> 
</td>  
</tr>
<table>


## 评估流程

### 评估器
<img width="700" src="https://github.com/user-attachments/assets/e1f69d2e-f738-419c-8704-c058d892ea07" alt="evaluator-workflow" /> 

### Web-Agent
Web-Agent 是 “Evaluator” 中步骤 3 所描述的 agent 的一个实例。Web-Agent 是 Web-Bench 与 LLM 之间的交互模块，主要职责包括构建提示（prompt）、请求 LLM 接口，以及从 LLM 响应中提取生成的文件。

<img width="500" src="https://github.com/user-attachments/assets/09a6e6d3-8d4e-47e2-83dc-efb62cc41901" alt="web-agent-workflow" /> 


### 评估流程示例

以计算器项目为例：

#### 初始状态
<img width="700" src="https://github.com/user-attachments/assets/643eb157-f510-4865-901b-0c6202447fe5" alt="calculator-init" /> 

#### 最终状态
人类写的代码，完成 20 tasks 之后：

https://github.com/user-attachments/assets/28accfd5-b20c-438a-9345-d1f5963621a7

#### Tasks & Tests 
<img width="700" src="https://github.com/user-attachments/assets/6c4dcd63-c386-42a6-b627-1cd2071e0306" alt="calculator-tasks-tests" />

#### 评估过程
https://github.com/user-attachments/assets/21af440c-79fb-4ba9-8c60-8bd77a6d1989

## 评估实验结果
### 基准 SOTA 对比
如下图，Web-Bench 在我们给定的 Web-Agent 上，Pass@1 SOTA（claude-3-7-sonnet-20250219-thinking）25.1%。显著低于（优于）SWE-bench Full 和 Verified 子集。HumanEval 和 MBPP 都进入饱和区。

<img width="500" src="https://github.com/user-attachments/assets/6cd7254c-f0df-408a-94e9-3874d97d0184" alt="sotas" />

### LLM 对比
如下二图，“claude-3-7-sonnet-20250219-thinking” 在 Pass@1 和 Pass@2 上均取得了最高成绩（采用 Best-of-5 采样，全文一致）。
- Pass@1 的分布：Claude 系列模型表现最佳，其次是 GPT、Doubao、DeepSeek、LLAMA、Gemini、Qwen 等。
- Pass@2 的分布：Claude 系列模型同样表现最佳，其次是 Doubao、DeepSeek、GPT、Gemini、LLAMA、Mistral 等。

<img width="400" src="https://github.com/user-attachments/assets/845d2cc4-e2e3-452d-ac6f-180ddc9c112f" alt="pass-1" />
<img width="400" src="https://github.com/user-attachments/assets/f460ebb6-6ee2-4a30-a99c-e1f301dedd11" alt="pass-2" />
  
各类 LLM 系列的 Pass@2 分布表明，更新的模型或参数规模更大的模型在 Web-Bench 中通常表现更好，这与广泛观察到的 Scaling Law 一致。

<img width="400" src="https://github.com/user-attachments/assets/955f2d8d-09a6-407d-91af-b1ab11256fe5" alt="pass-2-series" />
<img width="400" src="https://github.com/user-attachments/assets/7e4b0c9b-425f-44a9-9074-a0ffb1cd5b6c" alt="pass-2-series-2" />
  
无论是 Pass@1 还是 Pass@2，闭源模型（图中以红色标识）仍然具有一定优势。

<img width="500" src="https://github.com/user-attachments/assets/1452b056-d055-48b1-b0c6-8a6789e87a4e" alt="open-closed" />

# 更多
更进一步的分析，如评估器和 Web-Agent 的工作细节，编码基准的发展方向讨论等可移步 Paper https://arxiv.org/abs/2505.07473 。

## 使用
- 评估 [LLM 或 Agent](https://github.com/bytedance/web-bench?tab=readme-ov-file#-set-up)
- 下载[数据集](https://huggingface.co/datasets/bytedance-research/Web-Bench)
- 查看 [Leaderboard](https://huggingface.co/spaces/bytedance-research/Web-Bench-Leaderboard)，提交评估结果

## 贡献
- [项目贡献指南](https://github.com/bytedance/web-bench/wiki/Web-Bench-%E7%AE%80%E4%BB%8B)

## 路线图
1. 探索覆盖更多 Web Standards 和 Frameworks
2. 探索覆盖更多业务场景
3. 更多的工程领域，比如后端典型项目、BI 等
4. 探索提升 Project 构建效率