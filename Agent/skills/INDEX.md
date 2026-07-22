# skills/INDEX.md — 技能索引

> 本文件是技能系统的导航入口。Agent 应在任务开始时查阅此文件，按需加载匹配的技能。**禁止**一次性加载所有 SKILL.md。

---

## 技能加载协议

```
任务分析 → 匹配触发条件 → 读取对应 SKILL.md → 执行技能工作流
```

- 仅加载当前任务需要的技能。
- 技能执行完毕后，无需保留技能文件内容在上下文中。
- 若任务的多个阶段需要不同技能，逐阶段加载。

---

## 技能目录

| 技能 ID | 名称 | 触发条件 | 文件 |
|---------|------|----------|------|
| `planning` | 项目规划 | 需要制定计划、分解任务、设计架构 | [planning/SKILL.md](./planning/SKILL.md) |
| `research` | 技术调研 | 需要查找资料、评估方案、对比技术 | [research/SKILL.md](./research/SKILL.md) |
| `envSetup` | 环境配置 | 需要检查环境、配置环境、安装依赖、设置变量等 | [envSetup/SKILL.md](./envSetup/SKILL.md) |
| `coding` | 编程实现 | 涉及代码编写、修改、重构 | [coding/SKILL.md](./coding/SKILL.md) |
| `test` | 测试验证 | 涉及环境验证、功能测试、性能测试、调试 | [test/SKILL.md](./test/SKILL.md) |

---

## 技能组合

部分任务需要多个技能配合：

| 任务类型 | 技能组合 | 顺序 |
|----------|----------|------|
| 新功能开发 | planning → research → envSetup → coding → test | 串行 |
| Bug 修复 | research → coding → test | 串行 |
| 代码审查 | coding | 单独 |
| 技术选型 | research → planning | 串行 |
| 架构重构 | planning → research → envSetup → coding → test | 串行 |
| 环境搭建 | envSetup → test | 串行 |
| 问题排查 | test → coding → test | 循环 |

---

## 创建新技能

1. 使用 [templates/skill_template.md](../templates/skill_template.md) 作为模板。
2. 在 `skills/{skill_name}/` 下创建 `SKILL.md`。
3. 在本文件中注册新技能条目。
4. 在 `../INDEX.md` 中更新导航链接。

---

## 技能设计原则

- **单一职责**：每个技能只负责一类任务。
- **触发明确**：触发条件清晰，避免歧义。
- **独立可用**：技能之间不互相依赖。
- **Token 友好**：SKILL.md 保持精简，参考资料放入 RefAndTool/。