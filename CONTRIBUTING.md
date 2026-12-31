# Contributing to VFX Intelligence

A strong contribution helps an agent make a better decision in another game. Reproduction steps, small examples and corrections are all welcome.

## Report a visual problem

Open a [GitHub issue](https://github.com/blagine/vfx-intelligence/issues) and include what you can from the following list.

- The event and what a player needed to understand.
- Art style, camera, engine or renderer, and which agent you used.
- What the agent chose, where it went wrong and what you expected.
- A short clip or a few timestamped frames showing the problem, when you can share them. Keep private project names, credentials and unreleased assets out of public reports.
- The smallest change that helped or a comparison that could settle the question.

For an install issue, include your OS, tool, command and sanitized error. Keep personal paths and access tokens private.

## Propose a change

1. Find the narrowest place for the change under [the skill](skills/vfx-intelligence/SKILL.md). Keep common decisions in `SKILL.md`, workflows in `procedures/`, technical notes in `references/` and concrete cases in `examples/`.
2. Say when the recommendation helps. Include a case where a different decision makes sense. For example, a pixel-art impact may need a single held drawing while a close camera on a metal press may need continuous deformation.
3. Keep engine-specific implementation advice separate from visual judgment. Link original sources and identify what you observed versus what you inferred.
4. Check that relative links still work after copying just the skill folder to a clean location. Try the changed guidance on a realistic task. In the pull request, say what you inspected and which checks remain open.

If you can share a comparison, keep the camera, trigger and relevant gameplay conditions consistent. Use only material you have permission to publish. Keep heavy footage out of the installable skill.

## Maintainers

From a clean checkout, package the skill with Git. The result has a single top-level folder and excludes the game footage.

```sh
git archive --format=zip --prefix=vfx-intelligence/ -o vfx-intelligence.zip HEAD:skills/vfx-intelligence
```

Extract the archive and confirm that `vfx-intelligence/SKILL.md`, the supporting files and `LICENSE.txt` are present. Keep the release asset name `vfx-intelligence.zip` so the download link continues to work.
