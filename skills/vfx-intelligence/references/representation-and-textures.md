# Representation choice and texture semantics

## Contents

1. Choose the necessary degrees of freedom
2. Treat textures as signals
3. Use generated imagery as controlled material
4. Specify and validate assets
5. Diagnose the composite

## 1. Choose the necessary degrees of freedom

Start from what must stay correct under gameplay changes. A visually appealing representation is unsuitable if it cannot preserve essential connectivity, timing, depth, or state.

| Obligation | Plausible representation | Main tradeoff to inspect |
|---|---|---|
| Connect moving endpoints or follow a path | Procedural curve/ribbon/mesh, line, constrained particle strip | Projection, taper, joints, endpoint stability, topology changes |
| Produce independent fragments | Particles or instanced geometry | Distribution, overlap, common-cause motion, collision cost |
| Preserve a designed silhouette or surface | Mesh with animated material, vector shape, SDF | View angle, UV behavior, deformation, depth |
| Convey organic surface detail | Authored/generated texture plus controlled geometry/shader | Baked lighting, frequency, stretching, repetitive motifs |
| Convey a specific evolving event | Authored/simulated flipbook or mesh animation | View dependence, memory, frame continuity, retiming |
| Remain attached to the receiver | Decal, projected mask, surface material change, attached geometry | Surface alignment, projection bleed, normal/depth response |
| Describe a spatial volume or field | Volume, SDF, simulation, layered approximation | Sampling, integration, platform capability, cost |
| Remain precise at many scales | Analytic shader/vector/SDF where suitable | Antialiasing, edge conventions, complexity of the signal |

Hybridize by job. For dynamic lightning, a connected procedural structure can control topology while a small texture modulates local intensity. A generated whole bolt is suitable for a fixed illustrated strike or background element only when its baked structure satisfies the brief. It is not inherently suitable for arbitrary moving endpoints.

Choose CPU/GPU or engine systems after these obligations. More particles or a more sophisticated graph does not solve a wrong representation.

## 2. Treat textures as signals

Ask what a sampled value means to the renderer:

| Signal | It controls | Inspect |
|---|---|---|
| Color/albedo-like image | Apparent surface or stylized color | Baked light/perspective, role palette, consistency |
| Opacity or shape mask | Coverage and silhouette | Edge profile, support, holes, useful alpha, halos |
| Erosion field | Order and topology of disappearance/reveal | Threshold progression, islands, directional bias, histogram |
| Noise field | Controlled variation or disturbance | Correlation scale, tiling, directional bias, animation coherence |
| Gradient/ramp/LUT | Mapping scalar input to designed output | Endpoints, interpolation, color space, banding |
| Flow/vector field | Direction and magnitude of transport | Encoding, range, smoothness, coordinate convention |
| Normal/lighting data | Shading response | Coordinate basis, normalization, sign, intended renderer |
| Signed distance field | Distance and inside/outside relation | Actual distance property, sign, range, edge accuracy |
| Variant atlas | A choice among distinct shapes | Padding, identity, frequency, consistent support |
| Flipbook | A coherent ordered change | Frame order, cadence, registration, continuity, loop seam |

Do not confuse a sprite sheet of alternatives with animation. Do not assume a grayscale image is a useful erosion field: a nearly binary mask can vanish all at once. Do not treat decorative red/green noise as a valid flow map or an SDF-like image as a mathematically valid distance field.

Define UV meaning. Is one axis progress along a trail, radial distance, height, time, or simple surface position? A texture with directional cues can communicate false motion when mapped sideways or stretched. Decide which dimensions repeat, clamp, or mirror.

## 3. Use generated imagery as controlled material

Use generation where authored irregularity, motif exploration, or stylized shape can help: wisps, scorch breakup, debris variants, cloud forms, impact silhouettes, organic masks. Use analytic/procedural construction for exact geometry, signed distance, channel encoding, topology, and fields when those properties matter.

Select a representation before prompting. Specify the signal's job, isolated composition, topology, direction, edge treatment, broad/detail distribution, and intended downstream transformation. Avoid prompts that merely ask for a beautiful finished effect.

For an RGBA sprite, request real transparency and inspect the alpha channel. For a grayscale data mask, an opaque numeric image may be correct; black is a data value, not automatic transparency. A checkerboard baked into RGB is not an alpha channel. A black photographic background is not automatically a clean additive texture either: inspect baked halos, color contamination, and useful signal.

Never assume generation guarantees seamless tiling, exact atlases, consistent pivots, stable frame-by-frame motion, physical normal maps, or calibrated distances. Inspect and repair those obligations with appropriate tools, or change the representation. If animation coherence is essential, prefer a consistent authored/simulated sequence or controlled deformation of a validated source over independent frame prompts.

For glyphs, exact semantic symbols, or repeatable geometry, use vector/procedural authoring when generation cannot reliably preserve the structure. Generated suggestions can guide art direction without becoming the shipped data.

## 4. Specify and validate assets

Use this compact contract when creating a new texture:

**Job; signal and channel meanings; topology; direction/UVs; edge profile; detail scale at gameplay size; wrapping or atlas layout; alpha/blend expectation; time behavior; color/data import expectations; acceptance check.**

Validate the asset before blaming the shader:

1. Inspect RGB and alpha independently. Check unintended background and edge colors.
2. Test at intended projected size, with actual compression/filtering/mipmaps where relevant.
3. Tile it across the required boundaries if repetition is needed; inspect seams and recognizable repetition.
4. For erosion, sweep the controlling threshold through its range. Confirm deliberate breakup rather than sudden disappearance.
5. For an atlas, check cell support, padding, pivots, index interpretation, and bleed through lower mips.
6. For a flipbook, inspect adjacent frames and normal-speed motion, including the loop boundary if it loops.
7. For numeric maps, confirm encoding and derivation. Recompute a real SDF or field if the image does not meet the contract.

Read color imagery and data maps according to their intended semantics. In typical pipelines, color may use sRGB decoding while numeric masks/packed data require linear interpretation. Confirm the actual shader/import contract; do not switch every texture to one setting by habit. Check straight versus premultiplied alpha expectations to avoid edge fringes.

## 5. Diagnose the composite

The visible result depends on geometry, UVs, texture, shader, blend, depth, lighting, camera, and post-processing. A good texture can be used poorly; a simple texture can work beautifully through coherent motion and hierarchy.

Use a neutral material or isolated layer to separate topology/frequency problems from blend and exposure problems. Then restore the scene. Additive composition can suggest energy but cannot provide all occlusion/mass cues. Alpha composition can supply body but has sorting and overlap consequences. Distortion needs a meaningful background to distort and can damage important information.

Preserve the primary reading when simplifying. Bake stable complexity, keep gameplay-dependent structure live, and spend detail where it is visible. There is no universal texture resolution, emitter count, or representation that makes an effect professional.
