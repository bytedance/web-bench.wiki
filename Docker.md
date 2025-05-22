Refer to the [Docker setup guide](https://docs.docker.com/engine/install/) for instructions on installing Docker on your machine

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

