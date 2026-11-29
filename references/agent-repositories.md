# Agent 与 AI 应用参考仓库

按仓库收集值得长期参考的 AI Agent 工程样板、官方 Cookbook 与应用架构参考。外部 Agent Skills 的内容与分发方式见 [Skill 仓库](./skill-repositories.md)。

优先收录提供可运行示例或能从源码查证架构设计的仓库。收录时核对上游 README、项目目录与许可文件，写明适用场景和可复用的工程做法。

## 速查表

| 仓库 | 维护方 | 代表场景 | 技术栈 | 协议 / 类型 |
| --- | --- | --- | --- | --- |
| [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) | Anthropic | 桌面与浏览器操控、跨会话编码、托管 Agent 集成、客服与金融分析 | Claude API、Claude Agent SDK、Claude Managed Agents | MIT / 官方应用样板 |

## 收录条目

### anthropics/claude-quickstarts

Anthropic 官方维护的可部署应用参考实现合集，展示如何用 Claude API、Claude Agent SDK 与 Claude Managed Agents 构建应用。

- **桌面操控** [`computer-use-demo`](https://github.com/anthropics/claude-quickstarts/tree/main/computer-use-demo) 提供完整桌面环境，[`computer-toolset`](https://github.com/anthropics/claude-quickstarts/tree/main/computer-toolset) 演示通过 VNC 接入 `computer_toolset_20260801` 的最小实现。macOS 原生样板 [`computer-use-best-practices`](https://github.com/anthropics/claude-quickstarts/tree/main/computer-use-best-practices) 演示显式工具定义、截图缩放、历史截图的上下文裁剪、提示词缓存、服务端上下文压缩、沙箱 Shell 和执行轨迹记录。
- **浏览器操控** [`browser-use-demo`](https://github.com/anthropics/claude-quickstarts/tree/main/browser-use-demo) 通过 Playwright 操作网页元素，[`browser-toolset`](https://github.com/anthropics/claude-quickstarts/tree/main/browser-toolset) 则用 Chrome DevTools Protocol（CDP）演示 `browser_toolset_20260801` 控制单个标签页的最小实现。
- **自主编码** [`autonomous-coding`](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding) 用 Claude Agent SDK 实现双 Agent 分工。初始化 Agent（initializer）建立功能清单，后续编码 Agent（coding agent）逐项实现和验证，并用 Git 与清单记录跨会话进度。
- **Managed Agents 生产集成** [`managed-agents/`](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents) 收录聊天界面与应用（`chat-sdk`、`copilot-kit-ag-ui`、`roadtrip-planner`）、定时简报与知识整理（`daily-brief`、`knowledge-wiki`），以及外部工具和平台接入（`linear`、`mcp-server-typescript`、`sentry`、`sentry-autofix`、`slack`）。
- **经典业务样板** [`customer-support-agent`](https://github.com/anthropics/claude-quickstarts/tree/main/customer-support-agent) 演示接入知识库的客服助手，[`financial-data-analyst`](https://github.com/anthropics/claude-quickstarts/tree/main/financial-data-analyst) 演示通过对话分析金融数据并生成交互式图表。

#### 核心启发

设计新 Agent 时，可参考双 Agent 如何靠 Git 与功能清单接续编码、桌面与浏览器工具如何执行操作并控制交互成本，以及托管 Agent 如何由无状态 Webhook 或 Cron 触发。自建工作流或 Bot 可用 Vault 管理凭证，像 `daily-brief` 一样为每次运行设硬性预算上限并显式报告数据源读取失败，像 `knowledge-wiki` 一样将原始文档蒸馏为保留来源的版本化知识库。
