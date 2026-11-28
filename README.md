# ace-ai-playbook

个人 AI 经验沉淀库：持续收集、打磨和复用 **Skills**、**实战复盘**、**灵感想法** 与 **工作流方法论**。

## 目录结构

```text
ace-ai-playbook/
├── skills/       # 可复用的 Agent Skills（推荐按 <skill-name>/SKILL.md 组织）
├── practices/    # 真实项目的 AI 实践记录、工作流复盘与踩坑总结
├── ideas/        # 灵感火花、实验想法、待验证的假设与原型记录
├── prompts/      # 经过验证的提示词模板、System Prompt 与评估样例
└── references/   # 值得长期留存的工具、文章、框架与生态资料摘录
```

## 沉淀原则

1. **先记录，再提炼**：新想法先放进 `ideas/`，跑通验证后沉淀到 `practices/`，形成稳定可复用能力后抽成 `skills/`。
2. **面向复用**：每篇实践尽量写清「背景问题 → 解决思路 → 关键命令/提示词 → 结果与复盘」。
3. **安全脱敏**：本仓库为公开仓库，提交前务必检查并移除 API Key、Token、内部账号与敏感业务数据。

## 快速约定

- **文件名**：推荐小写 kebab-case（如 `2026-11-28-code-review-workflow.md`），Skill 目录名与 `SKILL.md` 中的 `name` 保持一致。
- **索引维护**：各子目录下均有 `README.md`，可按需补充目录索引，方便日后检索。
