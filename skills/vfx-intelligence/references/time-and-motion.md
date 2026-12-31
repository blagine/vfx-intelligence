# Time and motion

Compose changing relationships, not a sequence of attractive screenshots. Treat the following as conditional design heuristics.

## Choose the event's temporal structure

| Structure | What must be clear | Frequent mistake |
|---|---|---|
| Immediate impulse | What happened, where, and the decisive moment | Adding anticipation after the game has already registered the action |
| Buildup and release | What is coming, when it becomes consequential, and where | Decorative motion contradicts the actual warning window |
| Sustained state | Whether it is active, its source/extent, and how it ends | Constant dramatic peaks obscure transitions |
| Rhythm | Repeated identity plus meaningful regularity or interruption | Random modulation makes stable machinery look broken |
| Transformation | Before/after identity and the mechanism joining them | A large flash hides the very change being celebrated |
| Propagation | Direction, connectivity, travel, and arrival | Detached responses appear before the source reaches them |

Combine structures when the event changes function. A charge can build, a projectile can sustain while moving, and a hit can create an impulse. Do not impose anticipation–peak–decay on ambient fog simply because it works for an impact.

## Score several channels

Describe intensity, projected area, speed, density, edge character, and environmental response separately. They need not peak together. An impact can reach maximum luminance before maximum dust extent; this contrast can distinguish energy from mass. A persistent state can keep its recognizable contour while its decorative interior moves.

Use a rough time score before detailed animation. For each beat specify its event anchor, change, subordinate response, and end condition. Keep the earliest useful recognition cue responsive to player input. Never delay a hit confirmation solely to obtain a more cinematic buildup.

Use normalized progress for shape comparisons, but validate in actual seconds and at supported frame rates. One frame is about 16.7 ms at 60 fps and 33.3 ms at 30 fps; a frame-count instruction without a rate is ambiguous. Very short events can fall between sampled screenshots. Sample around the known trigger or replay deterministically instead of declaring the effect absent.

## Derive motion from the inferred force

| Relationship | What it can suggest | Boundary |
|---|---|---|
| Coherent initial direction, then divergence | Transfer of force into separate material pieces | Fully independent velocities may erase the common cause |
| Strong early speed, drag, then drift | A fast impulse followed by dissipating response | Uniform ease-out on every component makes different materials identical |
| Ballistic arcs | Gravity and inertia | Not every glowing particle should behave as a solid projectile |
| Advection plus evolving breakup | Bulk flow carrying smaller structures | Position noise alone can look like stationary jitter |
| Delayed recoil or settling | Inertia, tension, elastic recovery | Too much rebound changes brittle impact into rubber |
| Sudden topology or intensity changes | Discontinuous release, electrical re-strike, instability | Per-frame random motion can look like rendering noise |
| Consistent orbit, convergence, or constrained growth | A fictional field or rule | Unrelated curls and sparks dilute the rule |

Select curves for the event they imply. Linear motion is valid for constant-speed travel or a deliberately mechanical process. Abrupt onset or disappearance is valid for a discharge, cut, or state switch. Smooth fading is useful when disappearance should communicate dissipation. Neither softness nor nonlinearity is universally superior.

## Control randomness

Define invariants first: attachment, endpoints, event order, danger boundary, primary silhouette family, and semantic identity. Vary expressive properties within those constraints.

Use coherent groups: particles from the same impulse can share a directional bias and inherit source velocity; fine variation then distinguishes them. Give related layers a common cause without identical motion. Avoid independently randomized onset when synchronization conveys contact.

Use fixed seeds for comparison and several seeds for robustness. A fixed seed controls only the random processes actually using it; shader clocks, simulation steps, networking, and camera changes can still vary. Temporal noise should have an intentional correlation time. Choose whether variation occurs per event, per particle, or continuously according to the phenomenon.

## Manage persistence and repetition

Separate recognition time, active gameplay state, and decorative aftermath. Let the state's marker end with the state even when quiet residue persists. Do not make an ongoing hazard disappear for aesthetic cleanliness.

For approximately steady event rate r and visible duration T, r × T estimates mean concurrent instances if every event remains visible for that duration. Use this as an overlap warning, not a perceptual score; bursts, occlusion, distribution, and salience change the experience.

Inspect the cadence of the complete game. Frequent small impulses can merge into a constant haze. Solve that through role separation, spatial confinement, shorter decorative tails, aggregation, or quality selection while retaining required feedback. Do not simply multiply brightness or add noise to make repeats different.
