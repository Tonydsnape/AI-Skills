# Skills

本目录是可直接加载的 Skill 根目录：每个子目录包含 `SKILL.md`。

## 当前收录

### HybridCLR 官方 Agent Skills（8 个）

来源：[focus-creative-games/hybridclr_unity](https://github.com/focus-creative-games/hybridclr_unity) 的 `Data~/skills`。

| Skill | 用途 |
|---|---|
| `hybridclr-setup` | 安装/初始化 HybridCLR、选择匹配版本、运行 Installer、处理 git/网络失败 |
| `hybridclr-configure` | 配置 HybridCLR Settings / PlayerSettings / 热更程序集 / link.xml / IL2CPP |
| `hybridclr-hotupdate-assembly` | 划分、编译、加载热更程序集；避免 AOT 引用热更代码 |
| `hybridclr-aot-generic` | AOT 泛型、补充元数据、LoadMetadataForAOTAssembly、MissingMethodException |
| `hybridclr-avoid-code-strip` | 防止 IL2CPP 裁剪 AOT 类型/方法；link.xml / MissingMetadataChecker |
| `hybridclr-monobehaviour` | 在热更代码中使用 MonoBehaviour / ScriptableObject，处理 Script Missing |
| `hybridclr-monopinvokecallback` | 预留 MonoPInvokeCallback / ReversePInvokeWrapper 槽位 |
| `hybridclr-script-language` | HybridCLR 与 Lua/JS/TS/Python 混用（ZLua/ZenTS/xLua/toLua/Puerts） |

上述文件保持上游内容，未做改写。许可证为 MIT，见 [`LICENSE`](LICENSE) 和 [`SOURCE.md`](SOURCE.md)。

## 其他

当前 DSH 会话的 `.agents/skills` 中另有通用游戏技能，但其来源/许可证在本次归档时未逐一核实，因此没有复制到本仓库。若需要，可在确认许可后再加入。
