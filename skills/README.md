# Skills

本目录按提供方/子组组织 Skill，不再保留“功能分类”这一层。

## 目录约定

```text
skills/
  <提供方或子组>/
    <Skill>/
      SKILL.md
```

具体 Skill 目录（例如 `skills/hybridclr/hybridclr-setup/`）才是可加载的 Skill 目录。不要把整个 `skills/` 直接作为单层 Skill 根目录复制；应按需要复制具体 Skill 目录。

## 当前收录

| 提供方/子组 | 目录 | 当前内容 |
|---|---|---|
| HybridCLR 官方 | [`hybridclr/`](hybridclr/) | 8 个官方 Skill；见 [`hybridclr/README.md`](hybridclr/README.md) |
| Unity 官方（Agent Plugin） | [`unity/`](unity/) | 1 个路由 Skill `using-unity` + 38 个参考技能；见 [`unity/README.md`](unity/README.md) |

后续新增 Skill 按 `<provider-or-group>/<skill>/` 放入即可。

## 使用注意事项

- 每个具体 Skill 目录（含 `SKILL.md` 及所需文件）才是可加载单元；Unity 的 `using-unity/` 必须整体复制，单独复制 `SKILL.md` 会导致参考文件缺失。
- 各 Skill 的版本、包依赖、权限与操作风险见对应 README：HybridCLR 见 [`hybridclr/README.md`](hybridclr/README.md)，Unity 见 [`unity/README.md`](unity/README.md) 的“使用注意事项”。
- 许可不同：HybridCLR 为 MIT；Unity 官方 Skill 为 Unity Companion License，复制或分发时须保留各自 LICENSE 与来源说明。

## 说明

当前 DSH 会话的 `.agents/skills` 中另有通用游戏技能，但其来源/许可证在本次归档时未逐一核实，因此没有复制到本仓库。若需要，可在确认许可后再加入。
