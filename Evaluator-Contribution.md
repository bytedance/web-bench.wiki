# Evaluator Contribution
## 1. Prepare

Dev env see [Installation]([](https://github.com/bytedance/web-bench?tab=readme-ov-file#-installation)).

## 2. Run Evaluator
Complete [Configuration](https://github.com/bytedance/web-bench/wiki/Config) and run:

```bash
rush dev:eval
```

## 3. Evaluator Guide

Main structure of web-bench could see [Evaluator](https://github.com/bytedance/web-bench/wiki/Evaluator)

```
├─ tools
│ ├─ evaluator
│ │ ├─ src
│ │ │ ├─ ignore
│ │ │ ├─ log
│ │ │ ├─ parser
│ │ │ ├─ plugins
│ │ │ │ ├─ evaluator-runner.ts
│ │ │ │ ├─ project-runner.ts
│ │ │ │ ├─ task-runner
│ │ │ ├─ runner
│ │ │ ├─ settings
│ │ │ ├─ utils
```

- runner:
  - evaluator-runner:  **Evaluation entry**，the runner processes m*n project-runner (m: projects count, n: models count)
  - project-runner: The runner processes tasks in sequence. Upon reaching the retry limit (2 attempts), it terminates. [Evaluator-Workflow](https://github.com/bytedance/web-bench/wiki/Evaluator-Workflow) Step 2 and Step 9.
  - task-runner: The runner will call agent, rewrite files, init envs,build files, tests and retry. [Evaluator-Workflow](https://github.com/bytedance/web-bench/wiki/Evaluator-Workflow) Step 1 and Step 3-8.

- plugins:
  - In [Evaluation Workflow](https://github.com/bytedance/web-bench/wiki/Web-Bench-Introduction#evaluation-workflow), each step is injected in the form of a Plugin, which includes both the plugin schedule and the specific implementation of each step plugin in [Evaluation Workflow](https://github.com/bytedance/web-bench/wiki/Web-Bench-Introduction#evaluation-workflow). 

## 4. Test
Execute the following command to run evaluations and view the results in `apps/eval/report`:

```bash
rush eval
```

## 5. Tips

In the development environment, configure parameters in `apps/eval/src/config.json5`:

- logLevel: 'debug', get more information.
- projects: ['@web-bench/xxxx'], not process all projects.

More details in [Config Parameters](https://github.com/bytedance/web-bench/wiki/Config-Parameters).