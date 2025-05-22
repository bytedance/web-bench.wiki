
1. `apps/eval/src/config.json5`, this file must be created locally, full configuration in [Parameters](https://github.com/bytedance/web-bench/wiki/Parameters).

  ```json
  {
    "models": ["claude-3-5-sonnet-20241022", "openai/gpt-4o"],
    "agentMode": "local"
  }
  ```

2. `apps/eval/.env`, this file must be created locally

  ```bash
  ANTHROPIC_API_KEY=xxx
  OPENROUTER_API_KEY=xxx
  # Comment

  # OPENAI_API_KEY=xxx

  ```

  XXX_API_KEY is used in `apps/eval/src/model.json`

  ```json
  {
      "models": [
        {
          "model": "claude-3-5-sonnet-20241022",
          "apiKey": "{{ANTHROPIC_API_KEY}}"
        },
        {
          "model": "openai/gpt-4o",
          "apiKey": "{{OPENROUTER_API_KEY}}"
        }
      ]
    }
  ```


