# bge-cpu

这个仓库通过 `docker compose` 启动 CPU 版 Infinity，并默认限制容器 CPU 用量，避免把整机跑满。

默认关闭自动重启；如果模型启动失败，不会进入反复拉起的高 CPU 循环。

当前默认使用 `torch` 引擎，避免 `optimum` 在 CPU 上首次启动时触发重 ONNX 优化。

## 当前默认限制

- `CPU_LIMIT=2.0`
  表示容器最多使用 2 个逻辑 CPU。
- `CPU_THREADS=2`
  表示常见 OpenMP/BLAS 线程池最多使用 2 个线程。

这两个默认值已经写在 [docker-compose.yml](/home/leo/work/bge-cpu/docker-compose.yml:1) 的变量回退里；即使没有 `.env` 也会生效。

## 修改 CPU 限制

如果要自定义限制，先复制示例环境文件：

```bash
cp .env.example .env
```

然后修改：

```dotenv
CPU_LIMIT=1.5
CPU_THREADS=2
```

说明：

- `CPU_LIMIT` 是容器级硬上限，支持小数，比如 `0.5`、`1.0`、`1.5`、`2.0`
- `CPU_THREADS` 是库内部线程数，通常不应高于 `CPU_LIMIT`

## 启动

```bash
docker compose up -d
```

查看启动日志：

```bash
docker compose logs -f bge-m3
```

## 验证限制是否生效

查看 compose 展开后的配置：

```bash
docker compose config
```

查看运行时 CPU 使用：

```bash
docker stats bge-m3-infinity
```

## 引擎说明

当前配置使用 `torch`：

- 启动路径更直接，不依赖 ONNX 首次图优化
- 更适合你现在这个“先压住 CPU、避免重启风暴”的目标

如果以后要切回 `optimum`，需要把 [docker-compose.yml](/home/leo/work/bge-cpu/docker-compose.yml:1) 里的 `--engine torch` 改回 `--engine optimum`。

## 下载模型

```bash
uv run hf download BAAI/bge-m3 \
    --local-dir ./models/bge-m3 \
    --include "*.json" \
    --include "*.txt" \
    --include "*.model" \
    --include "*.safetensors"
```
