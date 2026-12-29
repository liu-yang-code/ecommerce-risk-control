# 远端基础设施（192.168.10.128）

当前工作区的后端依赖使用 `uv` 管理；PostgreSQL、Redis、Neo4j、Kafka 和
Mailpit 运行在 `192.168.10.128` 的独立 Compose 项目中。它和虚拟机上已有的
`knowledge_manager` 项目（`km-*` 容器）使用不同的项目名、网络和卷，不要对
`knowledge_manager` 执行重启、删除或重建操作。

## 1. 部署位置与隔离边界

| 项目 | 值 |
| --- | --- |
| Compose 项目 | `ecom-risk-control` |
| 虚拟机目录 | `/opt/ecommerce-risk-control` |
| Compose 文件 | `/opt/ecommerce-risk-control/docker-compose.yml` |
| 网络 | `ecom-risk-control_default` |
| 容器名前缀 | `rc-*` |
| 数据卷前缀 | `ecom-risk-control_*` |

日常命令先登录虚拟机，再进入项目目录：

```bash
ssh root@192.168.10.128
cd /opt/ecommerce-risk-control
docker compose --env-file .env ps
docker compose --env-file .env logs --tail=100 kafka
```

只操作本项目，例如重启单个服务：

```bash
docker compose --env-file .env restart postgres
docker compose --env-file .env up -d postgres redis neo4j kafka mailpit
```

`docker compose down -v` 会删除本项目的数据库卷，不要在有数据时无意执行。

## 2. 镜像版本与端口

镜像版本已与虚拟机中现有项目的版本对齐；Redis 和 Neo4j 使用同一镜像标签，
PostgreSQL 使用相同的 ParadeDB PostgreSQL 17 镜像。

| 服务 | Compose 镜像 | 实际运行版本 | 宿主机端口 → 容器端口 |
| --- | --- | --- | --- |
| PostgreSQL | `paradedb/paradedb:17-v0.28.4` | PostgreSQL 17.12（ParadeDB 17） | `15432 → 5432` |
| Redis | `redis:7.4-alpine` | Redis 7.4.12 | `16379 → 6379` |
| Neo4j | `neo4j:5.26.35-community` | Neo4j 5.26.35 | `17474 → 7474`、`17687 → 7687` |
| Kafka | `apache/kafka:3.9.0` | Kafka 3.9.0（KRaft 单节点） | `29092 → 29092` |
| Mailpit | `axllent/mailpit:v1.21` | Mailpit v1.21 | `11025 → 1025`、`18025 → 8025` |
| Prometheus | `prom/prometheus:v3.1.0` | 未启动（可选） | `19090 → 9090` |
| Grafana | `grafana/grafana:11.4.0` | 未启动（可选） | `13000 → 3000` |

与原 `docker-compose.yml` 相比，PostgreSQL 从 PostgreSQL 16 对齐到 PostgreSQL 17，
Neo4j 从 `5.26-community` 浮动标签对齐到 `5.26.35-community`；Kafka 使用项目
原有版本 `3.9.0`。Neo4j 的 APOC 插件配置已移除，因为应用不调用 APOC 过程。

如果本机以前用 PostgreSQL 16 运行过旧的 `pgdata` 卷，不能直接交给 PostgreSQL 17
容器挂载；本次远端部署使用的是全新项目卷，没有复用旧数据。旧本地演示数据需要
重新初始化或先导出再导入。

Kafka 的宿主机监听地址通过 `KAFKA_ADVERTISE_HOST=192.168.10.128` 配置；如果
仍使用 `localhost`，在 Windows 上运行的后端会收到只能在虚拟机内部解析的 broker
地址。Neo4j、PostgreSQL 和 Redis 的连接地址通过根目录 `.env` 的
`NEO4J_URI`、`POSTGRES_HOST`、`REDIS_HOST` 指向虚拟机。

## 3. 资源限制

虚拟机总内存约 3.8 GiB，且已有 `knowledge_manager` 在运行。本项目的 Compose
变量把核心服务内存限制为：

```text
PostgreSQL 448 MiB / Redis 128 MiB / Neo4j 1100 MiB / Kafka 800 MiB / Mailpit 48 MiB
```

资源实测后（2026-12-29）五个核心容器均为 healthy，虚拟机仍有约 1 GiB 可用内存。
为留出余量，Prometheus 和 Grafana 当前未启动；如需启动，先确认内存余量：

```bash
docker compose --env-file .env up -d prometheus grafana
```

内存参数由部署目录 `.env` 中的 `POSTGRES_MEM_LIMIT`、`REDIS_MEM_LIMIT`、
`NEO4J_MEM_LIMIT`、`KAFKA_MEM_LIMIT` 等变量覆盖，不需要修改 Compose 文件的默认值。

## 4. 本机连接与初始化

根目录 `.env` 已设置为：

```text
POSTGRES_HOST=192.168.10.128
POSTGRES_PORT=15432
REDIS_HOST=192.168.10.128
REDIS_PORT=16379
NEO4J_URI=bolt://192.168.10.128:17687
KAFKA_BOOTSTRAP=192.168.10.128:29092
SMTP_HOST=192.168.10.128
SMTP_PORT=11025
```

后端依赖与初始化：

```powershell
cd backend
uv sync --frozen
uv run python -m scripts.init_db
uv run python -m scripts.seed_demo
uv run python -m scripts.train_and_publish
```

`backend/pyproject.toml` 是依赖声明，`backend/uv.lock` 是锁定结果。原
`backend/requirements.txt` 已移除，避免两套依赖声明漂移。

启动后端后访问 `http://127.0.0.1:8000/healthz`，应同时看到 PostgreSQL、Redis、
Neo4j、Kafka 为 `up`。当前环境已通过真实种子流程写入 272 条事件并完成模型
训练与发布（实际模型版本写入根目录 `.env` 的 `ACTIVE_MODEL_VERSION`）。
