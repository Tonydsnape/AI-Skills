# AI-Skills

AI Agent Skills 资料库：游戏开发相关的 Skill 功能对应、功能分类与可加载 Skill。

## 目录结构

| 目录 | 用途 |
|---|---|
| [`docs/`](docs/README.md) | 与 Skill 直接相关的功能对应和功能分类文档（Word / Excel） |
| [`skills/`](skills/README.md) | 按提供方/子组分组的 Skill 库（每个具体 Skill 子目录包含 `SKILL.md`） |

## 文档

- 功能对应：2026-12-30，8 个核心包、409 个 Skill、17 个功能域、28 个任务
- 功能优先分类清单：2026-12-31，17 个项目、15 个功能大类、509 条 Skill

详见 [`docs/README.md`](docs/README.md)。

## Skills

`skills/` 按提供方/子组组织，当前已收录：

- **HybridCLR 官方** → `skills/hybridclr/`
  - 8 个 Skill：setup / configure / hotupdate-assembly / aot-generic / avoid-code-strip / monobehaviour / monopinvokecallback / script-language

目录约定是 `skills/<提供方或子组>/<Skill>/SKILL.md`。具体 Skill 目录可复制到 Agent 的 skills 根目录使用。

来源、版本和许可见 [`skills/hybridclr/README.md`](skills/hybridclr/README.md) 与 [`SOURCE.md`](skills/hybridclr/SOURCE.md)。
