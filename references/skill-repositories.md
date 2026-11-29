# Skill 仓库

按仓库收集值得长期参考的外部 Agent Skills 项目，包括多 Skill 集合，以及在内容或分发方式上值得借鉴的官方与社区仓库。单个 Skill 的收藏见[分散 Skills](./standalone-skills.md)，应用样板与架构参考见 [Agent 与 AI 应用参考仓库](./agent-repositories.md)。

收录时核对上游 README、Skill 目录与许可文件，写明可复用的做法。上游调整 Skill 或安装方式时，同步更新速查表与详细条目。

## 速查表

| 仓库 | 维护方 | 代表 Skills | 适配生态 | 协议 / 类型 |
| --- | --- | --- | --- | --- |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | Google Gemini 团队 | `deep-research`、`gemini-frontend-design` | 通用 CLI、Antigravity、Claude Code、OpenAI Codex、Cursor | Apache 2.0 / 官方 Skill 集合 |

## 收录条目

### google-gemini/demolab

Google Gemini 团队维护的创意、前端与实验性 Agent Skills 仓库，采用 [Agent Skills](https://agentskills.io/) 开放标准。

- [`deep-research`](https://github.com/google-gemini/demolab/tree/main/skills/deep-research) 将复杂主题拆给多个子 Agent 并行研究，各自检索并核验一手来源，最后汇总成带引用的报告。
- [`gemini-frontend-design`](https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design) 指导网站与 Web 应用的设计和构建，覆盖首屏形式、布局、色彩、排版、定制图像、文案与动效。

#### 安装方式

按需选一种方式。使用通用 CLI 安装单个 Skill 时，将 `<name>` 替换为上方的 Skill 名称。

| 工具 | 命令（按执行顺序） |
| --- | --- |
| Vercel skills CLI | `npx skills add google-gemini/demolab --skill <name>` |
| Context7 skills CLI | `npx ctx7 skills install /google-gemini/demolab <name>` |
| Antigravity | `agy plugin install https://github.com/google-gemini/demolab` |
| Claude Code | 先执行 `/plugin marketplace add google-gemini/demolab`，再执行 `/plugin install demolab@demolab` |
| OpenAI Codex | 先执行 `codex plugin marketplace add google-gemini/demolab`，再执行 `codex plugin add demolab@demolab` |
| Cursor | `/add-plugin google-gemini/demolab` |

#### 核心启发

根目录用 `skills/` 集中维护内容，再通过 `.claude-plugin/`、`.codex-plugin/`、`.cursor-plugin/` 与 `plugin.json` 分发，同一套 Skills 可以供多端复用。针对模型在前端审美判断或多源研究上的薄弱环节，可把设计评估标准、来源核验流程写入对应 Skill，让这些指引能独立于 System Prompt 维护和复用。
