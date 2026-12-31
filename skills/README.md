# Skills

本目录按功能分类组织 Skill，而不是把 Skill 文件平铺在根目录。

## 目录约定

```text
skills/
  <功能分类>/
    <提供方或子组>/
      <Skill>/
        SKILL.md
```

具体 Skill 目录（例如 `skills/05-resource-release-hotupdate/hybridclr/hybridclr-setup/`）才是可加载的 Skill 目录。不要把整个 `skills/` 直接作为单层 Skill 根目录复制；应按需要复制具体 Skill 目录。

## 当前分类

| 分类 | 目录 | 当前内容 |
|---|---|---|
| 05 · 资源、发版与热更新 | [`05-resource-release-hotupdate/`](05-resource-release-hotupdate/) | HybridCLR 官方 8 个 Skill；见 [`hybridclr/`](05-resource-release-hotupdate/hybridclr/) |

后续新增 Skill 按功能分类放入对应的 `<NN>-<category>/<provider-or-group>/<skill>/` 目录。

## 功能分类编号

编号与《游戏开发 Skill 功能分类清单》的 15 个功能大类一致：

| 编号 | 功能分类 | 当前 |
|---|---|---|
| 01 | 性能与内存（含 GC） | 预留 |
| 02 | 自动化与工程效率 | 预留 |
| 03 | 渲染与画面 | 预留 |
| 04 | 框架与架构 | 预留 |
| 05 | 资源、发版与热更新 | 已收录 HybridCLR |
| 06 | 美术工具与内容管线 | 预留 |
| 07 | 数据中心 | 预留 |
| 08 | 玩法、系统与关卡 | 预留 |
| 09 | 测试、调试与质量 | 预留 |
| 10 | UI / UX 与本地化 | 预留 |
| 11 | 音频、语音与音乐 | 预留 |
| 12 | 游戏设计与叙事 | 预留 |
| 13 | 项目与制作流程 | 预留 |
| 14 | 网络、后端与商业化 | 预留 |
| 15 | 安全、权限与合规 | 预留 |

## 说明

当前 DSH 会话的 `.agents/skills` 中另有通用游戏技能，但其来源/许可证在本次归档时未逐一核实，因此没有复制到本仓库。若需要，可在确认许可后再加入。
