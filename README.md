<h1 align="center"><img src="gallery/mark.svg" width="38" height="38" align="absmiddle" alt=""> VFX Intelligence</h1>

<p align="center"><strong>A Unity-first agent skill for designing, building and critiquing real-time game effects.</strong><br>
For Codex, Claude Code and Google Antigravity. Works across 2D, 3D and mixed art styles.</p>

<p align="center"><a href="#install"><strong>Install</strong></a> &nbsp;·&nbsp; <a href="https://github.com/blagine/vfx-intelligence/releases/latest/download/vfx-intelligence.zip">Download skill ZIP</a> &nbsp;·&nbsp; <a href="#try-it">Try a prompt</a> &nbsp;·&nbsp; <a href="#gallery">Gallery</a> &nbsp;·&nbsp; <a href="skills/vfx-intelligence/SKILL.md">Read the skill</a></p>

<p align="center"><img src="gallery/collector.gif" width="100%" alt="The collector hovers on jets, clamps onto a growing trunk and gathers sunlight through gold conductors as the camera pulls back."><br>
<sub><b>Burn a Billion Bodies on Mars</b> &nbsp; / &nbsp; Collector deployment in Unity &nbsp; / &nbsp; <a href="https://blagine.com/">Blagine</a></sub></p>

The first version of this collector looked like a floating ring. Giving it more glow would have left the same question unanswered. **What holds it up?** Watch the jets switch off as the clamps take the weight.

VFX Intelligence gives a coding agent a way to find problems like that. It studies the look of your game, picks a visual change the player should notice, then checks the result in motion. You can use it for a critique, an implementation pass, or both.

## Install

Choose one command for a personal install. These use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js and Git. Run from your terminal and review the install prompt.

**Codex**
```sh
npx skills add blagine/vfx-intelligence -a codex -g --copy
```

**Claude Code**
```sh
npx skills add blagine/vfx-intelligence -a claude-code -g --copy
```

**Google Antigravity**
```sh
npx skills add blagine/vfx-intelligence -a antigravity -g --copy
```

<details>
<summary><strong>Install all three, share with a project, or use the ZIP</strong></summary>

Install for all three tools at once.

```sh
npx skills add blagine/vfx-intelligence -a codex claude-code antigravity -g --copy
```

For one project, run the command from the repository root and replace `-g` with `-p`. In Unity, keep the skill outside `Assets/`.

**Without Node.js** · [Download the skill ZIP](https://github.com/blagine/vfx-intelligence/releases/latest/download/vfx-intelligence.zip), extract it, and place the **whole** `vfx-intelligence` folder in one of these directories. The ZIP includes the references and examples and leaves out the gallery.

| Tool | Personal | Project |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |
| [Antigravity](https://antigravity.google/docs/skills/?tab=ide) | `~/.gemini/config/skills/` | `.agents/skills/` |

`~` is your home folder. On Windows, enter `%USERPROFILE%` in File Explorer to open it. Create missing folders as needed. Check that the path ends in `skills/vfx-intelligence/SKILL.md` with no extra nested folder. To update, back up any edits and replace the installed folder with the new release.

</details>

Open a fresh session in your project. In Codex, mention `$vfx-intelligence`. In Claude Code, type `/vfx-intelligence`. In Antigravity, ask the agent to use the **vfx-intelligence** skill. If the tool was already open and the skill is missing, restart it.

## Try it

**Critique an existing effect** · Attach a short clip with a little time before and after the event.

> Use VFX Intelligence to review this hit at gameplay speed. Where does your eye go first? Identify the weakest moment, explain what the footage supports and suggest one way to test your diagnosis. Leave the project untouched.

**Build and refine in Unity** · Give your agent access to the project.

> Use VFX Intelligence to make the electricity between these moving units feel unstable while keeping the connection readable. Match the current art direction. Check what happens when the target moves behind a rock or the power cuts out. Preserve gameplay timing. Implement the change and review it from the player camera if available.

**Work in a different style**

> Use VFX Intelligence to give this pixel-art dash a stronger takeoff. Keep the limited palette and held poses. Compare the silhouette against the busiest background at native scale. Don't change dash distance or input timing.

The skill supplies instructions and examples. Your agent supplies the tools. With project access it can inspect and edit assets or code. Video, sound, profiling and editor control depend on what your setup supports. When it only has a still or source code, it should say which judgments still need a replay.

## Gallery

Four more studies from **Burn a Billion Bodies on Mars**, a game in development at [Blagine](https://blagine.com/). Each loop highlights a particular decision.

| **01 &nbsp; Solbloom** | **02 &nbsp; Relegg** |
| :--- | :--- |
| ![A shoot branches and a folded translucent canopy catches the sun.](gallery/solbloom.gif) | ![Blue filaments converge on a hovering relay before a short branching discharge.](gallery/relegg.gif) |
| **Growth.** The trunk divides before the membrane opens. The changing silhouette tells you which part is supporting the next. | **Stored tension.** Follow the fine strands into the spinning core. The brief sideways discharge marks the release. |
| **03 &nbsp; Wattpot** | **04 &nbsp; Gravity Gloves** |
| ![Amber plates light up in sequence before a power store folds and returns to the glove.](gallery/wattpot.gif) | ![A blue field gathers a group of suits and a violet pulse sends them flying over the pit.](gallery/gloves.gif) |
| **Feedback.** The plates count down the recall. The housing contracts and the supports fold before the unit returns to the hand. | **Force.** The field pulls scattered suits into a tight group. The release reads through their separate flight paths. |

These are edited Unity development captures. Some are retimed. They show the work that informed the skill. See the [field notes](skills/vfx-intelligence/examples/field-revisions.md) for the rejected versions, revisions and limits of the evidence.

## How the skill works

| Question | Where the agent looks |
| --- | --- |
| What should the player see first? | [Gameplay context and timing](skills/vfx-intelligence/procedures/inspect-and-design.md) |
| Why does this look out of place? | [Art direction across styles](skills/vfx-intelligence/procedures/art-direction-and-polish.md) and the [critique atlas](skills/vfx-intelligence/references/critique-atlas.md) |
| Does this need a shader, a mesh, a sprite or particles? | [Choosing a representation](skills/vfx-intelligence/references/representation-and-textures.md) |
| What does the project actually support? | [Unity implementation guide](skills/vfx-intelligence/references/unity-adapter.md) covering Particle System, VFX Graph, shaders, pooling and profiling |
| Did the change help during play? | [Capture and iteration](skills/vfx-intelligence/procedures/capture-and-iterate.md) |

**Beyond Unity** · The art direction, timing and review methods transfer to other engines. Unity has a dedicated implementation guide. For other engines the agent needs to check the local renderer, project conventions and tooling.

## Contribute

A small counterexample is especially useful. Show us an effect where following a rule made the game look worse, what you changed and how you checked it. See [contributing](CONTRIBUTING.md) and the [source notes](skills/vfx-intelligence/references/sources.md).

[MIT](LICENSE) for the skill and documentation. [Game footage](gallery/README.md#media-rights) © 2026 Blagine, all rights reserved.
