# Source notes and limits

These references informed the design of VFX Intelligence. Treat linked material as context for artistic decisions. No external skill is required.

## Agent-skill structure and creative judgment

- **A1 — OpenAI, [Build skills](https://learn.chatgpt.com/docs/build-skills).** Official guidance for local discovery, concise instruction-first skills, explicit inputs/outputs, and optional `agents/openai.yaml`. Product behavior is version-sensitive.
- **A2 — [Agent Skills specification](https://agentskills.io/specification).** Required frontmatter, portable folder structure, progressive disclosure, and shallow references. Structural validity does not establish artistic usefulness.
- **C1 — Anthropic, [frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md).** Brief-specific direction and screenshot critique offer useful process patterns. Do not transfer web-layout preferences into VFX.
- **C2 — Anthropic, [canvas-design](https://github.com/anthropics/skills/blob/main/skills/canvas-design/SKILL.md) and [algorithmic-art](https://github.com/anthropics/skills/blob/main/skills/algorithmic-art/SKILL.md).** Intent before construction and controlled parameter exploration. Their manifesto and style prescriptions are not evidence of universal taste.
- **C3 — Anthropic, [doc-coauthoring](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md).** Fresh-reader checks expose context missing from an artifact. This motivates task-local forward tests, not a claim that text review proves visual quality.
- **C4 — Leonxlnx, [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/main/skills/taste-skill) and [redesign-skill](https://github.com/Leonxlnx/taste-skill/tree/main/skills/redesign-skill).** Contextual direction and audit-before-change are transferable; numerical style dials and particular visual bans remain author preferences.

## Existing VFX skills

- **V1 — Scenario Labs, [Unity VFX](https://github.com/scenario-labs/skills/tree/91caa011e13774a220aba7136309b49964104040/skills/game-engines/unity/scenario-unity-vfx).** Inspected root and relevant critique, procedure, expert, and source passages. Useful evidence-first review and source-aware budgets. Its reported live tests were not rerun here; vendor-specific tooling and universal-sounding craft rules were not imported.
- **V2 — Unity Open MCP, [Particle System](https://github.com/AlexeyPerov/Unity-Open-MCP/blob/60915fc69597d0ddf4b1fa58f81f7b903d08d30c/skills/extensions/particlesystem/SKILL.md) and [VFX Graph](https://github.com/AlexeyPerov/Unity-Open-MCP/blob/60915fc69597d0ddf4b1fa58f81f7b903d08d30c/skills/extensions/vfx/SKILL.md).** Operational inspection and version/capability boundaries. They complement artistic reasoning; they do not replace it.
- **V3 — Omer Metin, [vfx-realtime](https://github.com/omer-metin/skills-for-antigravity/tree/e8dcf4e8737921a10088bd5c9eb65e81f74c051f/skills/vfx-realtime).** Creation/diagnosis/review routing and symptom-to-cause structure. Exact percentages, broad thresholds, and claims that grayscale guarantees all readability are not adopted.
- **V4 — [particle-systems](https://github.com/pluginagentmarketplace/custom-plugin-game-developer/blob/main/skills/particle-systems/SKILL.md).** A recipe-oriented comparison case. Recipes can illustrate a construction, but cannot choose the correct interpretation for a new context.

## Professional practice and perception

- **P1 — Riot Games, [Portfolio and Reel Suggestions](https://www.riotgames.com/en/portfolio-and-reel-suggestions), VFX section.** Gameplay information as the primary read and shape/value/color/timing fundamentals; painterly guidance is explicitly contextual to Riot.
- **P2 — VFX Apprentice, [Artistic Principles](https://www.vfxapprentice.com/blog/five-artistic-principles-gaming-vfx) and [Timing](https://www.vfxapprentice.com/blog/the-soul-of-effects-what-is-timing-in-vfx).** Practitioner teaching on communication, composition, block-ins, and different temporal structures. Expert recommendations, not controlled evidence that every suggested cue improves every game.
- **P3 — Simon Trümpler, [How (not) to create Textures for VFX](https://simonschreibt.de/gat/how-not-to-create-textures-for-vfx/), [author-linked slides](https://docs.google.com/presentation/d/1RL_WPVwTSmXuWmgzg0SGiyw14sXyDl7ZH57Tt1HuwCA/edit).** Inspected relevant slides and diagrams on signal roles and varied asset-creation paths. The generated-image workflow here is a new extension, not a claim made by the 2022 talk.
- **P4 — Illusorisch, [Discharge Strike breakdown](https://realtimevfx.com/t/discharge-strike-vfx-breakdown/10878).** Author describes mesh/UV construction and layer/timing choices; selected full-effect and layer-breakdown GIF frames were inspected. Warm electricity is a useful counterexample to universal white-color rules. Frame sampling is not a controlled gameplay evaluation.
- **P5 — Mitchell, Francke, Eng, [Illustrative Rendering in Team Fortress 2](https://steamcdn-a.akamaihd.net/apps/valve/2007/NPAR07_IllustrativeRenderingInTeamFortress2.pdf), 2007, sections 1, 3–4 and Figure 2.** Stylization and implementation serve an integrated readability goal. Transferring this relational idea to VFX is synthesis; the paper is not a VFX recipe book.
- **P6 — Doerschner et al., [Visual Motion and the Perception of Surface Material](https://www.uni-giessen.de/de/fbz/fb06/psychologie/abt/allgemeine-psychologie/arbeitsgruppen/doerschner/publications/pdf/doerschner2011currbiol), 2011, DOI 10.1016/j.cub.2011.10.036, relevant results.** Controlled shiny/matte stimuli show that motion can change perceived material. This supports caution about still-only judgments, not a universal formula for impacts or player enjoyment.
- **P7 — Riot Games, [VALORANT shaders and gameplay clarity](https://www.riotgames.com/en/news/valorant-shaders-and-gameplay-clarity).** A production account linking style, performance, and game integrity. Its particular rendering policies need not apply elsewhere.
- **T1 — Unity, [VFX Graph performance and optimization, 17.0](https://docs.unity3d.com/Packages/com.unity.visualeffectgraph@17.0/manual/performance-debug-panel.html).** Relevant documentation on bounds, capacity, timing tools, and target-device profiling. Verify installed-version behavior before use.

## Project practice

The [field revisions](../examples/field-revisions.md) draw on creator feedback, staged captures and implementation inspection from the December 2026 BBBM project. The reviewed material included the earlier growth clip, first-person germination, relay discharge and reserve recall. The craft recommendations are conditional. Different cameras, edits and evolving builds prevent a controlled ranking. Media and local project paths are intentionally omitted.

## What remains unproven

The overall framework, diagnostic atlas, degree-of-freedom representation routing, and promotion rules are synthesized design methods. They have not been scientifically validated as a complete model of taste. Text forward tests reveal particular reasoning behavior; actual visual uplift requires matched rendered tasks and appropriate review. Numeric quality scores and blanket craft rules would overstate this evidence.

The original Riot 2017 style-guide PDF and old announcement URLs redirected to homepages during research; related primary teaching was used, but the original PDF and announcement were not claimed as read. The GDC 2017 artistic-principles PDF was access-blocked. Preserve these limits when describing research coverage.
