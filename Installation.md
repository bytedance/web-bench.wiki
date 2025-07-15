Before install, check [Install Requirements](https://github.com/bytedance/web-bench/wiki/Install-Requirements)

# 1. Installation

1. Git clone web bench
```bash
git clone https://github.com/bytedance/Web-Bench.git
cd Web-Bench
```

2. Install pnpm, rush, playwright
```
npm i -g pnpm@9.12.0 @microsoft/rush@5.140.0 playwright@1.49.1
npx playwright install
```

3. Install dependencies in monorepo
```
rush update
```

4. Build repos
```
rush build
```

# 2. Usage
Complete [Configuration](https://github.com/bytedance/web-bench/wiki/Config) and run:

```
rush eval
```