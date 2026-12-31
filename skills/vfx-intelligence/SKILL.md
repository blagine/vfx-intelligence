---
name: vfx-intelligence
description: Design, implement, critique and polish real-time visual effects for Unity and other engines across 2D, 3D and hybrid games. Use for effects that feel primitive, lifeless, noisy or out of place, for impacts, transformations, energy flow and state feedback, for choosing animation, sprites, geometry, shaders or particles, and for reviewing gameplay footage with sound. Excludes unrelated UI layout, generic image creation, audio-only work and mechanical API fixes without a visual judgment question.
---

# VFX Intelligence

Treat an effect as a changing visual explanation of an event. Infer what a viewer must perceive, decide which cues can produce that reading in this context, and test the result. Use implementation tools after identifying the visual problem they must solve.

## Operating rules

- Observe before asserting. Inspect available gameplay, assets, and references. Separate **observed**, **inferred**, **proposed**, and **unverified** statements. Never claim to have seen motion from one screenshot or tested an effect from code alone.
- Recover the user's last accepted qualities and specific objections. Approval of a still, one stage or one sound applies to that part. Preserve it through the next change. Treat suggested techniques as options unless the user chose them.
- For an implementation request, own the review loop. Inspect your own output, identify the next visible weakness and revise it within scope without waiting for the user to art-direct every pass. For critique or exploration, keep changes hypothetical.
- Judge at play size, against the background and competing events, over time and within this world's visual language.
- Preserve gameplay rules, timing and the meaning of existing signals. Draw cues from physical behavior, graphic conventions, rhythm or the game's own fictional rules as appropriate. The brief takes precedence over general heuristics.
- Give each layer a distinct job. Ask what reading would disappear if it were removed. Keep useful redundancy when it supports visibility, depth, or accessibility.
- Treat examples as conditional. Choose color, timing, layer count and cost for the actual brief.

## Route the task

| Task | Starting action | Read as needed |
|---|---|---|
| Fix a known weakness | Inspect the failure, propose plausible causes, run a discriminating check | [Critique atlas](references/critique-atlas.md), [capture and iteration](procedures/capture-and-iterate.md) |
| Create or substantially redesign | Establish context and a hypothesis. Block in the dominant cue | [Inspection and design](procedures/inspect-and-design.md), [principles](references/principles.md) |
| Create a showcase effect, or refine something primitive, generic, dead or disconnected | Compare it with this world's strongest work. Find the weak relationship in form, material, motion or surroundings | [Art direction and polish](procedures/art-direction-and-polish.md) |
| Review motion, timing, game feel or sound against picture | Inspect the recording itself and locate the decisive beat | [Watch and listen](procedures/capture-and-iterate.md#3-watch-and-listen) |
| Choose how to construct a component | Identify what must vary or stay connected at runtime | [Representation and textures](references/representation-and-textures.md) |
| Study professional work | Observe, decompose, ablate, compare contexts, classify findings | [Reference study](procedures/study-professional-effects.md) |
| Implement in Unity | Discover the installed version and available tools; map the chosen cues | [Unity adapter](references/unity-adapter.md) |

For a tiny effect, keep the brief in a few sentences and do one targeted check. For a new effect, use the full loop below. For a major ability or effect family, compare candidate directions and inspect typical and crowded gameplay states. Do not automatically add extra agents, tools, or files.

## 1. Establish the actual context

Inspect the relevant scene or supplied captures before a major design decision. Record:

- **Event:** cause, source, recipient, direction, state change, and meaningful moment.
- **Read:** what the player must know or feel; what they should notice first; what they must not mistake it for.
- **Scene:** camera, projected size, background values, lighting, occlusion, UI, other motion, and reserved colors/shapes.
- **Exposure:** frequency, overlapping copies, duration, viewing distance, and importance relative to other events.
- **Constraints:** art direction, materials, performance target, interaction timing, available controls, and evidence gaps.

Use multiple representative states when one view could mislead. Inspect successful existing effects for local conventions. If tools or captures are unavailable, make a provisional design from supplied facts and state the observation needed to validate it. Do not invent the missing scene or block all useful work on routine uncertainty.

Treat the play space, rendering technique and art direction as separate choices. A 3D game may use hand-drawn impacts. A 2D game may depend on dynamic light. For substantial work, compare with a successful local example in the same role. Identify the visual conventions to preserve, the freedom to exaggerate and one impressive treatment that would feel wrong here. When a project has no established look, use the brief or an approved reference and label any assumptions.

When adapting a reference, state what the viewer should understand in plain language before borrowing a technique. Use the [style comparisons](procedures/art-direction-and-polish.md#translate-the-same-event-across-styles) to choose a fitting treatment and a test that could disprove it.

## 2. Form a compact visual hypothesis

Write an observable prediction, not a collection of adjectives:

> In **this context**, the viewer should read **this event** through **these dominant cues**. Keep **these invariants**, vary **these expressive properties**, and subordinate **these details**. If this works, **this observation** should improve without **this competing read** getting worse.

Translate heavy, sharp, magical, expensive, or violent into candidate cues. Identify an alternative explanation when diagnosing ambiguous feedback. A weak strike may lack temporal contrast, hide its contact point, or be masked by bloom; more brightness distinguishes none of those causes by itself.

Use [principles](references/principles.md) for holistic tradeoffs and [material and causality](references/material-and-causality.md) for interaction cues.

## 3. Compose the event in time and space

Choose a temporal structure: impulse, buildup, sustained state, rhythm, transition, or a combination. Use anticipation when prediction matters; do not invent a delay before immediate feedback. A loop need not have a dramatic peak.

Describe changes in intensity, extent, motion, density, edges, and persistence. Align consequential beats with the actual event clock. Separate a fading decorative consequence from an expired gameplay marker.

Establish the dominant silhouette or flow, secondary structures, and optional fine detail. Decide where empty space belongs. Set edge character and value relationships before judging color polish. Evaluate the whole sequence at gameplay size.

For transformations, inspect the **in-between**. What moves first, what supports it, what changes when it arrives, and what remains alive afterward? Trace one concrete point through the sequence. A root tip, illuminated vein or moving contact can drive several responses without those responses all moving alike.

Read [time and motion](references/time-and-motion.md) or [form, light, and color](references/form-light-and-color.md) when those choices are pivotal.

## 4. Choose representations by their obligations

For each component, state its perceptual job and what must remain controllable: endpoints, silhouette, material response, depth, timing, surface attachment, or variability.

Then choose geometry, particles, shaders, authored/generated textures, sprites, flipbooks, SDFs, simulation, or a hybrid. Generated imagery can supply irregular visual material; it does not guarantee connectivity, physical fields, seamless tiling, or temporal coherence.

Specify a texture's signal and use, not just its subject. Read [representation and textures](references/representation-and-textures.md) before generating assets or choosing between baked imagery and live structure.

Start with the smallest complete expression of the hypothesis. For a showcase brief this is a block-in. Once it reads, look for the thing a player would lean in to watch a second time. Develop that moment through a specific material, mechanism or consequence. Inspect quiet intervals, close views and repeated use for shortcuts that give the construction away. Preserve useful existing work and inspect the project before adding dependencies.

## 5. Observe, diagnose, and revise

Use available video understanding on the actual gameplay clip. When sound matters and audio is available, listen to the same interval in context. If implementing, capture the changed version through the player's action when feasible. Verify the version, camera and event. [Watch and listen](procedures/capture-and-iterate.md#3-watch-and-listen) explains sparse sampling, short events, audio checks and fallbacks.

Compare evidence with the hypothesis. Select the most consequential mismatch. Record **symptom → plausible cause → discriminating check → targeted change → observed result**. Disable a layer, isolate a silhouette, compare bloom, or replay at gameplay distance when that resolves uncertainty. Change one cause at a time, or a small coupled set when the hypothesis requires it; do not randomly tune everything.

Judge the revision in the complete scene again. A sharper core can damage a painterly style; clearer smoke can hide a target; a better screenshot can be a worse sequence. Read [capture and iteration](procedures/capture-and-iterate.md).

## 6. Stop on evidence and deliver

Before accepting a substantial revision, replay the user's original complaint and the strongest prior moment in the new version. Check the ordinary player view, including entry and exit. If a material weakness remains, fix and recapture it or retain the stronger earlier version. Stop when the requested quality, timing/state meaning, style fit, scene hierarchy and applicable budget hold in tested conditions and another change has no clear benefit. If evidence is unavailable, deliver the provisional result and name the unresolved check.

Report briefly: intended read, changes and reasons, what was actually inspected or tested, and consequential limitations. Link captures or files when available. Do not invent scores, frame times, player reactions, or proof of artistic superiority.

## Optional supporting material

- [Contrastive examples](examples/contrastive-cases.md): similar phenomena with different correct decisions; consult for transfer, not parameter values.
- [Growth, transmission and recall](examples/field-revisions.md) traces player feedback to specific revisions, including what the footage could and could not prove.
- [Effect brief](assets/effect-brief.md): copy only when a persistent design record helps.
- [Evidence record](assets/evidence-record.md): use for substantial revisions or asset studies.
- [Source notes](references/sources.md): provenance and limits; consult when challenging or extending a principle.

Keep the core independent of any engine, asset vendor, image generator, or sibling skill. Use specialized skills for execution or deeper color analysis when available; this skill supplies perceptual decisions and the observation loop.
