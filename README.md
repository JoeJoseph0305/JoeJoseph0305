# Hi, I'm Joe 👋

运维开发工程师，正在把 AI agent 从“单次问答”推进到可复用的运维自动化流程：
只读巡检先行、结构化输出、生产变更前必须有安全门禁和人工确认。

DevOps engineer turning AI agents into reusable operations automation:
read-only inspection first, structured output, and a safety gate with human
approval before any production change.

## Projects

| 项目 | 做什么 |
| --- | --- |
| [server-health-agent](https://github.com/JoeJoseph0305/server-health-agent) | 服务器巡检 CLI：CPU / 内存 / 磁盘 / Docker / systemd 检查，输出 JSON + Markdown 报告，人和 AI agent 都能直接读 |
| [log-doctor](https://github.com/JoeJoseph0305/log-doctor) | 日志诊断 CLI：错误聚类、高频异常统计、时间线还原，生成故障报告，可选大模型总结 |
| [deploy-guard](https://github.com/JoeJoseph0305/deploy-guard) | 部署前安全门禁：Git / 环境变量 / Compose / 端口 / 磁盘检查，给出 PASS / WARN / BLOCK 结论和回滚清单 |

三个项目都是零运行时依赖的 Python 工具，带单元测试和 GitHub Actions CI，
退出码即结论，方便接入脚本、流水线和 AI agent 工作流。

All three are zero-dependency Python CLIs with unit tests and CI.
Exit code is the verdict, so they drop straight into scripts, pipelines,
and AI-agent workflows.

## Focus

- DevOps / 运维开发自动化
- AI agent workflows with guardrails
- Linux · Docker · Python · CI/CD
