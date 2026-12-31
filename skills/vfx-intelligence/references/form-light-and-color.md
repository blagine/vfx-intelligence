# Form, light, color, and scene composition

## Work from projected form

Judge form in screen space at the actual camera, not only in world units. A long beam seen end-on, a horizontal ring viewed at a grazing angle, or a thin strand behind a bright object can lose its intended shape.

Establish a dominant contour or coherent flow. Ask what the viewer can recognize before internal texture is visible. Organize secondary structures to support that identity; reserve detail-free regions so structures can separate. Symmetry can communicate ritual, balance, or a precise area; asymmetry can communicate directional force or organic variation. Neither is a quality upgrade by itself.

## Organize spatial frequency

Treat macro, intermediate, and fine detail as relative scales within the displayed effect:

- Macro structure communicates extent, orientation, source, and overall character.
- Intermediate structures establish branching, billows, fragmentation, or internal rhythm.
- Fine detail can supply texture, speed cues, or material richness when it survives projection.

Do not require all three bands. A graphic warning may benefit from one clear band. “Visual soup” often means many equal-sized, equally bright elements without an organizing shape. Fix that relationship before adding texture resolution.

Blur or downsample only as a diagnostic for larger structure. Inspect the unmodified gameplay image afterward: intentional narrow geometry can disappear in a diagnostic even when it works in play. Test fine features through the actual mipmaps, antialiasing, resolution, and motion; a large editor preview is insufficient.

## Assign edge roles

| Edge treatment | Candidate job | Failure to test |
|---|---|---|
| Decisive contour | Cutting, branching, graphic boundary, crisp source | Aliasing or excessive hardness relative to style |
| Feathered transition | Diffusion, soft illumination, fading medium | A supposedly structural core becomes indistinct |
| Turbulent/broken contour | Dissipation, erosion, unstable material | Uniform noise destroys the dominant form |
| Refractive boundary | Distortion or density discontinuity | Weak read on uniform backgrounds; warped gameplay information |
| Painterly variation | Brush/material identity and authored irregularity | Uncontrolled texture frequency at distance |
| Depth-softened intersection | Blend a volume-like element into a surface | Erasing needed contact, making the effect float |

Evaluate core and surround independently. A luminous channel may need a readable structural core and a broader halo. That does not imply all energy needs white or hard edges. Relate their contrast to the environment and intended style.

## Distinguish emission, bloom, and illumination

Emission is a surface/output signal. Bloom spreads bright image regions in post-processing. Illumination changes the receiving scene. One does not automatically produce the others in a real-time renderer.

Ask which job is missing. More bloom cannot establish a missing origin, and a bright emissive sprite need not make nearby ore respond unless the renderer or an authored response provides it. A localized light, surface shading response, decal, or stylized value change may supply that relationship. Choose the cheapest appropriate cue and inspect it in context.

Against a pale environment, brighter additive energy can lose distinction or clip. Test silhouette, a darker supporting body, local value opposition, shape, motion, or relative restraint before increasing intensity. Against darkness, a small bright element may already dominate. Do not alter global exposure to rescue one effect without checking the entire scene.

Use locked exposure for controlled comparison where possible; then restore the production exposure behavior. Tonemapping, bloom, display transforms, and clipping can change perceived color and edge structure. Record these when they matter.

## Preserve color meaning

Identify the game's semantic palette before selecting an attractive hue. Color can express ownership, rarity, element, state, or danger; these meanings may conflict. Preserve necessary distinctions through more than hue when practical: contour, placement, rhythm, motion, iconography, or material behavior can reinforce meaning.

Assign colors by role: dominant body, focal event, supporting transitions, and environmental response. The strongest saturation and highest apparent brightness need not occupy every region. Inspect the actual composite: overlapping additive colors, colored bloom, and the scene background may shift the result.

Do not prescribe complementary colors, near-white cores, or a fixed number of hues universally. A monochrome discharge and a warm stylized discharge can both work. A beautiful purple cloud can be wrong when purple is reserved for enemy damage. Use local semantics and the user's art direction as the decision boundary.

## Match scene and importance

Place contrast and motion where attention is useful. Preserve actors, targets, warning boundaries, and UI. Distinguish the primary gameplay shape from decorative reach: sparks extending beyond a blast do not necessarily describe its damage radius, but they must not be mistaken for it.

Inspect competing effects at realistic frequency. Rarity permits a different treatment, not automatic permission for maximum bloom or a screen flash. A frequent but lethal event can deserve a stronger cue than a rare cosmetic one. Evaluate hierarchy by consequence and player task, not rarity alone.
