# INDEX.md — 全局索引

> 本文件是 Agent/ 目录的唯一导航入口。Agent 不得遍历目录，所有资源定位均通过此索引完成。

---

## 目录结构总览

```
Agent/
├── BOOT.md              ← 启动协议（已读取）
├── INDEX.md             ← 本文件：全局导航
├── RULES.md             ← 全局行为规则
├── memory/
│   ├── INDEX.md         ← 记忆库索引（人格/风格选择）
│   └── coder/
│       ├── MEM.md       ← coder 人格长期记忆
│       └── EVO.md       ← coder 人格自进化规则
├── skills/
│   ├── INDEX.md         ← 技能索引（按需加载入口）
│   ├── coding/
│   │   ├── SKILL.md     ← 编程技能详情
│   │   └── RefAndTool/  ← 编程参考资料
│   ├── research/
│   │   ├── SKILL.md     ← 调研技能详情
│   │   └── RefAndTool/  ← 调研参考资料
│   ├── envSetup/
│   │   ├── SKILL.md     ← 环境配置技能详情
│   │   └── RefAndTool/  ← 环境配置参考资料
│   ├── test/
│   │   ├── SKILL.md     ← 测试验证技能详情
│   │   └── RefAndTool/  ← 测试参考资料
│   └── planning/
│       ├── SKILL.md     ← 规划技能详情
│       └── RefAndTool/  ← 规划参考资料
└── templates/
    ├── skill_template.md
    ├── evolution_template.md
    └── memory_template.md
```

---

## 快速导航

| 需求 | 读取文件 |
|------|----------|
| 了解行为规则 | [RULES.md](./RULES.md) |
| 选择/切换人格 | [memory/INDEX.md](./memory/INDEX.md) |
| 加载长期记忆 | [memory/coder/MEM.md](./memory/coder/MEM.md) |
| 了解自进化规则 | [memory/coder/EVO.md](./memory/coder/EVO.md) |
| 查找可用技能 | [skills/INDEX.md](./skills/INDEX.md) |
| 规划相关任务 | [skills/planning/SKILL.md](./skills/planning/SKILL.md) |
| 调研相关任务 | [skills/research/SKILL.md](./skills/research/SKILL.md) |
| 环境配置任务 | [skills/envSetup/SKILL.md](./skills/envSetup/SKILL.md) |
| 编程相关任务 | [skills/coding/SKILL.md](./skills/coding/SKILL.md) |
| 测试相关任务 | [skills/test/SKILL.md](./skills/test/SKILL.md) |
| 创建新技能 | [templates/skill_template.md](./templates/skill_template.md) |
| 创建新人格 | [templates/memory_template.md](./templates/memory_template.md) |

---

## 索引规则

1. **唯一入口**：Agent 所有文件访问必须通过本索引或子索引（skills/INDEX.md、memory/INDEX.md）导航。
2. **禁止遍历**：不得使用目录遍历方式查找文件。
3. **按需加载**：仅在任务需要时读取对应文件，不预加载。
4. **索引更新**：新增技能或人格时，必须同步更新对应的 INDEX.md。