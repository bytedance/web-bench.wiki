
# Web-Bench Overview
The new benchmark Web-Bench is designed to evaluate the coding capabilities of LLMs on real-world web projects 🌐. The related work has been released on [arXiv](https://arxiv.org/abs/2505.07473), [GitHub](https://github.com/bytedance/web-bench) and [HuggingFace](https://huggingface.co/datasets/bytedance-research/Web-Bench), along with a public [Leaderboard](https://huggingface.co/spaces/bytedance-research/Web-Bench-Leaderboard).

* Structure: Web-Bench consists of 50 independently developed real-world web projects 🌐, covering common business scenarios such as e-commerce, blogs, spreadsheets, drawing boards, and mini-games. These projects include core Web Standards (DOM, BOM, CSS, SVG, Canvas, ECMAScript, TypeScript, etc.) and popular Frameworks (React, Vue, Redux, Tailwind, Next.js, Prisma, etc.).
* Evaluation: Various LLMs are tested using our custom benchmark agent, and results are verified using Playwright E2E test cases. The highest Pass@1 (one-shot success rate) is only 25.1% (achieved by Claude-3-7-Sonnet), meaning the LLM can complete about the first 5 out of 20 tasks on average. The best Pass@2 (re-run with error context) reaches only 35.3%.
* Complexity: From a frontend engineering perspective, these projects are of low to medium complexity. Clearly, there is still significant room for improvement 💪🏻 in LLM coding for real-world projects. The original motivation for this work was to combine frontend engineering experience to build a practical and meaningful benchmark for this subfield of LLM programming.

## Background
In the second half of 2024, after extensively reviewing papers on LLM code benchmarks, we identified several common issues and opportunities:

| Benchmark | Problem | Web-Bench |
|---|---|---|
| Team | In most leading benchmarks, the majority of researchers are professional academics or graduate students, with limited hands-on experience in real-world industry projects. This may explain why nearly all benchmarks are built from competition problems or existing open-source projects — partly due to the availability of ready-made data. | In contrast, we are a team of frontend developers with practical engineering experience, giving us a relative advantage in constructing project-level benchmarks, particularly for classic browser–server web projects. |
| Benchmark Structure | Among existing benchmarks, SWE-Bench is closest to our goal. It sources data from GitHub pull requests, and the dataset consists of a collection of discrete tasks. | By manually constructing projects, we can focus more explicitly on capabilities required in real-world products. The evaluation is designed with progressive difficulty, similar to a level-based game experience. At the same time, we aim to cover the standards and frameworks commonly used in web development, enabling a more comprehensive assessment of LLM web coding capabilities. |
| Benchmark Saturation | Earlier benchmarks (before 2022) are gradually becoming saturated, which weakens their ability to evaluate and guide LLM development. For example, HumanEval has reached a Pass@1 of 99.4%, and MBPP is at 94.2%. | On our benchmark agent, the current SOTA (Claude 3.7 Sonnet) achieves only 25.1% Pass@1, which is significantly lower than SWE-Bench’s 65.4% (Verified) and 33.8% (Full), leaving ample headroom for future progress. Benchmarks built around software engineering tasks with moderate complexity can better distinguish between models’ capabilities. |

# Web-Bench Paper Introduction

## Abstract
> The application of large language models (LLMs) in the field of coding is evolving rapidly: from code assistants, to autonomous coding agents, and then to generating complete projects through natural language. Early LLM code benchmarks primarily focused on code generation accuracy, but these benchmarks have gradually become saturated. Benchmark saturation weakens their guiding role for LLMs. For example, HumanEval Pass@1 has reached 99.4% and MBPP 94.2%. Among various attempts to address benchmark saturation, approaches based on software engineering have stood out, but the saturation of existing software engineering benchmarks is rapidly increasing. To address this, we propose a new benchmark, Web-Bench, which contains 50 projects, each consisting of 20 tasks with sequential dependencies. The tasks implement project features in sequence, simulating real-world human development workflows. When designing Web-Bench, we aim to cover the foundational elements of Web development: Web Standards and Web Frameworks. Given the scale and complexity of these projects, which were designed by engineers with 5 to 10 years of experience, each presents a significant challenge. On average, a single project takes 4 to 8 hours for a senior engineer to complete. On our given benchmark agent (Web-Agent), SOTA (Claude 3.7 Sonnet) achieves only 25.1% Pass@1, significantly lower (better) than SWE-Bench's Verified (65.4%) and Full (33.8%) scores. Finally, we discuss that in any development field, Standards and Frameworks represent foundational knowledge and efficiency tools, respectively, and LLMs require optimization tailored to them.

## Benchmark Construction
The Web-Bench dataset contains 50 projects, each consisting of 20 tasks with sequential dependencies.

1. Dataset: a collection of projects. Due to the evaluation cost, we plan to provide a Lite version in the future.
2. Project: a single item in the dataset.
3. Task: including a description and several end-to-end (E2E) testcases. On average, there are 3.6 cases per task and 72.4 cases per project.

Task-2 depends on the execution result (’main’ element) of Task-1:

<img width="500" src="https://github.com/user-attachments/assets/0fe13b4e-2567-4639-a8fd-0946990d027e" alt="benchmark-construction" />

## Calibrate Project

Use Web-Bench evaluation tool to Calibrate a project. That is, check for design issues in the project:

1. Task issues, such as ambiguous descriptions, vulnerabilities, or obvious conflicts with testcases.
2. Testcase issues, such as not rigorous enough or too strict.

Calibrated projects are "stable projects", and 50 such stable projects have been open-sourced to date.

Below are canonical solutions (human-written code) for some of these stable projects. From the videos, it is also evident that these projects represent modules within larger human-developed systems. Nonetheless, even at this level, they remain highly challenging for current LLMs. As LLM capabilities continue to improve, Web-Bench should also evolve accordingly.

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

## Evaluation Workflow

### Evaluator
<img width="700" src="https://github.com/user-attachments/assets/e1f69d2e-f738-419c-8704-c058d892ea07" alt="evaluator-workflow" /> 

### Web-Agent
Web-Agent is an instance of the agent described in "Evaluator" Step 3. Web-Agent is the interaction module between Web-Bench and LLM. Its main responsibilities are to build prompts, request LLM API, and extract files from LLM response.

<img width="500" src="https://github.com/user-attachments/assets/09a6e6d3-8d4e-47e2-83dc-efb62cc41901" alt="web-agent-workflow" /> 


### Evaluation Workflow Example

Take the calculator project as an example:

#### Initial Task
<img width="700" src="https://github.com/user-attachments/assets/643eb157-f510-4865-901b-0c6202447fe5" alt="calculator-init" /> 

#### Final Task
After completing all 20 tasks, the human-written code is as follows:

https://github.com/user-attachments/assets/28accfd5-b20c-438a-9345-d1f5963621a7

#### Tasks & Tests 
<img width="700" src="https://github.com/user-attachments/assets/6c4dcd63-c386-42a6-b627-1cd2071e0306" alt="calculator-tasks-tests" />

#### Workflow
https://github.com/user-attachments/assets/21af440c-79fb-4ba9-8c60-8bd77a6d1989

## Evaluation Results
### Compare SOTAs
As shown in the following figure, HumanEval and MBPP have approached saturation. APPS and EvalPlus are approaching saturation. The SOTA for Web-Bench is 25.1%, which is lower (better) than that of the SWE-bench Full and Verified sets.

<img width="500" src="https://github.com/user-attachments/assets/6cd7254c-f0df-408a-94e9-3874d97d0184" alt="sotas" />

### Compare LLMs
'claude-3-7-sonnet-20250219-thinking' achieves the highest Pass@1 and Pass@2 (using Best-of-5 sampling, as used throughout). 

* From the Pass@1 distribution, Claude-series models exhibit the highest performance, followed by GPT, Doubao, DeepSeek, LLAMA, Gemini, Qwen, and others. 
* From the Pass@2 distribution, Claude-series models exhibit the highest performance, followed by Doubao, DeepSeek, GPT, Gemini, LLAMA, Mistral, and others.

<img width="400" src="https://github.com/user-attachments/assets/845d2cc4-e2e3-452d-ac6f-180ddc9c112f" alt="pass-1" />
<img width="400" src="https://github.com/user-attachments/assets/f460ebb6-6ee2-4a30-a99c-e1f301dedd11" alt="pass-2" />
  

The Pass@2 distribution across LLM series indicates that newer or larger-parameter models generally perform better in Web-Bench, which aligns with the commonly observed scaling law.

<img width="400" src="https://github.com/user-attachments/assets/955f2d8d-09a6-407d-91af-b1ab11256fe5" alt="pass-2-series" />
<img width="400" src="https://github.com/user-attachments/assets/7e4b0c9b-425f-44a9-9074-a0ffb1cd5b6c" alt="pass-2-series-2" />
  
regardless of Pass@1 or Pass@2, closed-source models (shown in red) also appear to have an advantage. 

<img width="500" src="https://github.com/user-attachments/assets/1452b056-d055-48b1-b0c6-8a6789e87a4e" alt="open-closed" />

# More
For a more in-depth analysis — such as the working details of the Evaluator and benchmark Agent, or discussions on the future directions of coding benchmarks — please refer to the full paper https://arxiv.org/abs/2505.07473 .

## Usage
- Evaluate [LLM or Agent](https://github.com/bytedance/web-bench?tab=readme-ov-file#-set-up)
- Download [Dataset](https://huggingface.co/datasets/bytedance-research/Web-Bench)
- Browse [Leaderboard](https://huggingface.co/spaces/bytedance-research/Web-Bench-Leaderboard), and submit evaluation result

## Contribution
- [Project Contribution Guide](https://github.com/bytedance/web-bench/wiki/Web-Bench-%E7%AE%80%E4%BB%8B)

## Roadmap
1. Explore more Web Standards and Frameworks
2. Explore more business scenarios
3. Explore more software engineer domains, e.g. backend, BI
4. Improve Project Construction Efficiency