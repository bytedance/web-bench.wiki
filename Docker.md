Refer to the [Docker setup guide](https://docs.docker.com/engine/install/) for instructions on installing Docker on your machine

## Evaluation Quick Start

Create a new empty folder, add **two files** in this folder:
```
./config.json5
./docker-compose.yml
```

For `config.json5`, copy the json below and edit by [Config Parameters](https://github.com/bytedance/web-bench/wiki/Config-Parameters):
```json5
{
  "models": [
    "openai/gpt-4o", 
    // You can add more models here
    // "claude-sonnet-4-20250514"
  ],
  // Eval one project only
  // "projects": ["@web-bench/react"]
}
```

For `docker-compose.yml`, copy the yaml below and **set environment**
```yaml
services:
  web-bench:
    image: maoyiweiebay777/web-bench:latest
    volumes:
      - ./config.json5:/app/apps/eval/src/config.json5
      - ./report:/app/apps/eval/report
    environment:
      # Add enviorment variables according to apps/src/model.json
      - OPENROUTER_API_KEY=your_api_key
      # Add more model's key
      # - ANTHROPIC_API_KEY=your_api_key
```

Run docker-compose:
```bash
docker compose up
```

Evaluation Report will be generated under `./report/`


## Build

```bash
docker build -f ./start.dockerfile -t web-bench .
```

## Usage

```bash
docker run -v $(pwd)/apps/eval/src/config.json5:/app/apps/eval/src/config.json5 -t web-bench
```

## Note
The current mode only supports evaluation, not development.

