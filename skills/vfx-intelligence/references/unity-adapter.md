# Unity adapter: translate decisions without changing the theory

Read only when implementing or inspecting Unity effects. Discover the actual editor, render pipeline, packages, platform, and available CLI/MCP/editor tools. Do not assume a tool name, private graph API, package version, or capability from this file.

## Inspect before selecting a system

Read project instructions, version files, package manifests, relevant prefabs, materials, shaders, and event code. Inspect runtime behavior where available. Reuse existing effect conventions and pooling systems when appropriate. Verify renderer and shader support against the installed version's documentation.

Map the visual obligation to a construction:

| Obligation | Possible Unity expression | Verify |
|---|---|---|
| Dynamic connected structure | LineRenderer, custom ribbon/mesh, particle strip where supported | Endpoints, coordinate space, projected width, joints, taper |
| Modest event-driven fragments or CPU interaction | Particle System or instanced meshes | Event binding, inherited velocity, simulation space, cleanup |
| Dense parallel simulation | VFX Graph when target capability/data flow fits | Platform support, bounds, capacity, culling, public property/event contract |
| Designed silhouette with changing surface | Mesh plus material/shader animation | UV meaning, depth, scale, timing, view dependence |
| Receiver response | Material property change, light, decal or attached geometry | Shared-material scope, surface normal, pipeline support, lifecycle |
| Organic detail | Validated texture/flipbook on a suitable structure | Alpha/data imports, filtering, frame/cell meaning, blend contract |

Avoid hardcoded universal particle counts or a claim that one system is always faster. Screen coverage, overlap, shading, simulation, memory, and concurrent instances all matter.

## Keep gameplay and rendering aligned

Bind trigger, origin, recipient, direction, and state lifetime to existing gameplay truth. Expose only controls that need to vary. Reset seeds, accumulated time, trails, lights, and renderer state appropriately when pooling. Distinguish emission stop from the disappearance of existing particles.

Use world/local/custom space according to attachment and motion. A receiver mark should not drift with the emitter. Detached debris should not be dragged by a moving parent unless intended. Re-evaluate connections when targets move or disappear.

Before editing a shared shader or material, identify affected users. Prefer a scoped change when the task concerns one effect. Inspect supported graph authoring workflows; do not fabricate version-sensitive graph serialization or claim an internal editor API is stable.

## Keep a multi-part effect coherent

- Track a real event through animation, geometry, shader, particles and sound. Where practical, derive each from the same pose, path, contact or phase. Check the clock when a frame skips a marker. Verify a one-shot fires once, cancellation unwinds cleanly and restoring a mature instance skips its birth cues.
- Inspect the rendered pose as well as the simulation transform. Vertex deformation can move a visible socket away from a transform used for a hose or arc. Compare endpoints through the full range of motion, including extreme procedural variants. Check shadow and depth passes against the deformed silhouette.
- For tilting or unfolding hardware, sample the path between valid endpoints. Try short and long throws, uphill and downhill headings, an edge case for footprint size and a return or interruption. Check moving world contact, attachment and clearance separately. A numerical clearance sweep cannot verify the look of contact or its sound.
- Keep broad and close views separate. Validate a real player action with normal camera, post stack, time scale, listener and mix. Use a fixed seed or repeatable trigger for comparisons. Restore temporary overrides. A cinematic pass or isolated fixture is useful diagnostic evidence.

## Validate the rendered result

Enter the relevant gameplay state, trigger the real event, and capture the Game view or an equivalent complete render. Include camera stacks, overlays, UI, post-processing, and compositing when they affect the read. A single camera render can omit essential layers; verify the result before interpreting it.

For short effects, use deterministic replay or stepping where available. Confirm shader time, animation, VFX simulation, and camera capture remain aligned. Do not equate a paused inspector preview with the running game.

Check runtime errors, missing/pink materials, bounds/culling, sorting, depth intersections, trails, cancellation, and cleanup. Test at intended viewing size and realistic repeat count. Use target-device profiling for performance claims; editor results are diagnostic and may not represent the player build.

## Simplify while retaining the perceptual job

Identify the cost responsible for the bottleneck. Many transparent layers can spend substantial fragment work even with modest particle counts. Large low-opacity quads can be costly despite a quiet appearance. Conversely, many tiny particles may have little screen coverage. Profile rather than infer performance from counts alone.

Bake stable complexity when it preserves the necessary behavior; keep gameplay-dependent structure live. Reduce invisible detail, redundant overlap, unnecessary update work, or excess capacity before sacrificing essential warnings or state information. Ensure low-quality variants retain the primary read.

Use versioned Unity documentation for technical details. This adapter intentionally avoids API recipes and numeric defaults; the portable skill's decision model remains valid when the engine implementation changes.
