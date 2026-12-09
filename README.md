# Docker Troubleshooting Agent

一个正在开发的 Docker 容器故障排查 Agent。计划使用 Python、FastAPI、LangGraph 和 Vue 3，结合容器状态、受限日志与 Docker 官方文档，生成可追溯的诊断报告。

目前仓库包含项目设计文档，应用代码尚未开始开发。

## 项目文档

- [需求与范围](docs/requirements.md)
- [技术设计](docs/design.md)
- [评测方案](docs/evaluation.md)
- [开发与上线手册](docs/delivery.md)

## 首版目标

公开演示使用预制故障快照，展示 Agent 的工具调用、调查轨迹和带来源的诊断。真实 Docker Engine 连接仅计划用于本地受控环境。

资料来源为 [Docker 官方文档](https://docs.docker.com/)；其 [文档仓库](https://github.com/docker/docs)采用 Apache 2.0 许可证。
