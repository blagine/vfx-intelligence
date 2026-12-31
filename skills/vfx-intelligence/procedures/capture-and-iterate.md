# Capture, critique, and targeted iteration

## 1. Define a question before recording

State the property under examination and the comparison that can answer it. “Does bloom hide the primary branches at gameplay size?” is testable. “Is it better?” needs an intended reading and context first.

Choose the smallest useful evidence set. For a new impulse: normal-speed playback plus pre-event, useful onset, decisive moment, and aftermath. For a loop: representative motion, a wrap/reset boundary, and its exit. For a gameplay warning: start, active extent, trigger, and end. Sample more densely only where ambiguity remains.

## 2. Check evidence integrity

Confirm the correct camera, resolution, composition, scene state, event trigger, and clock. A blank or black capture can mean camera-stack capture failure, missing render targets, culling, or an impulse missed between frames. Do not infer artistic failure from it.

When stepping time, verify particles, animation, scripts, shader time, lights, and post-processing follow the intended clock. Pausing one system while another advances invalidates a temporal comparison. Record whether timestamps are game time, capture time, or an edited reference clip's time.

For comparison, hold seed, camera, event stage, exposure, background, surrounding activity, and quality setting steady where feasible. A seed does not ensure complete determinism. Record meaningful differences when they cannot be controlled.

## 3. Watch and listen

Use the actual recording when one is available. For a timing or feel question, inspecting the source code, clip metadata or a preview thumbnail leaves the question open. A new implementation needs fresh evidence of the changed version. Use existing review tools and the project's own recording workflow. Follow capture permissions and protect the player's session.

### Find the decisive moment

1. **Read the whole action first.** Before reading implementation claims, describe what seems to happen, when your eye moves and what explains the change. Include a little lead-in and recovery. Compare a directed showcase with the player's ordinary camera when the two differ.
2. **Sample broadly, then narrowly.** Use available video understanding to inspect timestamped frames across the event. Locate transitions, contacts, missing actions, abrupt stops, sounds without obvious causes and apparently empty intervals. Reinspect short windows densely on both sides of those beats. Check the gap between samples against the duration of the event. At one sample per second a brief discharge can vanish entirely. Use adjacent source frames for exact order when possible. A second sample offset may expose aliasing in repeating pulses or rotating parts.
3. **Verify the clock.** Keep source, window, timestamps, playback rate and render version clear. Check whether capture speed, cuts, dropped frames, time scaling or a separate audio recording changed the relationship. Report a bracket such as "between 1.2 and 1.3 s" when that is what the samples establish. Sparse views cannot establish smoothness, exact sync or that nothing happened.
4. **Return to the complete view.** Use normal-speed playback when available. Otherwise label the evidence as sampled frames and describe the unresolved motion question. A tight crop can diagnose a bad contact while concealing a distracting flash across the entire screen.

### Cross-check picture and sound

When sound contributes to the requested judgment, listen to the actual audio from the same window using native audio understanding where available. Reuse the same source and timestamps. Confirm that audio arrived and that the track contains relevant game sound. A transcript, waveform, track flag or report of a successful export cannot establish what the player heard.

| Pass | Question | Decision it changes |
|---|---|---|
| Picture alone | Can I locate the cause, direction, impact or state with sound muted? | If the essential transition exists only in the soundtrack, strengthen the visual cue. |
| Sound alone, when useful | What action, material, size, proximity and number of events do I hear without the picture? | A surprising reading such as a cough from a jet suggests a different cause than a missing particle layer. Check the source and repetition. |
| Together in context | Do the onset, effort, contact, release and tail agree with the visible mechanism? Does the sound compete with something more important, especially at a distance? | Find the first disagreement. Check event dispatch, baked silence, duplicate triggers and mix masking before shifting the animation. Preserve meaningful anticipation, propagation and decay. |

An isolated or boosted track helps identify a masked detail. Verify its contribution again in the real mix. Distinguish a missing track, a silent capture, an inaccessible audio stream and intentional silence. Keep a visual-only assignment within scope. Flag a sound problem separately when sound changes were not requested.

When several systems fire together, also check an absence. For example, on hard ground an empty vehicle should lose the sand plume, grit and cargo rattle while keeping suspension movement and axle sounds. If all of them disappear, inspect trigger routing before polishing the mix. For authorized sound design, use the project's existing audio workflow.

### If access is limited

Use the available video review tool following its current instructions. If it cannot access an authorized local file, use local inspection where available. Extract timestamped frames and the matching audio passage for actual inspection, preserving their time origin. Use the source frame rate for short precise checks. Record any resampling, gain changes or channels omitted. When a modality remains unavailable, keep the claims specific to what you inspected. Do not require a new upload if existing material answers the question.

### Match the observation to the question

- Normal-speed playback: readability, timing, rhythm, perceived force, attention competition.
- Selected frames: contour, origin, value grouping, layer overlap, contact, artifacts.
- Slow playback/frame stepping: order, transitions, clipping, discontinuities. Do not assume the slow-motion impression is the gameplay impression.
- Contact sheet: compare stages, seeds, or variants. Retain timestamps and label selection; a sheet does not prove how the sequence feels in motion.

If only stills are available, critique visible properties and state temporal questions as hypotheses. If only code is available, identify construction risks and the capture needed; do not claim visual success.

## 4. Critique against intent

First watch the whole scene. State the primary mismatch in one sentence. Then inspect these relationships as relevant:

1. Is the event, source/recipient, and state immediately understandable?
2. Does motion suggest the intended force, material, or fictional rule?
3. Does the sequence have the appropriate impulse, sustained identity, or rhythm?
4. Does the dominant form survive actual viewing size and backgrounds?
5. Do layers support the same event while doing distinct jobs?
6. Does the effect preserve competing gameplay information and local semantics?
7. Do plausible variation, overlap, and quality settings preserve the essential reading?

Use the critique atlas to turn symptoms into competing causes. Keep technical failures distinct from aesthetic hypotheses and user preference.

## 5. Choose a discriminating intervention

| Intervention | Question it can answer | Important control |
|---|---|---|
| Disable one layer | What visible job does this component supply? | Same stage/seed; shared material or sub-emitter dependencies |
| Isolate primary form | Is the dominant structure coherent? | Return to the actual scene afterward |
| Reduce bloom or other post effect | Is post-processing erasing structure? | Stable exposure and source intensity |
| Compare actual size and enlarged crop | Does detail survive the intended view? | Never accept solely from the crop |
| Compare repeated events | Do tails overlap, repetition distract, or cues collide? | Realistic cadence and spacing |
| Compare two timing treatments | Which temporal relationship carries the intended read? | Same geometry/color, anchored event clock |
| Compare material/texture variants | Is the signal or its use responsible? | Same mapping, blend, size, and stage |
| Profile baseline and effect load | Is the chosen expression within the target budget? | Same scene/device; representative concurrency |

Change one suspected cause or a small explicitly coupled set. If narrowing the core requires lowering bloom to test the complete hypothesis, make that relationship explicit. Recombine separately useful changes and retest; interactions matter.

After changing a substantial effect, repeat the decisive window on the new capture and compare it with the strongest prior version. Check a nearby failure condition as well. If a root now feels attached on level ground, try a slope. If a flash reads in isolation, repeat it beside the player's target. Keep the stronger take if the new pass sacrifices an approved quality. Avoid forcing multiple revisions once the evidence supports the brief.

## 6. Record the outcome honestly

Use: **observation → hypothesis → intervention → prediction → actual result → keep/revert/next check**. Cite the capture or measurement supporting the result. Keep observations distinct from preferences and interpretations.

Automated image differences, clipping counts, silhouette coverage, or frame-time deltas can support diagnosis. They cannot independently prove beauty, recognition, or player satisfaction. Set numeric thresholds from actual project requirements or declared experiments, not universal taste scores.

## 7. Bound iteration

Set effort according to the task. Fix high-consequence failures first. After a revision, recheck the original failure and any directly affected relationship; do not restart a complete audit for every small adjustment.

Stop when the intended read and necessary constraints hold in relevant tested conditions, or when the next decision needs unavailable evidence. If repeated attempts give no useful distinction, revisit the hypothesis or measurement rather than expanding random changes. Preserve the best known version and report the remaining uncertainty.

For a serious comparison, use neutral A/B labels, matched clips, explicit questions, and reviewers who do not see the intended winner. Human preference and task performance can disagree; retain both. Text-only agent plans are useful workflow checks, not rendered visual validation.
