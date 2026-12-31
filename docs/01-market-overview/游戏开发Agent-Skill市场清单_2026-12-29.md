# 游戏开发 Agent Skill 市场清单（截至 2026-12-29）

> **一句话**：游戏开发 Skill 已经有“官方引擎技能 + 全流程工作室 + 垂直工程包 + GPT/Claude 生态”四层供给。真正要选的不是“有没有”，而是**引擎版本、工作流深度、许可证与权限**。

> 配套详细工作簿：[游戏开发Agent-Skill市场清单_2026-12-29.xlsx](游戏开发Agent-Skill市场清单_2026-12-29.xlsx)（11 个工作表：48 个精选条目、83 个头部细目、75 个工作室工作流、25 个自定义 GPT、11 个 ChatGPT/Codex 插件、21 个其他包索引、18 个相邻能力、6 个非 Skill 工具、13 个失效/缺失项、来源清单）。

> 检索日期：2026-12-29（Asia/Shanghai）。Star、安装量与版本会变；下载/安装前请以仓库与官方文档为准。

## 0. 结论先行

1. **最系统的两个开源全能包**：
   - [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)：**82 个 Skill + 1 个 router**，覆盖 12 个引擎组；`skills.sh` 上 **83 个技能、2.7M installs**；GitHub **★18,956**；Apache-2.0。`router` 会根据 `project.godot` / `*.uproject` / 文件结构等自动选技能；v3.0 增加 Game Loop 整游戏构建/试玩/迭代。
   - [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)：**75 个工作流 Skill + 3 个旧别名 + 49 个 Agent + 15 个 Hook + 62 个模板**；GitHub **★44,923**；MIT。它提供的是“工作室流程/角色/GDD/ADR/Story/Sprint/QA/发布”，不是引擎 API 百科。
2. **官方第一方已经入场**：Unity 官方 **38 个技能**（`using-unity` 路由）、Epic 官方 **3 个 Skill**（核心是 `unreal-mcp`）、Phaser 官方 **33 个技能**（Phaser 4.3）、Xbox 官方 CLI 内置 `xbox --skill`。这些都是“版本相关正确性”的强来源，优先于通用大模型记忆。
3. **引擎专项深度惊人**：`game-studio` **106 个 Skill**（Unity 51 / Godot 28 / UE5 17 / 资产 10）；`GodotPrompter` **60 个**；`GDAS` **184 个**（Godot 100 + Bevy 83 + 共享 1）；Roblox 社区的 `r64dl` **286 个**（但非常新、0★、未社区验证）。
4. **GPT 与 Claude 生态不同**：ChatGPT 有“自定义 GPT 商店”和“ChatGPT/Codex 插件目录”；Claude **没有**“GPT Store”，而是 Claude.ai 的统一目录（Skills / Connectors / Plugins）+ Claude Code 插件市场 + Projects。
5. **官方 Anthropic / OpenAI 都没有“游戏开发”专属 Skill**。Anthropic 可复用的是 `frontend-design`、`webapp-testing`、`canvas-design` 等；OpenAI 的旧 `openai/skills` 已标为 deprecated，当前官方示例库是 `openai/plugins`，里面有 `build-web-apps` 等通用能力，但没有游戏专项。游戏专项主力在引擎方与社区。
6. **注意新项目与许可证**：afovea、caoni、r64dl、game-studio、agent-game-design 等只有 0–5★，但内容与工程细节很丰富；`jasonxu610` 的书籍内容仅个人学习；`xaviertorgerson` 未设许可证；r64dl 自述部分示例只做了编译/类型检查。商用/批量安装前务必看许可证、脚本、hooks 与真实权限。

### 0.1 按场景直接选

| 你的情况 | 首选 | 再加 / 替换 | 理由 |
| --- | --- | --- | --- |
| 完全从 0 做游戏 | awesome-gamedev 的 `game-loop` | Claude Code Game Studios | 前者自动选引擎做可玩原型并迭代；后者给项目结构、角色与文档流程。 |
| Unity 6 | Unity 官方 `using-unity` | game-studio 的 `unity-dev` / Unity-Skills / Nice-Wolf | 官方给正确 API；社区包给更深的编辑器自动化、测试与真机构建。 |
| Godot 4 | GodotPrompter 或 gda | awesome-gamedev 的 Godot 16 项 / GDAS / Godogen | GodotPrompter 覆盖 60 个主题；gda 强在无头与运行态验证。 |
| Unreal 5 | Epic 官方 `unreal-mcp` | quodsoler 31 个 UE5.8 C++ 技能 / game-studio 的 `unreal-dev` | 官方操控实时编辑器；社区补 C++ 源码级知识、无头构建与打包。 |
| Three.js / 浏览器游戏 | threejs-game-skills 或 paprika3d | Phaser 官方（如果选 Phaser） | 前者给整游戏构建/QA；后者带 MCP 可读取场景图和逐帧试玩。 |
| Roblox | MSayib 单技能 + nonlooped 17 个 | r64dl 286 个（按需） | 先要稳定的版本化技能；r64dl 用类别或单技能安装。 |
| 游戏设计/数值 | agent-game-design-skills 19 个 | jordan-schnur 6 个 | 有 17 个专家、GDD canon、经济/战斗/关卡数值脚本。 |
| 只用 ChatGPT/Codex | ChatGPT 插件目录的 Unity / Unreal / Design Game Studio / Game Development Studio | Codex 用 pa4uslf 或 Aesma 的工作室模板 | 插件目录是安装即用；自定义 GPT 是聊天，不是可下载 Skill。 |

## 1. 口径：什么算 Skill

| 类型 | 是什么 | 本清单如何处理 |
| --- | --- | --- |
| Agent Skill | 以 `SKILL.md` 为入口、带 YAML frontmatter 的文件夹；Agent 先读简介，任务匹配时再加载正文与 `references/`、`scripts/`、`assets/`。 | 主表主体；数量、名称与链接逐项核对。 |
| Claude Code / Codex 插件 | 可包含 Skills、hooks、MCP 配置、commands、agents 等的包；一个插件可以只是一个 Skill，也可以是 100+ 个。 | 归入“插件/合集”，并注明包含的 Skill 数。 |
| ChatGPT 自定义 GPT | 在 ChatGPT 里配置的角色 + 指令 + 知识文件 + 工具；**没有独立 SKILL.md 可下载**，主要在线使用。 | 按用户要求单列在 05 表；不混进 Skill 总数。 |
| ChatGPT / Codex 插件 | OpenAI 的 plugin 可以包含 Skills、应用集成、MCP；不等同于纯协议 Skill。 | 放在 06 表，标注 skills-only / 应用型 / MCP。 |
| MCP / CLI / 工具 | 给 Agent 提供可调用工具（Unity/Unreal/Blender MCP、gda CLI、game-dev CLI 等）。 | 不当作 Skill；放在 08 表并说明它和 Skill 的分工。 |

**计数说明**：一个“100 技能的库”可能只有 1 个 `SKILL.md` + 99 个 `references/`（如 Unity `using-unity` 的 38 个参考子技能）；本清单优先写“核心 Skill 数 / 代表能力”，不把 Agent、Hook、命令、MCP 工具或普通参考文档算成 Skill。各项目的“Skill”粒度不同，数量只作体量参考。

## 2. 官方第一方

| 名称 | 类型 / 规模 | 简介 | 安装 / 获取 | 热度 |
| --- | --- | --- | --- | --- |
| [Unity Agent Plugin](https://github.com/Unity-Technologies/unity-agent-plugin) | 官方 Agent 插件；using-unity（1 个路由 + 38 个参考子技能） | Unity 官方为 Claude Code、Codex、Grok、Antigravity 提供的游戏开发技能：覆盖 2D/像素完美、UI、物理、动画、URP/Shader Graph、多人、内购、广告、本地化、性能与 Unity CLI。 | /plugin marketplace add Unity-Technologies/unity-agent-plugin；/plugin install unity@unity-agent-plugin；Codex 见官方文档 | ★776；2026-12-19 推送 |
| [Unity Skills（官方独立技能包）](https://github.com/Unity-Technologies/skills) | 官方技能集；38 个（与 Unity Agent Plugin 同批） | Unity 官方 Skills 的独立安装仓库，方便用 npx skills / 其他 Agent 加载；内容与官方插件同源，覆盖相同 38 项能力。 | 见仓库 README（支持 npx skills 生态） | ★1,446；2026-12-19 推送 |
| [Epic Unreal Engine Skills for Claude Code](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | 官方插件；3 个：unreal-mcp、create-toolset、unreal-skill | Epic 官方 Claude Code 插件：用 Unreal 内置 MCP 驱动编辑器（Actor、蓝图、材质、Niagara、Control Rig、Sequencer、StateTree、UMG、GAS、自动化测试），并附带工具集/Skill 创作技能。 | /plugin install unreal-engine-skills-for-claude-code@claude-plugins-official | ★2,280；2026-10-27 推送 |
| [Phaser Agent Skills](https://github.com/phaserjs/skills) | 官方技能集；33 个 | Phaser 官方为 Claude Code、Cursor、Codex 等提供的 Phaser 4 技能：Game Config、Scale Manager、场景、加载器、GameObject、Tween、Arcade/Matter 物理、Tilemap、音频、滤镜、遮罩、灯光、World3D 等。 | npx skills add phaser.io；或 claude plugin marketplace add phaserjs/skills | 官方；GitHub stars 未采集 |
| [XBOX CLI（内置 Agent Skill）](https://github.com/xbox/cli) | 官方 CLI 内置技能；1 个：xbox --skill | Microsoft Xbox 官方 CLI 内置 Agent Skill，教 Agent 使用 CLI 管理游戏、沙盒、测试账号、Playtest、PlayFab 数据与多人服务器，并支持发布流程。 | winget install XBOX.cli；运行 xbox --skill 输出技能文本并写入 AGENTS.md | 官方（技术预览） |
| [Anthropic Skills（官方通用库）](https://github.com/anthropics/skills) | 官方通用技能库（非游戏专项）；19 个；无游戏开发专属 Skill | Claude 官方技能库。游戏开发可复用的有 frontend-design、webapp-testing、canvas-design、algorithmic-art、theme-factory、web-artifacts-builder、skill-creator 等；没有独立的“游戏开发”官方 Skill。 | /plugin marketplace add anthropics/skills；或在 Claude.ai 上传对应 Skill | ★213,000 量级 |
| [OpenAI Plugins / Skills（官方通用库）](https://github.com/openai/plugins) | 官方插件/技能库（非游戏专项）；openai/plugins 为当前官方示例库；openai/skills 已弃用 | OpenAI 官方插件与技能示例，包含 build-web-apps（前端/游戏类 Web 应用构建）、Figma、Notion、部署等；未提供独立的“游戏开发”Skill。 | 在 Codex/ChatGPT 插件市场或按仓库 README 安装 | openai/plugins ★13,000+；openai/skills ★31,000（已弃用） |

- Unity 官方文档说明：插件**只附带 Skill，不使用 MCP Server**；要执行 Unity 编辑器命令需另装 Unity CLI、项目中的 Pipeline 包并让编辑器保持打开。
- Epic 官方插件已进入 `claude-plugins-official`；ChatGPT/Codex 也有 “Unreal Engine Skills for Codex”。需要 UE 的 `ModelContextProtocol` + `AllToolsets`。
- 官方 Anthropic/OpenAI 的通用 Skill 放在第 7.1 节；不要把 `frontend-design`、`webapp-testing` 当作“官方游戏 Skill”。

## 3. 全能型合集与工作室

| 名称 | 类型 / 规模 | 简介 | 安装 / 获取 | 热度 |
| --- | --- | --- | --- | --- |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 社区合集（路由器 + 82 技能）；82 个 + 1 个 router；skills.sh 收录 83 个 | 目前覆盖最系统的开源游戏开发技能库：按引擎、跨引擎学科、游戏品类、工作流分层，router 会读项目指纹自动选 2–3 个技能；v3.0 增加 Game Loop 整游戏构建与试玩迭代。 | npx skills add gamedev-skills/awesome-gamedev-agent-skills -y；Claude Code 也可装 gamedev 插件 | ★18,956；skills.sh 2.7M installs（2026-12-29） |
| [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 工作室模板（Claude Code）；75 个 Skill + 3 个旧别名；49 个 Agent；15 个 Hook；62 个模板 | 把 Claude Code 变成完整游戏工作室：从一句想法生成可玩浏览器原型，再到测试、迭代、成长与发布；支持 minimal/standard/full 严格度、GDD/ADR/Story/Sprint/QA/发布全流程。 | git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game；在仓库根目录启动 Claude Code | ★44,923；Forks 5,992；2026-11-09 推送 |
| [Codex Game Studios](https://github.com/pa4uslf/Codex-Game-Studios) | Codex 衍生版（工作室模板）；72 个 Skill + 49 个 Agent；Codex 适配层 | Donchitos 项目的 Codex 优先 Fork：保留 .claude 为规范源，增加 AGENTS.md、.agentlens/INDEX.md 与 .agents/skills/* 适配器，在 Codex 中按同名 workflow 工作。 | git clone https://github.com/pa4uslf/Codex-Game-Studios.git my-game；在仓库根运行 codex | ★56；2026-09-09 推送 |
| [ChatGPT Game Studios](https://github.com/Aesma/ChatGpt-Game-Studios) | Codex 衍生版（工作室模板）；74 个 Skill + 49 个 Codex subagent | 将 Donchitos 工作室适配为 Codex 原生工作流：.agents/skills 的 $skill 命令、.codex/subagents、hooks、rules 与模板，含 $studio-status、$vertical-slice 等额外工作流。 | git clone https://github.com/Aesma/ChatGpt-Game-Studios.git my-game；在 Codex 中打开并信任 hooks | ★0；新近发布 |
| [afovea/game-dev-skills](https://github.com/afovea/game-dev-skills) | 社区工作室插件合集；47 个 Skill，分两个插件：game-team 29、game-tech 18 | 把游戏工作室拆成 20 个角色、7 步交付流水线、2 个设计方法框架、14 个浏览器渲染/Three.js 参考、4 个 Blender 自动化技能；强调显式调用与证据化交付。 | claude plugin marketplace add afovea/game-dev-skills；claude plugin install game-team@gamedev-skills（浏览器/Blender 再加 game-tech@gamedev-skills） | ★0；2026 年新项目 |
| [HermeticOrmus/claude-code-game-development](https://github.com/HermeticOrmus/claude-code-game-development) | Claude Code 插件市场；88 个插件，其中 23 个游戏插件；总 82 个 Skill、169 个 Agent、91 条命令 | 从 Godot/Unity/Unreal/Web 开发到架构、输入、存档、本地化、Shader、音频、AI、物理、关卡、试玩、性能、资产、多人、变现，另有 67 章游戏开发手册。 | /plugin marketplace add HermeticOrmus/claude-code-game-development；按需 /plugin install godot-development@claude-code-game-development 等 | ★93；2026-12-25 推送 |
| [caoni9087-bit/game-dev-skills](https://github.com/caoni9087-bit/game-dev-skills) | 社区工程技能包；29 个 | 面向独立游戏的“反 AI 糊弄”工程技能：从终极技能、FPS bot AI、寻路、枪感、Roguelike 构筑、音频、镜头、关卡，到物理破坏、PBR、阴影、虚拟纹理、2D 拔刀时序等。 | git clone 后把 skills/* 复制到 .agents/skills/（或对应 Agent 的 skills 目录） | ★1；2026 年新项目 |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 作者型技能库（游戏开发 + 3D/UI）；游戏开发 52 个 + 战斗/技能 7 个；全库还含 3D、UI、动画、插画等 | 设计师/创作者 Meng To 的开源技能库，游戏部分覆盖 Three.js 游戏架构、Boss、地牢、敌人系统、动作战斗、VFX、角色建模/绑定、像素游戏、HUD、手游、性能、QA 与发布。 | 按需把 SKILL.md 作为上下文，或复制到 ~/.claude/skills、~/.agents/skills；README 说明 Codex/Claude/Cursor 均可用 | 作者热门项目；stars 未采集 |
| [Claude Creative Stack](https://github.com/barmoshe/claude-creative-stack) | Claude 创意技能合集；12 个 Skill（含 game、shader、sprite atlas、procgen 等）+ 28 个 starter + 3 个 MCP | 为 Claude Projects 设计的创意参考栈：游戏构建、动画、Shader、调色板、精灵图集、程序化生成、UI、资产与 critique-loop 等，带可直接运行的 HTML/JSX starter 与知识库。 | 克隆后把 CLAUDE.md 粘入 Project 自定义指令、上传 knowledge/；Skill 复制到 ~/.claude/skills | ★3 |
| [davila7/claude-code-templates — game-development](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/creative-design/game-development/SKILL.md) | 通用游戏开发单项 Skill；1 个 Skill + 10 个 reference 指南 | 单个入口覆盖游戏循环/固定时间步、输入映射、帧预算、AI、碰撞、游戏手感，并附 Web/移动/PC主机/VR、2D/3D、设计、多人、美术、音频 10 份参考。 | 复制 cli-tool/components/skills/creative-design/game-development 到 skills 目录，或在模板库中按名称安装 | 大型模板库；stars 未采集 |
| [Game Development Studio Skills](https://github.com/theisegoria/game-development-studio-skills) | ChatGPT/Codex 插件技能包；5 个 Skill：game-development-studio、game-asset-production、game-asset-vendoring、game-visual-debugging、game-performance-optimization | 为 ChatGPT/Codex 提供本地优先的资产生产、包体入库、渲染截图诊断和有界性能优化工作流；由 game-dev CLI 执行，强调审批、证据和可复核指标。 | codex plugin marketplace add theisegoria/game-development-studio-skills --ref v1.4.0；另装 game-dev CLI 1.0.2+ | ★27；已上架 ChatGPT 插件目录 |
| [game-studio（tipoLi5890）](https://github.com/tipoLi5890/game-studio) | Claude/Codex 插件市场（4 个插件）；106 个 Skill：game-assets 10、unity-dev 51、godot-dev 28、unreal-dev 17 | 按引擎拆分的重型工程技能市场：从一句想法、AI 资产/角色绑定/动画，到 Unity/Godot/UE5 的玩法、UI、性能、真机/无头验证与打包；强调“运行代码 + 每步给证据”。 | claude plugin marketplace add tipoLi5890/game-studio；claude plugin install game-assets@game-studio（或 unity-dev / godot-dev / unreal-dev） | ★5；2026-12-03 推送 |
| [HyperSkills](https://github.com/Lynricsy/HyperSkills) | 整合型技能库（游戏部分）；全库 60/62 个；游戏专项 3 个：godot、unity、unreal | 中文作者维护的精编重写技能库：对每个生态给出单一大而完整的技能，带固定上游 commit、来源、references 与 eval 结果；游戏部分覆盖 Godot 4、Unity 6、UE5 玩法 C++/蓝图。 | npx skills@latest add Lynricsy/HyperSkills --skill '*' --agent universal --copy --yes；或只装 godot/unity/unreal | GitHub stars 未采集；活跃维护 |

**选择建议**：
- 需要“自动选引擎、从 0 到可玩” → `awesome-gamedev-agent-skills`。
- 需要“完整工作室组织与文档/角色” → `Claude Code Game Studios`；只跑 Codex 可用 `Codex Game Studios` 或 `ChatGPT Game Studios` 衍生版。
- 需要“按需安装引擎深度包” → `game-studio`（Unity/Godot/UE + 资产）或 `HermeticOrmus`（23 个游戏插件）。
- 需要“单条具体系统/手感/数值” → `caoni9087-bit` 29 个、`threejs-game-skills`、`paprika3d`。
- 这是“风格/参考大仓库” → `MengTo/Skills`、`Claude Creative Stack`、`davila7` 的 `game-development` 单技能。

## 4. 引擎专项

| 名称 | 引擎 / 规模 | 简介 | 安装 / 获取 | 热度 / 备注 |
| --- | --- | --- | --- | --- |
| [GodotPrompter](https://github.com/jame581/GodotPrompter) | Godot 4.3+（覆盖 4.8 增量）；60 个 Skill + 9 个 Agent | Godot 专属技能框架：项目搭建、架构/状态机/事件总线、2D/3D/XR、角色控制、背包、对话、存档、AI 导航、相机、多人、渲染、导出、GDScript/C#、GDExtension、线程与第三方 addon。 | claude plugins marketplace add jame581/skillsmith；claude plugins install godot-prompter@skillsmith；Codex 等见 README | ★1,107；2026-12-26 推送 |
| [Game-Dev-Agentic-Skills（GDAS）](https://github.com/thedivergentai/Game-Dev-Agentic-Skills) | Godot 4.7+、Bevy 0.20+；184 个：Godot 100（1 hub + 99 domain）、Bevy 83、共享 1 | 超大型 Godot/Bevy 知识库：领域技能、架构/防反模式、完整类型玩法蓝图、982 个 GDScript 生产脚本；强调只装一个引擎 hub 或单个 domain，避免上下文风暴。 | npx skills add thedivergentai/Game-Dev-Agentic-Skills/skills/godot-master；或选 bevy-master/单个 domain（README 警告不要 --all） | ★1,120；2026-10-16 推送 |
| [Godogen](https://github.com/htdt/godogen) | Godot 4（C#/GDScript）、Bevy、Babylon.js、three.js、HTML；2 个：engine-guide、asset-gen | 提供引擎选择/陷阱/无头截图与视频，以及图像、精灵、动画、纹理 3D、人形绑定、音效与语音生成；设计哲学是“给 Agent 缺失的积木，不做繁重流程”。 | npx skills add htdt/godogen | ★7,960；2026-11-21 推送 |
| [gda — Godot Automation for AI Agents](https://github.com/aigengame/godot-agent) | Godot 4.6+；1 个 Agent Skill：gda | 用于 Godot 的自动化工具链：无头创建/编辑场景节点脚本、静态校验、导出，以及运行态场景树、输入注入、截图、日志、性能采样；同一能力可走 CLI、Skill 或 MCP。 | uv tool install gda；npx skills add aigengame/godot-agent --skill gda -g | ★65；2026-12-22 推送 |
| [Unity-Skills（Besty0728）](https://github.com/Besty0728/Unity-Skills) | Unity 2022.3+ / Unity 6；71 个 REST Skill（另 39 个顾问模块） | 通过本地 REST Server 让 AI 直接操控 Unity 编辑器：场景、Prefab、材质、ShaderGraph、Timeline、动画、物理、UI、构建、YooAsset、HybridCLR、Netcode、Profiler 等，带权限/审计/回滚。 | npx skills add Besty0728/Unity-Skills；再按 README 在 Unity 安装 UPM 包并启动 Server | ★2,016；2026-12-28 推送 |
| [Unity Claude Skills（Nice-Wolf-Studio）](https://github.com/Nice-Wolf-Studio/unity-claude-skills) | Unity 6.3 LTS（6000.3）；35 个 Skill（约 95 个文件 / 4.4 万行） | 按 Unity 6.3 官方文档整理的 35 个自动调用技能：基础/脚本/图形/动画/UI/2D/多人/XR/DOTS，另含物理查询、生命周期、异步、架构、存档、游戏循环等正确性/设计意图技能。 | git clone 后 claude --plugin-dir ./unity-claude-skills；或在已加入的市场 /plugin install unity | ★41；2026-09-15 推送 |
| [Unreal Engine Skills（quodsoler）](https://github.com/quodsoler/unreal-engine-skills) | Unreal Engine 5.8 C++；31 个 | 围绕 UE 5.8 源码校准的 31 个技能：C++ 基础、Actor/组件、Gameplay Framework、GAS、增强输入、动画、渲染、Niagara、Nanite、网络复制、Iris、World Partition、PCG、UMG/Slate、测试等。 | npx skills add quodsoler/unreal-engine-skills；或复制到 .agents/skills | ★546；2026-09-28 推送 |
| [unreal-5.9-skill](https://github.com/chongdashu/unreal-5.9-skill) | Unreal Engine 5.9 Preview；1 个：unreal-5.9 | 基于 Unreal 内置 MCP 的 UE 5.9 构建发布经验，带 4 个案例；适合在 5.9 上做 MCP 驱动工作流。 | 见仓库 README（复制 skills 目录） | ★35；2026-12-10 推送 |
| [Roblox AI Skills（r64dl）](https://github.com/r64dl/roblox-ai-skills) | Roblox Studio / Luau；286 个 Skill，31 个类别；含 136 种玩法 | 极全面的 Roblox 技能库：基础、数据、安全、UI、世界、物理、角色、战斗、经济/变现、营销、发布、性能、Studio MCP、Rojo，以及 136 种玩法（从 obby 到恐怖、竞速、模拟器）。 | npx skills add r64dl/roblox-ai-skills；Claude Code 可用 roblox-everything@roblox-ai-skills | ★0；2026-12-24 新建 / 12-25 推送 |
| [roblox-dev-skill（MSayib）](https://github.com/MSayib/roblox-dev-skill) | Roblox Studio 0.751 / Luau 0.751；1 个 Skill + guides | 版本化 Roblox 开发技能：严格 Luau、服务端校验、架构、反作弊、Studio 内置 MCP 安全试玩；每版标出适配的 Studio/Luau 版本。 | 见仓库 README（复制技能目录） | ★195；2026-12-24 推送 |
| [roblox-suite（nonlooped）](https://github.com/nonlooped/roblox-suite) | Roblox 原生 Luau；17 个 | 面向 Roblox 工程质量的 17 个技能，覆盖 DataStore、远程事件、UI、音频、GamePass、传送、库存、战斗、经济等，强调避免旧 API 和常见漏洞。 | 见仓库 README（复制 skills） | ★59；2026-12-24 推送 |
| [roblox-dev-skills（ohzw）](https://github.com/ohzw/roblox-dev-skills) | Roblox Studio MCP / Open Cloud；4 个公开（另 2 个内部） | 3D 建模、地图设计、设计咨询与 Open Cloud 方向的小型 Roblox 技能集。 | 见仓库 README | ★38；2026-12-28 推送 |
| [Godot Skills（EL4CTEO）](https://github.com/EL4CTEO/godot-skills) | Godot 4.8；23 个 | 强调精确查询 API、编辑场景、编译和测试验证的 Godot 4.8 技能集；示例在 4.8 编译。 | 见仓库 README | ★111；2026-12-26 推送 |
| [godot-skills / Godot-4.7-Skills](https://github.com/sxdy4591/Godot-4.7-Skills) | Godot 4.7；1 个 Skill + 47 个参考文件（1083 个类） | 把 Godot 4.7 英文官方文档转成 API/子系统参考技能，适合作为 Agent 的版本化查询手册。 | 见仓库 README（复制单技能目录） | ★7；2026-07-13 推送 |
| [godot-skill（haxqer）](https://github.com/haxqer/godot-skill) | Godot 4.7（兼容 4.x）；1 个：godot | 项目检查、编辑、运行、调试与导出的一体化 Godot 单技能。 | 见仓库 README（skill/godot） | ★249；2026-09-23 推送 |
| [Effekseer VFX Skill](https://github.com/kanaworksai-hue/effekseer-vfx-skill) | Effekseer 1.80、Godot 4.7、Unity 6 URP；2 个：effekseer-vfx、vfx-review | 编写/构建 Effekseer 特效并截图评审与回测的专项技能，适合补足通用游戏技能库在粒子/VFX 上的空白。 | 见仓库 README | ★324；2026-12-28 推送 |
| [threejs-game-skills（Majid Manzarpour）](https://github.com/majidmanzarpour/threejs-game-skills) | Three.js + TypeScript + Vite（浏览器）；10 个；含 director 与 QA/release | 端到端 Three.js 游戏技能：导演编排、玩法系统、AAA 图形、UI、调试/性能、QA/发布、3D/图像/音频生成；附带可测试游戏脚手架、种子 RNG、Playwright 模板与视觉评分。 | npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a claude-code -g -y（Codex 换 -a codex） | ★4,100+；2026 年更新 |
| [paprika3d](https://github.com/Keeno-Corp/paprika3d) | Three.js、R3F、WebGL/WebGPU；可导出 Unity/Unreal；41 个 Skill（含 14 种美术风格、6 个程序化资产技能等）+ MCP | 把编码 Agent 变成 Three.js 游戏工作室：参考图/设计文档/角色设定→构建→逐帧输入试玩→读场景图/性能/视觉回归→发布；能读取画布内的对象、加载失败和帧耗时，不只看截图。 | claude plugin marketplace add Keeno-Corp/paprika3d；claude plugin install paprika3d@paprika3d；或 npx skills add Keeno-Corp/paprika3d（仅技能） | ★11；2026 年活跃 |

**引擎选择提醒**：
- **Unity**：官方 `using-unity` 是“正确 API 基线”；`game-studio` 的 `unity-dev` 最工程化（含真机/打包/验证）；`Besty0728/Unity-Skills` 是高风险高回报的编辑器自动化（71 REST Skill，带权限/审计/回滚）；`Nice-Wolf` 是文档型查错。四者可叠，但别重复装同一套 38 技能。
- **Godot**：`GodotPrompter`（60）覆盖广度最好；`gda` 提供 CLI/无头/运行态证据；`GDAS`（184）体量最大但 LGPLv3 + 不要 `--all`；`Godogen` 偏构建/资产；`awesome-gamedev` 的 16 项 Godot 轻量。
- **Unreal**：Epic 官方 `unreal-mcp` 是“操作编辑器”；`quodsoler` 31 个是“源码级 C++ 写法”；`game-studio` 的 `unreal-dev` 是“无头构建/测试/打包”；`unreal-5.9-skill` 是预览版单技能。
- **Roblox**：r64dl 286 个是体量最大但非常新（0★）；MSayib 版本化单技能较稳；nonlooped 17 个是精简工程规范；官方内置 9 个 rbx-* Skills 在 Studio 内，不是独立文件。
- **Web/Three.js**：Phaser 官方 33 个只解决 Phaser；Three.js 游戏全流程用 `threejs-game-skills`（10）或 `paprika3d`（41 + MCP）；独立 3D 知识库 `CloudAI-X/threejs-skills`（18）可做参考。

## 5. 设计、美术、发行与其他垂直包

| 名称 | 类型 / 规模 | 简介 | 安装 / 获取 | 热度 / 备注 |
| --- | --- | --- | --- | --- |
| [agent-game-design-skills](https://github.com/gamesdesigners-source/agent-game-design-skills) | 社区设计工作室技能包；19 个：1 制作人 + 1 设定管理员 + 17 专家 | 把 AI 变成游戏设计工作室：design-maestro 做协调，gdd-owner 守 canon，17 位专家以 Design/Review 双模式处理核心循环、角色、叙事、任务、关卡、遭遇、战斗、经济、成长、UX、无障碍、试玩、范围与商业化。 | ./scripts/install.sh --target ~/.claude/skills；./scripts/init-project.sh /path/to/game 创建 design 目录 | ★0；新项目 |
| [game-design-skills（jordan-schnur）](https://github.com/jordan-schnur/game-design-skills) | 社区设计小套件；6 个：ask-sid、game-bible、game-prototype、game-mechanic-critique、game-playtest、game-release | 为单人开发者设计的设计小组：一个会主动发言的设计搭子、游戏圣经访谈、原型、机制评审、试玩与发布流程。 | git clone 后 make install（Makefile 会 symlink 到 ~/.claude/skills） | ★0 |
| [game-design-skills（jasonxu610）](https://github.com/jasonxu610/game-design-skills) | 社区书籍知识技能库；4 个：100 原理、150 技巧、236 技巧、元宇宙营销 | 把《游戏设计的100个原理》《爆款方法论》《游戏设计的236个技巧》《元宇宙营销》等书拆成结构化技能，覆盖核心设计、机制、角色、关卡、镜头、商业化。 | git clone 后 cp -r game-design-100-principles ~/.claude/skills/ 等 | ★18 |
| [game-dev-skills（xaviertorgerson）](https://github.com/xaviertorgerson/game-dev-skills) | 社区 3 技能小套件；3 个：game-design、web-game-build、game-assets | 从做过的两个 Web 游戏 demo 提炼的三支柱：游戏设计、Three.js 构建与迭代、资产预算/管线；包含可下载的 Claude 上传用 ZIP。 | git clone；在 Claude 中上传 dist/*.zip；或复制 3 个文件夹到 ~/.claude/skills | ★0；首版 |
| [LevelDesignSkill](https://github.com/Scouten2/LevelDesignSkill) | 社区单项技能；1 个：level-design；附 11 个校验器、18 种关卡类型 | 引擎无关的关卡设计流程：简报→节拍→blockout→试玩；强调可验证的空间/流程设计。 | 见仓库 README（复制技能目录） | ★6 |
| [nb3-pixel-craft](https://github.com/cayden970207/nb3-pixel-craft) | 社区像素美术技能包；4 个：角色、宠物、场景、道具/纸娃娃 | 用 CC0 素材与 MIT 代码做像素角色、宠物、场景、道具与纸娃娃的技能，适合补齐 2D 像素游戏资产管线。 | 见仓库 README | ★2,100 |
| [vibe-game-publishing](https://github.com/LumioGames/vibe-game-publishing) | 社区单项技能；1 个：vibe-game-publishing；20 个平台、68 份指南 | 面向小团队/个人开发者的发行技能：Steam、itch.io、Google Play、小游戏等平台入驻、税费、审核与发行清单，声称复盘了 55 次真实被拒。 | 见仓库 README | ★0 |
| [first-1000-players](https://github.com/nguyenbui1105/first-1000-players) | 社区发行/增长技能包；6 个：平台选择、Steam 愿望单、短视频、社区、AI 披露等 | 面向 AI 小游戏的首批 1000 玩家增长技能：选平台、Steam 页面与愿望单、短视频、社区运营与 AI 披露。 | 见仓库 README | ★1 |
| [saschb2b/skills](https://github.com/saschb2b/skills) | 通用技能盘（含游戏）；全盘 27 个；游戏相关 game-design、godot | 通用技能盘中的游戏设计技能（MDA/核心循环/经济/UI）与 Godot 4.x 快照技能，适合已有全盘技能的人补充。 | npx skills add saschb2b/skills（或单独 skill） | ★24 |
| [vesviet/agent-skills（游戏相关部分）](https://github.com/vesviet/agent-skills) | 通用技能盘（含游戏）；全盘 200 个；游戏相关 20+，另有 MMO 8 个 | 通用工程技能盘中的游戏与发行技能，如 headless 构建、SteamPipe、Butler push itch.io；适合做发行自动化补充。 | 见仓库 README（npx skills 或复制） | ★6 |

此外还有 [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills)（18 个 three.js 非游戏专属技能，★5.8k）、[LevelDesignSkill](https://github.com/Scouten2/LevelDesignSkill)（1 个关卡设计）、[nb3-pixel-craft](https://github.com/cayden970207/nb3-pixel-craft)（4 个像素美术技能，★2.1k）、[vibe-game-publishing](https://github.com/LumioGames/vibe-game-publishing)（多平台发行）、[first-1000-players](https://github.com/nguyenbui1105/first-1000-players)（6 个增长技能）等，均见工作簿 `01_精选总表` 与 `04_其他包索引`。

## 6. GPT / Claude 生态

### 6.1 ChatGPT 自定义 GPT（25 个，均为在线使用，无独立下载）

| 名称（点击进入 GPT） | 作者 / 组织 | 简介 | 备注 |
| --- | --- | --- | --- |
| [Unity Copilot](https://chatgpt.com/g/g-cYrdRq4D8-unity-copilot) | Iván González Dávila | Unity 资深助手与项目生成器；强调最新文档、干净代码和可扩展体验。 | 主核 17 个之一 |
| [Godot Copilot](https://chatgpt.com/g/g-82UvoZ9th-godot-copilot) | Iván González Dávila | Godot 资深助手与项目生成器；与 Unity/Unreal Copilot 同作者系列。 | 主核 17 个之一 |
| [Unreal Copilot](https://chatgpt.com/g/g-ePsUdhORE-unreal-copilot) | Iván González Dávila | UE4/UE5 资深助手与项目生成器；强调响应式、可扩展架构。 | 主核 17 个之一 |
| [UnityDevProAI](https://chatgpt.com/g/g-PjCefYy1W-unitydevproai) | Ben Miled Mohamed Yassine（GPT 页显示 community builder） | Unity 3D 游戏开发助手：C# 编码、游戏设计、调试与项目管理。 | 主核 17 个之一 |
| [AI-katsuki Game Studio](https://chatgpt.com/g/g-SmCNfoysI-ai-katsuki-game-studio) | HOANG THI CAM TU（GPT 页显示 community builder） | 游戏设计专家：角色、世界观、设定、关卡/地图设计及代码评审。 | 主核 17 个之一 |
| [Game Dev Assistant](https://chatgpt.com/g/g-WDzVwNxyr-game-dev-assistant) | Vincent Bonnet | 帮助撰写游戏设计文档（GDD），并用 Godot 实现创意。 | 主核 17 个之一 |
| [All-In-One UnrealDevGPT](https://chatgpt.com/g/g-HdZW3oUgA-all-in-one-unrealdevgpt) | dnrtrdata | 分步自动化 UE5 游戏开发：策划、美术方向、编程、调试、打磨与营销。 | 主核 17 个之一 |
| [VerseWithGPT (UEFN Verse Tool)](https://chatgpt.com/g/g-99krnyeWb-versewithgpt-most-powerful-uefn-verse-tool) | VerseWithGPT（创建者同名账号） | 专注 Unreal Engine for Fortnite 的 Verse 脚本：生成、理解、转换与多段代码。 | 主核 17 个之一 |
| [R3G - React Three Games](https://chatgpt.com/g/g-H2oa0rSsM-r3g-react-three-games) | Abraham de Jesus Duno Aguilera | 用 Next.js、Three.js、React Three Fiber 构建 3D 网页游戏；源自 WebPOV 开源项目。 | 主核 17 个之一 |
| [Game Builder AI](https://chatgpt.com/g/g-Nd8T0aWmn-game-builder-ai) | Benjamin | 按描述生成可在网页运行的 HTML/JavaScript 小游戏，并支持对话式修改。 | 主核 17 个之一 |
| [Game Mechanics Simulator](https://chatgpt.com/g/g-JYGfm8ByL-game-mechanics-simulator) | Alexander Hislop | 模拟、分析并迭代游戏机制，聚焦平衡、参与度和玩家体验。 | 主核 17 个之一 |
| [RogueDesignGPT](https://chatgpt.com/g/g-Sl4fNRs2c-roguedesigngpt) | CAIO SALGUEIRO JAHARA | 用 MDA 框架生成 Roguelike 俯视角玩法设计，强调机制/动态/美学平衡。 | 主核 17 个之一 |
| [AGENTE - UnityLevelPro 🚀](https://chatgpt.com/g/g-6789132637588191917896f6505ae47f-agente-unitylevelpro) | afprado | Unity 2D 平台关卡设计助手：Tilemap、Cinemachine、Collider 与难度节奏。 | 主核 17 个之一 |
| [GameDev Buddy](https://chatgpt.com/g/g-JtSnwYy1k-gamedev-buddy) | Paweł Szpyt | 跨引擎开发助手，记忆上下文，给优化代码与实现建议。 | 主核 17 个之一 |
| [Godot Guru](https://chatgpt.com/g/g-k4Gbb9U9K-godot-guru) | Patrick John Nercessian | 解答 Godot 4 与 GDScript 问题，强调信息时效性。 | 主核 17 个之一 |
| [Python GameMaker](https://chatgpt.com/g/g-aX9LyzpkO-python-gamemaker) | INFY Maciej Skrzypczak | 面向初学者的 Pygame / Python 游戏开发导师。 | 主核 17 个之一 |
| [Narrative Weaver](https://chatgpt.com/g/g-Zn1AxSKAA-narrative-weaver) | Eli White | 为游戏、模拟与写作生成自适应、动态的叙事。 | 主核 17 个之一；偏叙事设计 |
| [Unity.Core 1.5](https://chatgpt.com/g/g-67343eff5d508190a9ecb4c28cc9be8d-unity-core-1-5) | community builder | Unity 开发与 3D 管线助手：编码、音频、Blender/Maya/Visual Studio/Pro Tools/Photoshop 资产工作流。 | 补充检索 |
| [Game Dev GPT](https://chatgpt.com/g/g-sZtIJwPQy-game-dev-gpt) | community builder | 游戏开发助手：设计、美术与编码。 | 补充检索 |
| [Unreal Developer Assistant](https://chatgpt.com/g/g-l4PncYWqz-unreal-developer-assistant) | community builder | UE 专家：C++ / Blueprint 调试、实现与特性教程。 | 补充检索 |
| [Game Designer for Creatives](https://chatgpt.com/g/g-3Ez4fXIQ6-game-designer-for-creatives) | 未核实 | 分析静态截图并提取游戏设计原则，偏创意设计。 | 补充检索 |
| [Virtual World & Game Space Design Consultant](https://chatgpt.com/g/g-6G5AK2knj-virtual-world-game-space-design-consultant) | community builder | Roblox 虚拟世界与游戏空间设计顾问：布局与主题。 | 补充检索；偏 Roblox 关卡/空间 |
| [Godot AI Guard Toolkit GPT](https://chatgpt.com/g/g-6a3e61acbe7c8191b2936c70a3a65b1a-godot-ai-guard-toolkit-gpt) | 송봉규 | 审查 Godot 代码与报告，讲解 copy-first 保护式工作流、运行态证据、回滚与安全下一步。 | 补充检索 |
| [Blender Scene Planner & Python Script Helper](https://chatgpt.com/g/g-6828b774ee3481919a712cd943e232e1-blender-scene-planner-python-script-helper) | bitepdf.com | 规划 Blender 动画循环场景、材质、灯光、相机路径，并给 Python/MCP 指导（不直接渲染）。 | 补充检索；偏资产/动画 |
| [The Throwing Rock](https://chatgpt.com/g/g-XK3obNo0E-the-throwing-rock) | community builder | 面向 Roblox/Lua 的游戏制作助手与知识讲解。 | 补充检索；偏 Roblox/Lua |

> 自定义 GPT 在 ChatGPT 里运行，没有 SKILL.md 文件夹/ZIP 可下载；本表按用户“GPT 相关也找出来”的要求列出。部分作者页显示 community builder，已用第三方索引交叉核对并注明。

### 6.2 ChatGPT / Codex 插件目录（游戏开发相关 11 个）

| 名称（点击进入插件） | 类型 | 开发者 | 简介 | 备注 |
| --- | --- | --- | --- | --- |
| [Mindblown](https://chatgpt.com/plugins/plugin_asdk_app_6abdd4b296848191abccebce3f774ee2) | ChatGPT App / Codex 插件（应用型，含 MCP） | Snark AI, Inc. | 从想法、参考、截图或现有游戏出发，在 ChatGPT/Codex 中对话制作、试玩、发布并迭代浏览器游戏；非 skills-only。 | 不是 SKILL.md；有托管服务 |
| [Unity](https://chatgpt.com/plugins/plugins_6aa1c02597c081918e358d72f65bd772) | Codex 插件（官方 skills） | Unity Technologies | Unity 官方工程技能：玩法、UI、多人、变现、性能等；与 Unity Agent Plugin 同源。 | 官方；v0.1.10-beta |
| [Unreal Engine Skills for Codex](https://chatgpt.com/plugins/plugins_6ab352f120588191913d69c67f1e8995) | Codex 插件（skills + MCP） | Epic Games | 连接运行中的 UE Editor，检查关卡/资产、编辑蓝图与材质，并编写 Unreal Agent Skills。 | 官方；需 ModelContextProtocol 及对应 toolset |
| [Design Game Studio](https://chatgpt.com/plugins/plugins_6aea3d430b4c8191a4423700cf3bc0fa) | Codex skills-only 插件 | Tekris Labs | 33 个技能：策划、选引擎、实现、试玩、优化并发布 2D/3D/浏览器/叙事/移动游戏；支持 Phaser、Godot、Ren'Py 等。 | 不提供托管云/预览；产品页 https://tekrislabs.com/products/design-game-studio |
| [Game Development Studio](https://chatgpt.com/plugins/plugins_6a9137aee48c8191a56f6c5bda0e47f3) | Codex 插件（5 个 SKILL.md） | theisegoria / Benjamin Michael Haire | 游戏资产生产、包管理、渲染诊断与性能优化；本地执行依赖 game-dev CLI。 | skills-only；另装 CLI 1.0.2+ |
| [Unity Essentials](https://chatgpt.com/plugins/plugins_6a5bb1f60cec8191ad25c3c57abba544) | Codex 插件（技能型） | Jesús David Angarita | 检查 Unity 项目、接 MCP、实现功能、查错与构建检查。 | 非 Unity 官方；v0.1.3 |
| [Scratch Helper by CreatiCode](https://chatgpt.com/plugins/plugin_asdk_app_6ad95301df6081919b22f5e2a2843f73) | ChatGPT App | CreatiCode | 通过真实积木图片与可运行项目学习 Scratch、制作游戏与动画、修复代码。 | 学习/教育向，不是专业 Skill |
| [Yarkade](https://chatgpt.com/plugins/plugin_asdk_app_6b07252e0cac819191ba749af47bc7b6) | ChatGPT App | 未核实 | 把任何主题变成可玩浏览器游戏；可在聊天中全屏游玩。 | 应用型，非 SKILL.md |
| [Meshy / Meshy 3D](https://chatgpt.com/plugins/plugins_6a744fc2d0c08191ba89ff29dbd2f8c9) | ChatGPT/Codex 插件（3D 资产生成） | Meshy LLC | 文本/照片/草图生成游戏 3D 资产、PBR 纹理、几何优化、人形绑定与动画。 | 资产管线相邻能力 |
| [Tripo 3D](https://chatgpt.com/plugins/plugins_6a9055d25738819198aeedb74e8360f7) | ChatGPT App / 插件（3D 资产生成） | VAST | 文本/图像生成高质量 3D 模型，含贴图、分割、绑定与动画；面向游戏/应用。 | 资产管线相邻能力 |
| [Build 3D Game Rooms](https://chatgpt.com/plugins/plugins_6a9b2be86be881918c6773ae0d2c68aa) | Codex 插件 | 未核实 | 用 Blender 搭建 3D 游戏房间：图生 3D（Meshy 5）、场景合成、审计与导出。 | 偏 Blender 关卡/场景资产 |

> ChatGPT 插件目录中，`Unity`、`Unreal Engine Skills for Codex`、`Design Game Studio`、`Game Development Studio` 是直接可用的游戏开发插件；`Mindblown`、`Meshy`、`Tripo` 偏应用/资产；`Unity Essentials` 是非官方社区插件。

### 6.3 Claude 生态入口

- [Claude.ai Skills（官方帮助）](https://support.claude.com/en/articles/12512180-use-skills-in-claude)：用户可在 Claude 中启用/上传 ZIP 形式的 Skill；官方说明需要开启代码执行/文件创建。没有公开的“Claude GPT Store”。
- [Claude 统一目录：Skills / Connectors / Plugins](https://support.claude.com/en/articles/14328846-browse-skills-connectors-and-plugins-in-one-directory)：Claude 将 Skills、连接器与插件放在统一目录中发现/管理；这是 Claude 的“商店”形态，而不是自定义 GPT 商店。
- [Claude Code 官方插件市场](https://claude.com/plugins)：官方 marketplace `claude-plugins-official` 提供 Unity、Unreal、Phaser 等第一方/社区插件；用 `/plugin` 浏览安装。
- [Claude Code 插件文档](https://code.claude.com/docs/en/discover-plugins)：插件可以打包 Skills、hooks、MCP 等；游戏技能可借插件分发。
- [Claude Projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)：项目知识库（GDD、代码、设定）对项目内聊天生效；本身不是插件/Skill 商店。
- [Agent Skills 开放规范](https://agentskills.io)：SKILL.md 的格式与渐进式披露约定；Unity/Epic/Phaser 与社区技能均按此组织。
- [skills.sh](https://www.skills.sh/gamedev-skills/awesome-gamedev-agent-skills)：面向多 Agent 的 Skill 注册/排行榜；awesome-gamedev-agent-skills 收录 83 个技能、2.7M installs（2026-12-29）。
- [officialskills.sh / VoltAgent Agent Skills Directory](https://officialskills.sh/)：聚合官方与社区 Agent Skills（约 1,800+），可按来源检索，但不是游戏专库。
- [OpenAI Codex 插件规范](https://developers.openai.com/codex/plugins/build)：OpenAI 将 plugin 定义为可包含 Skills、应用集成、MCP 的包；ChatGPT 插件目录中的条目不等同于纯 SKILL.md。

**结论**：Claude 的“商店”是 Claude.ai 的统一目录 + Claude Code 插件市场；技能可来自官方 Anthropic、引擎方（Unity/Epic/Phaser）、社区（awesome-gamedev、Game Studios、afovea、Hermetic、GodotPrompter、game-studio 等）。

## 7. 相邻能力与非 Skill

### 7.1 官方/通用 Skill（不是游戏专项，但常用于游戏管线）

| 名称 | 类型 | 用途 | 备注 |
| --- | --- | --- | --- |
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Anthropic 官方通用 Skill | 提升前端/UI 视觉与交互设计，避免“AI 感”的模板化页面；可用于游戏菜单、HUD、Web 前端。 | 非游戏专属 |
| [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) | Anthropic 官方通用 Skill | 用 Playwright 在本地测试 Web 应用、截图、排查 UI 与交互；可用于浏览器游戏测试。 | 非游戏专属 |
| [algorithmic-art](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) | Anthropic 官方通用 Skill | 用 p5.js 与种子随机生成流场、粒子等生成艺术。 | 可做背景/概念/特效 |
| [canvas-design](https://github.com/anthropics/skills/tree/main/skills/canvas-design) | Anthropic 官方通用 Skill | 以设计哲学生成 PNG/PDF 视觉作品，适合概念图、UI 情绪板。 | 非游戏专属 |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) | Anthropic 官方通用 Skill | 快速构建复杂 React/Tailwind/shadcn HTML artifact，可用于游戏原型或工具面板。 | 非游戏专属 |
| [theme-factory](https://github.com/anthropics/skills/tree/main/skills/theme-factory) | Anthropic 官方通用 Skill | 给 artifact 套用/生成专业主题与统一视觉风格。 | 非游戏专属 |
| [mcp-builder](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) | Anthropic 官方通用 Skill | 构建连接外部 API/服务的高质量 MCP server；若要把引擎或资产服务接给 Agent，可用它。 | 非游戏专属 |
| [openai/plugins — build-web-apps](https://github.com/openai/plugins/tree/main/plugins/build-web-apps) | OpenAI 官方插件示例 | OpenAI 当前官方插件库中的 Web 应用构建示例，包含 games 场景与 Image Gen 等前端构建能力；不是专门的游戏技能。 | 非游戏专属 |
| [imagegen](https://github.com/openai/skills/tree/main/skills/.system/imagegen) | OpenAI 旧官方技能（openai/skills） | 用 OpenAI Image API 生成/编辑项目图像；资产概念图、UI 图标等。 | 旧库已弃用；先看 openai/plugins |
| [playwright](https://github.com/openai/skills/tree/main/skills/.curated/playwright) | OpenAI 旧官方技能（openai/skills） | 真实浏览器交互自动化：导航、表单、抓取；可做 Web 游戏冒烟测试。 | 旧库已弃用 |
| [playwright-interactive](https://github.com/openai/skills/tree/main/skills/.curated/playwright-interactive) | OpenAI 旧官方技能（openai/skills） | 持久化浏览器/Electron 交互与 UI 调试（js_repl）。 | 旧库已弃用 |
| [screenshot](https://github.com/openai/skills/tree/main/skills/.curated/screenshot) | OpenAI 旧官方技能（openai/skills） | 跨 OS 截取桌面、应用窗口或像素区域。 | 旧库已弃用 |
| [speech](https://github.com/openai/skills/tree/main/skills/.curated/speech) | OpenAI 旧官方技能（openai/skills） | 用 OpenAI API 生成配音/语音音频，可做旁白与对白原型。 | 旧库已弃用 |
| [transcribe](https://github.com/openai/skills/tree/main/skills/.curated/transcribe) | OpenAI 旧官方技能（openai/skills） | 音频转写，可选说话人分离；可用于音频素材/对白整理。 | 旧库已弃用 |
| [fal-3d](https://officialskills.sh/fal-ai-community/skills/fal-3d) | fal.ai 官方技能（社区目录收录） | 文本/图像生成 3D 模型，游戏资产管线可用。 | 非游戏专属 |
| [fal-audio](https://officialskills.sh/fal-ai-community/skills/fal-audio) | fal.ai 官方技能（社区目录收录） | fal.ai 音频模型：TTS 与语音转文本。 | 非游戏专属 |
| [fal-generate](https://officialskills.sh/fal-ai-community/skills/fal-generate) | fal.ai 官方技能（社区目录收录） | 用 fal.ai 模型生成图像/视频。 | 非游戏专属 |
| [fal-image-edit](https://officialskills.sh/fal-ai-community/skills/fal-image-edit) | fal.ai 官方技能（社区目录收录） | AI 图像编辑：风格迁移与物体移除。 | 非游戏专属 |

### 7.2 MCP / CLI：不是 Skill，别混为一谈

| 工具 / 项目 | 类型 | 说明 | 边界 |
| --- | --- | --- | --- |
| [Unity MCP / Unity CLI](https://github.com/CoplayDev/unity-mcp) | 官方/社区工具，不是 SKILL.md | Unity 官方插件主要用 Unity CLI 操作编辑器；另有 Unity MCP（社区 CoplayDev/unity-mcp 及官方 `unity mcp configure`）作为工具协议。 | Skill 教 Agent 何时/如何用，MCP 提供实时工具接口 |
| [Unreal MCP（UE 5.9 内置）](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor) | 引擎内置 MCP Server | Unreal Editor 内置 ModelContextProtocol 插件，提供 30+ toolsets；Epic 的 Claude/Codex 插件通过 skills + MCP 使用。 | 不是独立 Skill；是工具层 |
| [Roblox Studio MCP + 内置 Skills](https://github.com/Roblox/creator-docs/blob/master/content/en-us/assistant/skills.md) | 官方产品能力 | Roblox Studio 内置 MCP 与 Assistant 的 9 个 rbx-* 技能（debug/docs/perf/unit-test 等）；这些不是 SKILL.md 文件，但官方产品内可作为技能使用。 | 官方内置；不可直接当 ZIP 上传 |
| [Blender MCP](https://github.com/ahujasid/blender-mcp) | 社区 MCP（非 Skill） | 让 Agent 通过 MCP 控制 Blender 建模/材质/渲染；常用于游戏资产管线。 | 工具层；可与 Blender Skill 搭配 |
| [Unity MCP（CoplayDev）](https://github.com/CoplayDev/unity-mcp) | 社区 MCP（非 Skill） | 连接 Unity Editor 的 MCP 工具集；Unity-Skills 等项目以其为概念基础。 | 与 Besty0728 Unity-Skills 不是同一个项目 |
| [Game Development Studio CLI（game-dev）](https://github.com/theisegoria/game-development-studio) | 本地 CLI（Skill 的执行后端） | theisegoria 的 5 个 Skill 只给工作流；实际资产、渲染和性能命令由单独安装的 game-dev CLI 执行。 | Skill 与执行器分层 |

简化理解：**MCP/CLI 是“手”和“工具”，Skill 是“操作手册与判断标准”**。很多强组合是 Skill + MCP/CLI 一起用，例如 `gda` Skill + gda CLI、Epic `unreal-mcp` Skill + Unreal MCP、paprika3d 41 个 Skill + Three.js MCP；单独复制 Skill 往往不能执行本地动作。

## 8. 已失效、旧版本与未找到

| 事项 | 状态 | 说明 | 可核实链接 |
| --- | --- | --- | --- |
| blackplume233/game-developers-skills | 已下架/失效 | GitHub 仓库与 API 均返回 404；skills.sh 仍保留 19 个技能、26 installs 的旧索引。当前不可安装。 | [链接](https://www.skills.sh/blackplume233/game-developers-skills) |
| yhyu13/threejs-game-skills | 旧 fork（已由上游取代） | Majid Manzarpour threejs-game-skills 的 fork，0★；请使用上游 majidmanzarpour/threejs-game-skills。 | [链接](https://github.com/yhyu13/threejs-game-skills) |
| colin3dmax/godogen | 旧 fork（已由上游取代） | htdt/godogen 的 fork，0★，最后推送 2026-04-05；请使用上游。 | [链接](https://github.com/colin3dmax/godogen) |
| Dojaann/roblox-dev-skill | 已失效/无法核实 | GitHub API 404，原作者公开仓库列表已无此仓库；搜索仍能搜到缓存页。活跃同名项目为 MSayib/roblox-dev-skill。 | [链接](https://github.com/Dojaann/roblox-dev-skill) |
| li5414/roblox-dev-skill | 已失效/无法核实 | GitHub API 404。 | [链接](https://github.com/li5414/roblox-dev-skill) |
| dhruvjainin/absolute — game-audio | 历史引用失效 | main 路径 404；当前 README 仅保留 13 个通用开发技能，游戏技能已移除。 | [链接](https://github.com/dhruvjainin/absolute) |
| OpenAI 官方“游戏开发”Skill | 未找到 | 已核对 openai/skills 与 openai/plugins：没有游戏开发专属 SKILL.md；openai/skills 已弃用并指向 openai/plugins。官方能力主要是通用构建/图像/语音/浏览器测试。 | [链接](https://github.com/openai/plugins) |
| Anthropic 官方“游戏开发”Skill | 未找到 | 已核对 anthropics/skills 目录：19 个技能中没有 game-development；可复用 frontend-design、webapp-testing 等。 | [链接](https://github.com/anthropics/skills) |
| Claude 的“GPT Store” | 不存在 | Claude 没有自定义 GPT 商店；官方形态是 Claude.ai 统一目录（Skills/Connectors/Plugins）、Claude Code 插件市场和 Projects。 | [链接](https://support.claude.com/en/articles/14328846-browse-skills-connectors-and-plugins-in-one-directory) |
| Godot 基金会第一方 Agent Skill | 本次未找到 | 未检索到 Godot Foundation 官方公开的 SKILL.md/插件；可用 GodotPrompter、gda、GDAS、Godogen 等社区项目。 | [链接](https://github.com/jame581/GodotPrompter) |
| Roblox 官方独立 SKILL.md 仓库 | 本次未找到 | 官方是 Studio Assistant 内置 rbx-* 技能 + Studio MCP；完整 SKILL.md 风格技能主要来自 r64dl、MSayib、nonlooped 等社区项目。 | [链接](https://github.com/Roblox/creator-docs/blob/master/content/en-us/assistant/skills.md) |
| PlayStation / Nintendo 官方 Agent Skill | 本次未找到 | 仅有 Xbox 官方 CLI 内置 Skill；未发现 Sony/PlayStation 或 Nintendo 的公开官方 Agent Skill。 | [链接](https://github.com/xbox/cli) |
| syntax-syndicate/awesome-gamedev-agent-skills | 旧衍生版 | 旧版 66 个技能 + router，已被 gamedev-skills 主仓库的 82 个技能 + router 取代。建议使用主仓库。 | [链接](https://github.com/syntax-syndicate/awesome-gamedev-agent-skills) |

**特别说明**：
- `blackplume233/game-developers-skills` 的 GitHub 仓库与 API 都是 404；`skills.sh` 仍保留其旧索引（19 个技能/26 installs），不要安装。
- Anthropic 与 OpenAI 官方都没有“游戏开发”专属 Skill；如果看到“官方 GPT 游戏技能”，先确认它指 OpenAI 官方仓库、ChatGPT 插件目录条目，还是第三方自定义 GPT。
- Roblox 官方有 Studio Assistant 内置的 9 个 `rbx-*` 技能与 Studio MCP，但这不是可上传的 `.claude/skills`/ZIP 文件；本清单把它标在“非 Skill/官方内置”。

## 9. 安装与使用路线（可直接复制）

```bash
# 1) 最系统全能包
npx skills add gamedev-skills/awesome-gamedev-agent-skills -y
claude plugin install gamedev --marketplace gamedev-skills/awesome-gamedev-agent-skills

# 2) Claude 全流程工作室（clone 后作为模板）
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game

# 3) Unity 官方
/plugin marketplace add Unity-Technologies/unity-agent-plugin
/plugin install unity@unity-agent-plugin
codex plugin marketplace add Unity-Technologies/unity-agent-plugin
codex plugin add unity@unity-agent-plugin

# 4) Unreal 官方
/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official

# 5) Phaser 官方
npx skills add phaser.io
claude plugin marketplace add phaserjs/skills
claude plugin install phaser@phaserjs

# 6) 按引擎/资产拆分的 game-studio
claude plugin marketplace add tipoLi5890/game-studio
claude plugin install game-assets@game-studio
claude plugin install unity-dev@game-studio
claude plugin install godot-dev@game-studio
claude plugin install unreal-dev@game-studio

# 7) GodotPrompter
claude plugins marketplace add jame581/skillsmith
claude plugins install godot-prompter@skillsmith

# 8) Three.js 全流程
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a claude-code -g -y

# 9) 设计工作室
git clone https://github.com/gamesdesigners-source/agent-game-design-skills.git
./agent-game-design-skills/scripts/install.sh --target ~/.claude/skills
```

> 命令来自各仓库 README；`claude plugins ...` 是部分 README 的写法，当前 CLI 可能接受 `claude plugin` 单数。Windows 下 hooks 需要 Git Bash；使用前读脚本。

## 10. 热门单项（market signal）

技能市场里，`skills.sh` 上 `awesome-gamedev-agent-skills` 的 83 个技能中安装量最高的单项是：

| Skill | 约安装量 | 直接链接 |
| --- | --- | --- |
| game-feel | 46.3K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/game-feel/SKILL.md) |
| game-ui-ux | 45.9K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/game-ui-ux/SKILL.md) |
| level-design | 39.6K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/level-design/SKILL.md) |
| audio-design | 39.1K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/audio-design/SKILL.md) |
| create-game-assets | 38.7K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/create-game-assets/SKILL.md) |
| performance-optimization | 38.7K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/performance-optimization/SKILL.md) |
| camera-systems | 38.3K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/camera-systems/SKILL.md) |
| save-systems | 38.0K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/save-systems/SKILL.md) |
| game-ai | 38.0K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/game-ai/SKILL.md) |
| input-systems | 37.2K | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/input-systems/SKILL.md) |

> 注意：这是技能安装量，不是项目使用量；下载/安装某引擎的人不一定使用该技能。完整 83 项（含安装量）见工作簿 `02_头部83项细目`。

## 11. 详细细目在 Excel

| 工作表 | 内容 | 行数（含标题） |
|---|---|---|
| 00_导读与结论 | 结论、场景选择、口径、警告 | 34 |
| 01_精选总表 | 48 个主条目 | 51 |
| 02_头部83项细目 | 82 + router，每项中文简介、直接 SKILL.md URL、安装量 | 86 |
| 03_GameStudios_75 | 75 个工作流 Skill + 直接链接 | 78 |
| 04_其他包索引 | 21 个其他包的展开清单/规模对照 | 24 |
| 05_自定义GPT | 25 个自定义 GPT | 28 |
| 06_ChatGPT与Codex插件 | 11 个插件 | 14 |
| 07_Claude生态与渠道 | 9 个 Claude 入口/渠道 | 12 |
| 08_相邻能力与非Skill | 18 个相邻技能 + 6 个 MCP/CLI | 31 |
| 09_缺失与失效 | 13 个失效/旧版/未找到 | 16 |
| 10_来源与核实 | 方法 + 44 个来源 | 54 |

## 12. 来源与核实边界

- 核实日期：2026-12-29（Asia/Shanghai）。Star/Install 是当时抓取值，会波动。
- 证据来自 GitHub README、SKILL.md、目录树、GitHub API、官方文档、ChatGPT/Claude 帮助页与插件目录、skills.sh 注册表。
- 没有逐个安装/运行全部社区 Skill，也没有对每条声称的“有效”做行为评测；新项目与低星项目的质量需自行验证。
- 完整性边界：公开可访问的 GitHub/ChatGPT/Claude 生态；私有仓库、必须登录才能查看的 Claude Projects/GPT 内容不计入。本清单是“市场扫描”，不是穷举所有 10 万个 agent skill 仓库。

**关键官方来源**：
- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — 82 + router、12 引擎、v3.0
- [skills.sh — gamedev-skills](https://www.skills.sh/gamedev-skills/awesome-gamedev-agent-skills) — 83 个技能、2.7M installs
- [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) — 75 Skill + 49 Agent
- [Unity 官方插件文档](https://docs.unity.com/en-us/ai/unity-plugin/about-unity-plugin) — 官方技能、安装、限制
- [Epic Unreal Skills](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) — unreal-mcp、claude-plugins-official
- [Phaser Agent Skills](https://github.com/phaserjs/skills) — Phaser 4.3 官方技能集
- [Xbox CLI](https://github.com/xbox/cli) — 官方内置 xbox --skill
- [Anthropic Skills](https://github.com/anthropics/skills) — 19 个通用技能，无游戏专项
- [OpenAI Plugins](https://github.com/openai/plugins) — 当前官方插件库；旧 openai/skills 已 deprecated
- [OpenAI Codex 插件规范](https://developers.openai.com/codex/plugins/build) — plugin 定义
- [Claude 统一目录帮助](https://support.claude.com/en/articles/14328846-browse-skills-connectors-and-plugins-in-one-directory) — Skills/Connectors/Plugins 统一目录
- [Claude Projects 帮助](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) — Projects 知识库
- [ChatGPT Plugins — Design Game Studio](https://chatgpt.com/plugins/plugins_6aea3d430b4c8191a4423700cf3bc0fa) — 33 skills；Tekris Labs
- [ChatGPT Plugins — Unity](https://chatgpt.com/plugins/plugins_6aa1c02597c081918e358d72f65bd772) — 官方 Unity
- [ChatGPT Plugins — Unreal](https://chatgpt.com/plugins/plugins_6ab352f120588191913d69c67f1e8995) — 官方 Epic

> 更多来源（44 项）见 [游戏开发Agent-Skill市场清单_2026-12-29.xlsx](游戏开发Agent-Skill市场清单_2026-12-29.xlsx) 的 `10_来源与核实` 工作表。
