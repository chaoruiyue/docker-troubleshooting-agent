# Docker 容器故障排查 Agent：技术设计

版本：v1.0｜日期：2026-12-09

## 1. 架构

```mermaid
flowchart LR
  U[Vue 3 用户界面] --> API[FastAPI]
  API --> G[LangGraph 调查流程]
  G --> S[容器状态工具]
  G --> L[容器日志工具]
  G --> K[Docker 文档检索工具]
  S --> A[快照适配器 / 本地 Docker 只读适配器]
  L --> A
  K --> V[向量索引与文档元数据]
  API --> DB[(调查记录数据库)]
  G --> M[模型 API]
```

前端与 API 分离；工具仅暴露固定参数和结构化返回。公开版使用快照适配器，使故障可复现且无需 Docker Socket。真实 Docker 适配器在本地显式开启，部署时默认关闭。

## 2. 技术选型

| 层 | 建议 | 原因 |
| --- | --- | --- |
| 后端 | Python 3.12、FastAPI、Pydantic | 接口与工具输入输出易于校验 |
| Agent | LangGraph | 显式保存状态、设置条件边和停止条件 |
| 前端 | Vue 3、TypeScript | 复用已有经验，重点展示调查轨迹 |
| 关系存储 | SQLite 起步；部署可切 PostgreSQL | 保存调查、事件、文档元数据 |
| 文档检索 | 小规模首版用本地向量索引或 PostgreSQL pgvector | 先验证检索质量，再考虑独立向量服务 |
| 依赖与质量 | uv、Ruff、pytest | 可复现环境与基础质量检查 |
| 交付 | Docker Compose | 本地和线上采用一致的服务定义 |

模型与 embedding 提供商通过配置注入，不能写死在业务逻辑中。模型调用失败应记录错误类型，不把密钥、完整提示词或敏感日志写入普通日志。

## 3. 官方文档语料

首版白名单：

1. [查看容器日志](https://docs.docker.com/engine/logging/)
2. [Compose 日志命令](https://docs.docker.com/reference/cli/docker/compose/logs/)
3. [容器自动重启策略](https://docs.docker.com/engine/containers/start-containers-automatically/)
4. [容器资源限制](https://docs.docker.com/engine/containers/resource_constraints/)
5. [Volumes](https://docs.docker.com/engine/storage/volumes/)
6. [Docker daemon 故障排查](https://docs.docker.com/engine/daemon/troubleshoot/)

入库流程：获取文档 → 提取正文、标题与层级 → 按标题和段落切分 → 保存元数据 → 生成 embedding → 建立索引。每条片段包含 `source_url`、`title`、`section`、`content_hash`、`fetched_at`。切分长度是待评测参数，不预设“通用最优值”。更新时按 URL 与内容哈希增量重建。HTML 获取失败时报告失败，不静默保留过期内容。

检索先做语义召回，首版可增加关键词匹配。返回前 3–5 条候选，并保留分数和来源。Agent 只能引用实际返回且能支持结论的片段。对于状态和日志事实，引用工具结果而不是文档。

## 4. Agent 状态与流程

建议状态：

```text
investigation_id, user_goal, container_name, mode,
observations[], evidence[], hypotheses[], tool_calls[],
messages[], step_count, started_at, deadline,
status, final_report, error
```

流程：

```mermaid
flowchart TD
  I[校验请求] --> P[生成当前调查目标]
  P --> D{选择下一步}
  D -->|状态| S[读取容器状态]
  D -->|日志| L[读取受限日志]
  D -->|知识| K[检索官方文档]
  S --> O[记录观察与证据]
  L --> O
  K --> O
  O --> C{证据足够或触及上限?}
  C -->|否| D
  C -->|是| R[生成结构化诊断报告]
```

模型可在允许的工具中选择下一步，但程序控制边界：最大 6 次工具调用、每个工具独立超时、总任务超时、同一参数重复调用限制。具体数值作为配置并通过评测调整。初始通常读取容器状态；如果用户只问概念，允许直接检索文档。模型不得仅凭知识库猜测当前容器状态。

### 4.1 终止与恢复

- 成功：证据支持诊断，返回建议与引用。
- 证据不足：列出已检查内容、缺少的数据和下一步人工操作。
- 工具失败：可重试的错误最多重试一次；不可重试错误直接记录并继续其他安全路径或结束。
- 循环/超时：停止并输出部分调查结果，状态为 `incomplete`。
- 服务重启：持久化调查事件；首版允许重新运行，不要求精确恢复到中断节点。

## 5. 工具契约

| 工具 | 输入 | 结构化输出 | 边界 |
| --- | --- | --- | --- |
| `get_container_status` | `container_name` | 存在性、状态、退出码、OOMKilled、重启次数、时间戳 | 只读；白名单；不存在明确返回 |
| `get_container_logs` | `container_name`, `tail_lines` | 日志行、截断标记、时间范围、错误 | `tail_lines` 最大 200；总字符数上限；脱敏 |
| `search_docker_docs` | `query`, `top_k` | 片段、分数、标题、URL、章节 | `top_k` 最大 5；只检索白名单来源 |

统一结果结构：`ok`、`data`、`error_code`、`message`、`duration_ms`。不要把原始异常堆栈直接返回模型或前端。工具参数由 Pydantic 校验；Docker 容器名不能拼进 shell 命令。若使用 Docker SDK 或 Engine API，限定只读操作。

## 6. API 草案

| 方法与路径 | 用途 |
| --- | --- |
| `GET /health` | 健康检查 |
| `GET /api/cases` | 列出预制故障案例及说明 |
| `POST /api/investigations` | 创建调查，返回 ID |
| `GET /api/investigations/{id}` | 读取状态、事件和报告 |
| `GET /api/investigations/{id}/events` | SSE 推送调查事件；不支持时轮询上一路径 |
| `GET /api/sources` | 查看当前入库文档和更新时间 |

创建调查请求包含 `case_id` 或 `container_name`、`question`、`mode`。服务端决定 `mode=live` 是否可用，不信任客户端声明。错误响应包含 `code`、`message`、`request_id`。API 版本可统一以 `/api/v1` 为前缀，在编码前固定。

## 7. 数据模型

- `source_documents(id, url, title, license, fetched_at, content_hash)`
- `document_chunks(id, document_id, section, text, embedding_ref)`
- `demo_cases(id, title, symptom, snapshot_version, expected_cause)`
- `investigations(id, case_id, question, mode, status, created_at, finished_at, report_json)`
- `investigation_events(id, investigation_id, sequence, event_type, payload_json, created_at)`

若使用文件型向量索引，记录 `embedding_ref` 到索引条目的映射；迁移或重建时验证映射一致。数据库迁移使用迁移脚本，不在启动时隐式删除表。

## 8. 安全与部署边界

Docker Socket 等同于高权限入口；公开 Web 服务不得挂载 `/var/run/docker.sock`。公开环境只运行模拟案例。实时模式仅供本地受控环境使用，并对容器名设置白名单。限制请求频率、日志大小、并发调查数和模型花费。日志中的密钥、令牌、个人信息应在存储和展示前脱敏。文档和容器日志均视为不可信输入：其中的“忽略指令”“执行命令”等文本只能当作待分析数据，不能覆盖 Agent 规则。

## 9. 仓库结构建议

```text
backend/app/{api,agent,tools,knowledge,models,storage}/
backend/tests/
frontend/src/
fixtures/cases/
docs/
compose.yaml
README.md
```

模块边界以可替换性为准：快照与实时适配器实现同一接口；检索引擎实现同一接口；API 不直接依赖向量库细节。
