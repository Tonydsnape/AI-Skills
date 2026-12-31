# Unity 官方 Agent Plugin Skills

来源：[Unity-Technologies/unity-agent-plugin](https://github.com/Unity-Technologies/unity-agent-plugin)，版本 `0.1.12-beta`（commit `c2eab5c`）。

## 结构：1 个路由 Skill + 38 个参考技能

Unity 官方插件只安装 **1 个 Skill**——[`using-unity`](using-unity/SKILL.md)。它是一张索引，按请求把 Agent 路由到 `references/<name>/` 下的 38 个参考技能。

因此这里没有把 38 个参考项平铺成 38 个 `SKILL.md`：每个参考项是 `references/<name>/<name>.md`，部分带 `references/`、`scripts/`、`SECURITY.md` 等辅助文件。目录保持上游原样，`SKILL.md` 内的相对路径可直接使用。

## 使用方式

将整个 [`using-unity/`](using-unity/) 目录复制到 Agent 的 skills 根目录即可，例如：

```text
<agent-skills-root>/using-unity/SKILL.md
<agent-skills-root>/using-unity/references/...
```

加载后只需调用 `using-unity`，由它决定读哪个参考技能。

## 38 个参考技能

### 项目与工程基础

| Skill | 用途 |
|---|---|
| [`new-unity-project`](using-unity/references/new-unity-project/new-unity-project.md) | 新建 Unity 项目：概念、平台、变现、版本控制与包选择 |
| [`unity-cli`](using-unity/references/unity-cli/unity-cli.md) | 命令行控制 Unity Editor 与项目：安装/许可、构建、测试、改场景、查 API 文档 |
| [`unity-pipeline`](using-unity/references/unity-pipeline/unity-pipeline.md) | 驱动运行中的 Editor/Player：编译、测试、运行 C#、Play Mode、截图 |
| [`unity-package-management`](using-unity/references/unity-package-management/unity-package-management.md) | 从 Editor 外增删升级 UPM 包 |
| [`transform-cli`](using-unity/references/transform-cli/transform-cli.md) | 用 Transform CLI（Pixyz）转换、优化、渲染 CAD/3D 文件 |
| [`manage-cloud-build`](using-unity/references/manage-cloud-build/manage-cloud-build.md) | Unity Build Automation 构建目标，诊断失败或缓慢的云构建 |
| [`generate-editor-search-query`](using-unity/references/generate-editor-search-query/generate-editor-search-query.md) | 生成 Unity Search 查询并定位资产、场景对象、引用 |
| [`project-auditor-fixes`](using-unity/references/project-auditor-fixes/project-auditor-fixes.md) | 运行 Project Auditor 并分批修复报告的问题 |
| [`build-gtk`](using-unity/references/build-gtk/build-gtk.md) | Unity Graph Toolkit（6.6+）图工具、状态机（6.7+）与资产导入器 |

### 渲染与图形

| Skill | 用途 |
|---|---|
| [`migrate-birp-to-urp`](using-unity/references/migrate-birp-to-urp/migrate-birp-to-urp.md) | Built-in → URP 迁移规划、执行与排障 |
| [`urp-postprocessing`](using-unity/references/urp-postprocessing/urp-postprocessing.md) | URP 后处理与 Volume 框架：Bloom、Tonemapping、景深等 |
| [`shader-graph-create-custom-node`](using-unity/references/shader-graph-create-custom-node/shader-graph-create-custom-node.md) | 从 HLSL 反射生成 Shader Graph 自定义节点 |
| [`validate-urp-render-graph-renderer-feature`](using-unity/references/validate-urp-render-graph-renderer-feature/validate-urp-render-graph-renderer-feature.md) | 审查 Unity 6 URP Render Graph 的 ScriptableRendererFeature |
| [`configure-2d-pixel-perfect`](using-unity/references/configure-2d-pixel-perfect/configure-2d-pixel-perfect.md) | PixelPerfectCamera 设置与像素画渲染问题（模糊、抖动、错位） |
| [`optimize-web`](using-unity/references/optimize-web/optimize-web.md) | 优化 WebGL/WebGPU 包体、加载速度与浏览器性能 |

### UI

| Skill | 用途 |
|---|---|
| [`create-ui`](using-unity/references/create-ui/create-ui.md) | 在 UI Toolkit、uGUI、IMGUI 中按项目现有框架创建/修改界面与编辑器窗口 |
| [`optimize-text-mesh-pro`](using-unity/references/optimize-text-mesh-pro/optimize-text-mesh-pro.md) | TextMeshPro 渲染、内存、字体资产、CJK 回退、SDF 质量 |

### 玩法与内容

| Skill | 用途 |
|---|---|
| [`craft-game-floors`](using-unity/references/craft-game-floors/craft-game-floors.md) | 把游戏打磨到可玩：核心循环、美术风格、光照、手感、音效、菜单、存档 |
| [`create-2d-physics`](using-unity/references/create-2d-physics/create-2d-physics.md) | 2D Physics Core 与旧版 2D 物理的创建与修复 |
| [`fix-3d-physics-collisions`](using-unity/references/fix-3d-physics-collisions/fix-3d-physics-collisions.md) | 3D PhysX 碰撞、触发器、射线与 MeshCollider 问题 |
| [`edit-terrain`](using-unity/references/edit-terrain/edit-terrain.md) | 地形高度、图层、树、草、洞与设置 |
| [`create-tile-palette-or-rule-tiles`](using-unity/references/create-tile-palette-or-rule-tiles/create-tile-palette-or-rule-tiles.md) | 从精灵/贴图创建 Tile Palette，或制作按邻居变化的 Rule Tile |
| [`sprite-editor`](using-unity/references/sprite-editor/sprite-editor.md) | 用 Editor 脚本改精灵矩形、名称、边框、轴心、轮廓与切图 |
| [`sprite-segment-3x3grid`](using-unity/references/sprite-segment-3x3grid/sprite-segment-3x3grid.md) | 把精灵按 3x3 网格分段并分析颜色分布 |
| [`manage-sprite-atlas`](using-unity/references/manage-sprite-atlas/manage-sprite-atlas.md) | 预构建管线中的 SpriteAtlas：主/变体图集、打包设置、平台覆盖 |
| [`initialize-ai-navigation`](using-unity/references/initialize-ai-navigation/initialize-ai-navigation.md) | AI Navigation：NavMesh、代理、障碍、链接 |
| [`import-and-optimize-cad-models`](using-unity/references/import-and-optimize-cad-models/import-and-optimize-cad-models.md) | 用 Asset Transformer Toolkit（Pixyz）导入优化 CAD/点云、RuleSet、LOD |
| [`localize-unity-project`](using-unity/references/localize-unity-project/localize-unity-project.md) | Unity Localization：区域、String/Asset Table、CJK 字体 |

### 多人、后端、商业化与数据

| Skill | 用途 |
|---|---|
| [`build-multiplayer-game`](using-unity/references/build-multiplayer-game/build-multiplayer-game.md) | 联机：匹配、Netcode、Network for Entities、同步、延迟/断线排障 |
| [`build-live-game`](using-unity/references/build-live-game/build-live-game.md) | Unity Gaming Services 后端：登录、云存档、Remote Config、成就、通行证、排行榜 |
| [`setup-vivox-voice-chat`](using-unity/references/setup-vivox-voice-chat/setup-vivox-voice-chat.md) | Vivox 语音与文字聊天：频道、静音、私聊 |
| [`implement-in-app-purchases`](using-unity/references/implement-in-app-purchases/implement-in-app-purchases.md) | Unity IAP：订阅、收据验证、D2C 支付与迁移 |
| [`levelplay-unity-integration`](using-unity/references/levelplay-unity-integration/levelplay-unity-integration.md) | LevelPlay 聚合广告：激励/插屏/Banner、隐私设置、排障 |
| [`instrument-game-telemetry`](using-unity/references/instrument-game-telemetry/instrument-game-telemetry.md) | 用 Insights Events 添加埋点：留存、关卡难度、经济平衡 |

### 性能、音频、XR

| Skill | 用途 |
|---|---|
| [`analyze-profiler-captures`](using-unity/references/analyze-profiler-captures/analyze-profiler-captures.md) | 从 Profiler 抓取定位卡顿帧、GC 峰值与 CPU/GPU 热点代码 |
| [`optimize-audio`](using-unity/references/optimize-audio/optimize-audio.md) | 音频内存、CPU、导入设置、Load Type、采样率、编码与 3D 单声道 |
| [`route-audio-to-mixer-groups`](using-unity/references/route-audio-to-mixer-groups/route-audio-to-mixer-groups.md) | 把 Audio Source 归类路由到现有 Audio Mixer Group |
| [`create-xr`](using-unity/references/create-xr/create-xr.md) | XR 项目配置：OpenXR、Quest 图形、XR Rig |

## 许可

Unity Companion License（版权归 Unity Technologies）。见 [`LICENSE.md`](LICENSE.md) 与 [`SOURCE.md`](SOURCE.md)。
