# Source: Unity official Agent Plugin skills

- Upstream repository: https://github.com/Unity-Technologies/unity-agent-plugin
- Plugin name: `unity`
- Version at capture: `0.1.12-beta`
- Commit at capture: `c2eab5cfcc8a55234e43e3d7935742c1e4032710`
- Upstream path: `skills/using-unity`
- Official documentation: https://github.com/Unity-Technologies/unity-agent-plugin#readme
- Captured/archived: 2026-12-31
- Repository path: `skills/unity/using-unity/`
- License: Unity Companion License (Copyright © 2026 Unity Technologies)

## What was copied

The `using-unity` skill directory was copied verbatim: `SKILL.md` plus `references/` (38 reference skills, 390 files in total). Every copied file matches the upstream commit by SHA-256; no upstream file was edited or renamed. The only added file is `using-unity/LICENSE.md`, a copy of the upstream root `LICENSE.md`, so the skill directory remains self-contained when copied to an agent's skills root.

## License note

The Unity Companion License permits reproduction and distribution of the Work in connection with Unity content under a valid Unity license, provided the copyright notice and license accompany substantial portions. The upstream license text is in [`LICENSE.md`](LICENSE.md) and the original statement is preserved. Use of these skills requires a valid Unity license; no Unity trademark rights are granted.

## Not copied

The plugin's agent hooks, rules and client-specific manifests (`.claude-plugin/`, `.codex-plugin/`, `.agents/`, `.antigravity-plugin/`, `com.github.copilot/`, `hooks/`, `rules/`, `plugin.json`) were not copied because they are plugin packaging rather than the skill itself. Install the official plugin if you need those.
