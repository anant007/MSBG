# Option 2 Technical Specification

## Document purpose

This document is the technical companion to [docs/option-2-execution-strategy.md](docs/option-2-execution-strategy.md).

Its purpose is to define, in implementation-oriented detail, the target runtime architecture for:

- a **large world-scale shallow-water ocean simulation**,
- plus **many local MSBG simulation bubbles** around ships or other important actors,
- with **filtered two-way coupling** between the two layers,
- and a clear path toward engine integration and long-term adaptability.

This document is still a planning/specification document. It defines interfaces, responsibilities, data contracts, scheduling rules, and constraints, but does not prescribe final class names or lock the exact numerical scheme.

---

# 1. System overview

## 1.1 Top-level statement

The target runtime consists of three primary simulation systems:

1. **World Ocean System**
2. **Local Bubble Simulation System**
3. **Coupling and Orchestration System**

Supporting systems include:

- runtime scheduler,
- memory and budget manager,
- engine integration layer,
- render extraction layer,
- diagnostics and tooling layer.

## 1.2 Core principle

The world simulation represents the ocean at **low frequency, large area, low cost**.

The local simulations represent interaction regions at **high frequency, small area, high detail**.

No raw fine volumetric state is sent directly to the world-scale solver.

Instead:

- world state is sampled into local bubbles as boundary/context fields,
- local outputs are filtered and compressed into coarse observables,
- those observables are injected into the world simulation.

## 1.3 Non-goals for the first implementation

The initial implementation does **not** need to support:

- a fully consistent physically exact two-way 3D Navier–Stokes coupling across scales,
- arbitrary fluid-fluid domain overlap between bubbles,
- network determinism across all platforms,
- cinematic spray/foam particle rendering inside the first milestone,
- direct GPU port of the full current MSBG stack.

The first goal is a stable, scalable game-ready simulation architecture.

---

# 2. Simulation layers

## 2.1 World Ocean System

### 2.1.1 Purpose

The world ocean system is the authoritative large-scale ocean state.

It is responsible for:

- global wave propagation,
- sea height and long surface trends,
- large-scale current transport,
- persistent wake spreading beyond local bubble radius,
- interaction between many ship disturbances at a coarse level.

### 2.1.2 Representation

The recommended first representation is a tiled 2D or 2.5D field-based ocean model.

Preferred state fields per tile:

- `height`
- `vel_x`
- `vel_y`
- `wake_energy`
- optional `foam_mask`
- optional `depth`
- optional `shore_mask`

### 2.1.3 Candidate numerical model

Recommended first solver family:

- shallow-water or heightfield flow solver,
- explicit or semi-implicit time stepping,
- stable damping terms,
- source term injection from ship bubbles.

### 2.1.4 Tile model

The world ocean must be partitioned into logical tiles.

Each tile contains:

- simulation field textures or arrays,
- update timestamp,
- dirty bit,
- priority score,
- LOD level,
- local-bubble overlap references,
- render extraction cache.

### 2.1.5 World update frequencies

The world solver should support variable update classes:

- high priority near player activity,
- medium priority near active ship groups,
- low priority for distant tiles,
- frozen or background procedural fallback for extremely distant zones.

---

## 2.2 Local Bubble Simulation System

### 2.2.1 Purpose

The local bubble system is the source of near-object fluid detail.

It is responsible for:

- hull / primitive interaction,
- near-field displacement,
- local wake shaping,
- wake generation source terms,
- optional turbulence and foam emission signals.

### 2.2.2 Bubble scope

Each bubble corresponds to one high-interest simulation region.

Example associations:

- one ship,
- one submarine,
- one explosion volume,
- one scripted high-detail event.

### 2.2.3 Bubble representation

A bubble owns a local MSBG simulation instance with:

- a bounded simulation volume,
- one tracked actor or a small actor set,
- one local coordinate frame,
- one resource budget,
- extracted outputs for coupling and rendering.

### 2.2.4 Minimal bubble simulation fields for first version

The first implementation should keep fields minimal.

Recommended initial bubble fields:

- occupancy / obstacle field,
- fluid scalar displacement-like field,
- optional local velocity proxy,
- wake energy,
- foam source.

Pressure solve support can be added later if needed.

### 2.2.5 Primitive support for prototype

Only analytic primitives are required initially:

- sphere,
- capsule,
- oriented box,
- optional swept volume hull proxy.

This avoids mesh voxelization complexity too early.

---

## 2.3 Coupling and Orchestration System

### 2.3.1 Purpose

This system glues together the world and local layers.

Responsibilities:

- bubble life-cycle management,
- world sampling into local boundary packets,
- local output filtering and accumulation,
- update ordering,
- overlap arbitration,
- simulation budget enforcement.

### 2.3.2 Core coupling rule

All bubble outputs must be filtered into world-resolvable fields before injection.

No direct raw fine-grid feedback is allowed.

### 2.3.3 Overlap handling

When multiple local bubbles influence the same world region, the coupling layer must decide how to combine them.

Required support modes:

- additive wake accumulation,
- max-energy composition,
- weighted blending by importance,
- optional exclusion masks if bubbles overlap too strongly.

---

# 3. Data contracts

## 3.1 World -> Local boundary packet

Each bubble receives a packet sampled from the world system.

### Required fields

- local patch of world `height`,
- local patch of world `vel_x`,
- local patch of world `vel_y`,
- world mean water level,
- local wave slope or normal estimate,
- time and scale metadata.

### Optional fields

- local depth,
- local turbulence / wake background,
- wind parameters,
- shoreline attenuation factors,
- world-level event masks.

### Required metadata

- source tile set,
- source timestamp,
- sample resolution,
- coordinate transform into bubble-local frame,
- padding width,
- interpolation mode.

## 3.2 Local -> World disturbance packet

Each bubble outputs a filtered packet.

### Required fields

- coarse height disturbance,
- coarse momentum source/sink,
- wake energy field,
- optional foam source mask,
- optional actor impulse summary.

### Required metadata

- target world bounds,
- resolution of filtered output,
- falloff shape,
- confidence weight,
- timestamp,
- actor id / bubble id.

### Filtering requirements

Before export, outputs must pass through:

- low-pass spatial filter,
- amplitude clamp,
- optional temporal smoothing,
- optional energy normalization.

## 3.3 Render extraction packet

Render output should be engine-friendly.

### World render outputs

- heightfield patch or texture,
- foam/wake texture,
- normals or derivatives,
- tile state metadata.

### Local render outputs

- local displacement overlay,
- local foam mask,
- local normal perturbation field,
- optional debug iso-surface mesh.

---

# 4. Coordinate systems

## 4.1 Coordinate spaces

The full stack must define these spaces clearly:

- world space,
- world-ocean grid space,
- world-tile local space,
- bubble local space,
- actor local space,
- render space.

## 4.2 Bubble anchoring

Each local bubble has:

- a center in world space,
- an orientation mode,
- extents,
- a transform from world to bubble grid coordinates.

### Recommended initial mode

Use axis-aligned bubbles in world space for the first version.

Advantages:

- simpler sampling,
- simpler coupling,
- easier render integration,
- easier debugging.

Rotated local frames can be a later optimization.

## 4.3 Re-centering protocol

A bubble should not move every frame with exact actor position.

Instead:

- bubble center drifts with actor,
- recenter only after threshold is exceeded,
- on recenter, reproject persistent fields into new bubble frame.

This reduces visual popping and reallocation churn.

---

# 5. Execution model

## 5.1 Fixed simulation order per frame

The update order must be explicit.

### Per-frame order

1. collect gameplay object states,
2. update world tile priorities,
3. advance world ocean tiles,
4. determine active bubble set,
5. create / destroy / reassign bubbles,
6. sample world boundary packets,
7. advance local bubbles,
8. filter and accumulate local disturbance packets,
9. inject disturbances into world accumulation buffers,
10. finalize world post-step fields,
11. extract render data.

## 5.2 Multi-rate stepping

### World solver

Target:

- 10–30 Hz initially,
- adaptive to budget and distance.

### Local bubbles

Target:

- 20–60 Hz depending on importance,
- optional substeps when object speed or impacts are high.

### Rendering

- interpolate between simulation states where possible.

## 5.3 Scheduler requirements

The runtime scheduler must support:

- priority queues,
- task cancellation / deferral,
- bubble budget enforcement,
- world tile throttling,
- per-system profiling.

---

# 6. Adaptability requirements

This section defines how the design should adapt to changing runtime conditions.

## 6.1 Adaptability by camera relevance

The system must degrade gracefully based on visibility.

### Near camera

- high-frequency world updates,
- full local bubbles,
- foam and wake outputs enabled.

### Mid distance

- lower local update rate,
- smaller bubble radius,
- wake-only outputs.

### Far distance

- no local bubble,
- only world wake impostor or actor-driven wake stamp.

## 6.2 Adaptability by hardware tier

### Low-end CPU

- fewer active bubbles,
- smaller world tile update budget,
- no full pressure-like local solve,
- lower-frequency coupling.

### High-end CPU

- more local bubbles,
- larger local extents,
- more frequent coupling,
- richer local fields.

### Low VRAM

- reduced render extraction resolution,
- no local field textures beyond displacement and foam,
- smaller active bubble count.

### High VRAM

- retain more local rendering detail,
- persistent local field caches,
- optional compute-driven render features.

## 6.3 Adaptability by gameplay density

When many ships cluster together:

- merge nearby bubbles if possible,
- or reduce bubble resolution / rate,
- or fall back to one regional wake proxy.

When isolated ships dominate:

- allow full-quality local simulation for the most important actors.

## 6.4 Adaptability by performance budget

If frame budget is exceeded, the system should degrade in this order:

1. reduce world post-processing quality,
2. reduce local render extraction quality,
3. lower update rate of distant bubbles,
4. shrink bubble extents,
5. disable low-priority bubbles,
6. lower world tile update radius,
7. revert distant ships to wake stamps only.

## 6.5 Adaptability by numerical instability

If feedback between local and world layers becomes unstable:

- lower local-to-world injection gain,
- increase low-pass filter radius,
- increase damping in world wake field,
- reduce local update rate,
- disable two-way momentum feedback temporarily.

---

# 7. Engine integration specification

## 7.1 Engine-agnostic boundary

All heavy simulation code should remain engine-agnostic.

The engine-facing layer should only expose:

- initialization,
- actor registration,
- simulation update calls,
- render extraction,
- diagnostics.

The core library should not directly depend on:

- editor panels,
- engine render APIs,
- engine object lifetimes,
- engine memory allocators unless explicitly abstracted.

## 7.2 Unreal Engine integration

### Recommended integration style

- plugin-based architecture,
- world subsystem for coarse ocean,
- actor component for local bubble registration,
- render proxy component for surface extraction,
- async task graph integration for simulation jobs.

### Unreal-facing runtime components

- `UOceanWorldSubsystem`
- `ULocalWaterBubbleComponent`
- `UOceanDebugSubsystem`
- `FOceanSimulationRuntime`

### Unreal adaptation concerns

- respect world partition and streaming,
- avoid game-thread stalls,
- isolate render-thread data upload,
- provide editor-time visualization and tuning.

## 7.3 Godot integration

### Recommended integration style

- native extension for simulation core,
- scene nodes for world and bubble managers,
- texture/mesh extraction for render path.

### Godot-facing runtime components

- `OceanWorldNode`
- `LocalBubbleNode`
- `OceanDebugNode`

### Godot adaptation concerns

- keep the extension API small,
- avoid per-frame allocation churn in script layer,
- upload only compact render payloads.

## 7.4 Shared engine requirements

Any engine integration must provide:

- frame clock and fixed timestep hooks,
- actor transform feed,
- task execution hooks,
- world bounds and streaming notifications,
- debug and profiling UI.

---

# 8. MSBG refactoring specification

## 8.1 Core refactoring objectives

The current project must be transformed from research/demo code into a runtime-oriented library.

### Required refactoring outcomes

- demo code separated from runtime,
- public API stabilized,
- memory ownership made explicit,
- logging/debug tooling isolated,
- configuration centralized,
- hot-path allocations minimized.

## 8.2 Module split

### Proposed runtime modules

- `msbg_core`
- `msbg_local`
- `ocean_world`
- `coupling`
- `runtime_scheduler`
- `render_bridge`
- `debug_tools`
- `samples`

## 8.3 Public API categories

### Category A — World system API

- create world context,
- configure tile set,
- upload world parameters,
- step world solver,
- extract world render buffers.

### Category B — Bubble system API

- create bubble manager,
- register actor,
- spawn bubble,
- update actor primitive,
- step bubble sim,
- extract local disturbance packet.

### Category C — Coupling API

- build world input packet,
- ingest local disturbance packet,
- resolve overlap and injection,
- report coupling diagnostics.

## 8.4 Required technical cleanup

### Must isolate

- panel / UI code,
- sample scene logic,
- direct file output inside solver paths,
- hardwired threading assumptions where feasible.

### Must improve

- configuration structs,
- tracing levels,
- build targets,
- test harness support,
- documentation coverage.

---

# 9. Rendering specification

## 9.1 World visual output

The world ocean must support extraction of:

- heightfield mesh data or textures,
- normal/slope maps,
- foam and wake overlays,
- tile masks for LOD blending.

## 9.2 Local visual output

The local bubbles must support extraction of:

- displacement overlays,
- fine normal detail,
- foam generation masks,
- optional debug volume or iso-surface.

## 9.3 Composition rules

### Base layer

- world ocean mesh / displacement

### Additive local layer

- near-ship height perturbation
- normal perturbation
- foam overlay

### Composition constraints

- local detail must fade smoothly into world scale,
- no sharp seams at bubble boundaries,
- far-field should remain governed by world solver only.

---

# 10. Diagnostics and tooling

## 10.1 Required runtime counters

Per frame and per sim:

- world tile count updated,
- local bubble count active,
- block count per bubble,
- coupling packet counts,
- world-to-local sampling time,
- local-to-world filtering time,
- memory use per subsystem,
- render extraction time.

## 10.2 Required debug visualizations

- world tile update heatmap,
- bubble extents,
- active local block counts,
- wake injection overlays,
- bubble priority and quality state,
- performance budget usage.

## 10.3 Adaptability diagnostics

The system should explicitly report:

- why a bubble was downgraded or disabled,
- which budget threshold triggered fallback,
- whether overlap arbitration changed output,
- whether world/local feedback was clamped.

---

# 11. Prototype specification

## 11.1 Minimal end-to-end prototype

The first shippable technical prototype should contain:

- one kilometer-scale world ocean,
- a tiled shallow-water world solver,
- several moving spheres or capsules,
- one local MSBG bubble per sphere,
- filtered disturbance injection into world wake field,
- visible wake spreading over long distance,
- frame-time metrics and debug overlays.

## 11.2 Prototype acceptance criteria

The prototype is successful if:

1. local bubbles can be created and destroyed without leaks,
2. objects produce visible near-field detail,
3. the world ocean receives stable wake-like disturbances,
4. 8–32 objects can run at stable frame time on target hardware,
5. quality degrades gracefully when budget pressure increases.

---

# 12. Future extensibility hooks

## 12.1 Future physical upgrades

The design should allow later support for:

- richer local MSBG fields,
- pressure/projection for local bubbles,
- shoreline interaction,
- underwater bodies,
- weather systems,
- larger-scale world current maps,
- GPU acceleration for selected layers.

## 12.2 Future content upgrades

The design should also support:

- multiple ship classes,
- convoy wake interaction,
- explosions / torpedoes,
- destructible floating debris,
- cinematic effects like spray and foam particles.

## 12.3 Why extensibility matters

The first implementation should be small, but the interfaces must not block:

- changing the world solver,
- increasing bubble fidelity,
- adding engine backends,
- introducing network or replay constraints later.

---

# 13. Final technical recommendation

The Option 2 system should be specified and built as a **layered, budget-aware, engine-agnostic simulation stack**.

The guiding technical rule is:

- **broad dynamics live in the world system**,
- **expensive detail lives in local bubbles**,
- **only filtered observables cross scales**.

That is the key design rule that keeps the architecture scalable, stable, and adaptable for game production.
