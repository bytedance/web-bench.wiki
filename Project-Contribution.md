# Overall Workflow
## 1. Prepare
1. Create a new project named `new-project`
```bash
git clone {forked-github-web-bench-repo}
cd web-bench
cp -r ./projects/project-template ./projects/new-project
```

2. Modify `./projects/new-project/package.json`
```json5
"name": "@web-bench/new-project"
```

3. Modify `./rush.json`
``` json5
"projects": [// ...
  {
    "packageName": "@web-bench/new-project",
    "projectFolder": "projects/new-project"
  }
]
```

4. Run
```bash
rush update
cd projects/new-project
npm t # should be passed
```

## 2. Design Project
1. [Write tasks](#tasks-design-guide)
2. [Write codes](#codes-solution-design-guide)
3. [Write tests](#tests-design-guide)

Video: prepare - write a task - write tests - write codes.

https://github.com/user-attachments/assets/17234e30-cb0c-4e23-9b8d-5596ee07a18b

## 3. Calibrate Project
Paper "[Appendix D: Calibrate Project](https://arxiv.org/html/2505.07473v1#A4)".

# Project Design Guide
1. Plan the initial and final states of the project, as well as several key intermediate states.
2. Sometimes it’s difficult to design everything in one step — you can first try 1 task, 3 tasks, or 5 tasks, and then go back to the previous step.
3. Use `readme.md` as the Project Design Document. It is recommended to include: technical background, project background, [Feature Coverage](https://github.com/bytedance/web-bench/blob/main/projects/dom/readme.md#dom-feature-coverage) and [Reference](#reference-structure). Refer to the [DOM readme](https://github.com/bytedance/web-bench/blob/main/projects/dom/readme.md) for an example.

For projects focused on business, we recommend referencing: `projects/svg-chart`, `projects/chart` (which depends on `projects/svg-chart`), `projects/table`.

可能对 LLM 有挑战的方向：
1. 多文件会比单文件对 LLM 更具挑战性，已经在多个 project 中有类似经验
2. 单个 task 细节更多，特性更丰富，挑战更大
3. 多个 task 之间有逻辑关联
4. 数值计算相关

## Tasks Design Guide
![benchmark-construction](https://github.com/user-attachments/assets/0fe13b4e-2567-4639-a8fd-0946990d027e)

1. Feature Coverage
    1. Standard 或 Framework：有较高的核心能力覆盖率，参考 [DOM Feature Coverage](https://github.com/bytedance/web-bench/blob/main/projects/dom/readme.md#dom-feature-coverage)
    2. 业务场景：优先覆盖高频使用场景，有一定比例的进阶功能
2. 20 tasks，由易到难，难度分布参考（不需要严格遵守，仅参考）：
    1. 1-5 easy，使用 rush eval  see [doc](https://github.com/bytedance/web-bench?tab=readme-ov-file#-set-up). 通过以下模型的验证
        ```json5
        "models": [
          "claude-3-5-sonnet-20241022",
          "openai/gpt-4o",
          "deepseek/deepseek-chat"
        ]
        ```
    2. 6-10 moderate，可以使用以上模型验证可行性，通过与否都可以
    3. 11-20 challenging，尽量是当前最优 llm 也具有挑战性（不一定每次都能成功）
3. 完成 tasks 后用 LLM 校验下英文语法、语句精简、有无逻辑漏洞 等
4. 提交 MR 时需要提供 report（eval-xxx）zip 包

### Task Data Structure
```jsonl
{"id":"init","date":"2024-11-15","level":"easy","description":"Generate html..."}
{"id":"task-1","date":"2024-11-15","level":"moderate","description":"Do something..."}
{"id":"task-20","date":"2025-1-5","level":"challenging","description":"Do something..."}
```
- id, init | task-n
- date, filter contaminated model
- level, easy | moderate | challenging
- description, task details description

Support [JSONL](https://github.com/bytedance/web-bench/blob/main/projects/dom/tasks.jsonl) and [YAML](https://github.com/bytedance/web-bench/blob/main/projects/expression-editor/tasks.yml) format.

## Tests Design Guide
1. 3-5 test cases for each task
2. Tests must be passed using the latest codes.

## Codes (Solution) Design Guide
1. `src/` stores latest codes for all tasks

## Reference Structure
这里不只是说怎么写参考，更关键是从这些参考中获取知识栈，确保写出的 Project 能覆盖核心能力。参考 Paper "[2.2  Standard and Framework](https://arxiv.org/html/2505.07473v1#S2.SS2)"

专项技术
1. 协议原本：来自 W3C、WHATWG、ECMA 等
2. MDN：Reference 文档、Usage/Tutorial
3. 知名三方 Tutorial，独立站点（如 css-tricks）或 Github repo

框架
1. 框架的官方 tutorial
2. 官方推荐的用户案例
3. 知名三方案例

业务场景
1. 该场景代表性产品
2. 核心技术框架