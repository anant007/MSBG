# Option 2 Execution Strategy

## Goal

Define a practical path to turn the current MSBG research codebase into a game-engine-ready water simulation stack for a naval RTS or large-scale maritime game.

Option 2 means:

- a **large, cheap world-scale ocean simulation** for kilometer-scale behavior,
- plus **many small, local MSBG simulations** around ships or other important actors,
- coupled through **filtered, low-bandwidth exchange fields** instead of full volumetric state transfer.

This document is a **planning document only**. It focuses on architecture, refactoring strategy, engine integration, runtime execution, and milestones for a minimal but convincing prototype.

---

## 1. High-level product vision

### 1.1 Target experience

The intended end state is a simple but scalable maritime simulation where:

- the ocean extends across kilometers,
- multiple ships or floating objects move through it,
- the global surface responds with large-scale waves and wakes,
- each important object can own a local high-detail simulation bubble,
- local simulations generate near-body effects such as bow waves, local displacement, foam sources, turbulence hints, and short wakes,
- the world simulation absorbs those disturbances in a coarse, stable form.

### 1.2 Why Option 2 is the right fit

This project currently excels at sparse, local, CPU-oriented volumetric processing. That is useful near ships, but too expensive as the only solver over an entire ocean map.

A game-friendly solution is therefore:

- **world scale**: shallow-water / heightfield / spectral-style ocean representation,
- **local scale**: sparse volumetric MSBG around relevant objects,
- **coupling**: filtered source terms and boundary conditions.

This keeps the expensive solver where it matters visually.

---

## 2. Target architecture

### 2.1 Simulation layers

The final runtime stack should have three conceptual layers.

#### Layer A — World Ocean Solver

A cheap large-area water model operating on a coarse grid or tiled grid.

Responsibilities:

- sea height / displacement,
- large-scale horizontal velocity,
- long wakes,
- swells or ambient wave field,
- low-frequency interaction among all ships.

Candidate model types:

- 2D shallow-water solver,
- 2.5D heightfield with velocity fields,
- spectral ocean plus disturbance accumulation,
- hybrid heightfield + wake advection.

Recommended first version:

- a tiled 2D shallow-water solver with optional background wave synthesis.

#### Layer B — Local Ship Simulation Bubbles

One small MSBG instance per high-interest object, such as:

- player ships,
- large AI ships,
- collision events,
- scripted explosions or special weather areas.

Responsibilities:

- local displacement around hulls,
- near-body velocity and pressure-like detail,
- local wake shaping,
- bow wave pattern,
- optional foam/spray emission sources,
- optional signed-distance or occupancy fields around the hull.

Each bubble should be small enough to fit comfortably in memory and update independently.

#### Layer C — Coupling / Exchange Layer

This is the key to Option 2.

The coupling layer:

- samples world state into each local bubble,
- injects local disturbance summaries back into the world,
- manages life-cycle and scheduling of bubbles,
- prevents double-counting when bubbles overlap.

The coupling layer must exchange **compressed observables**, not raw voxel state.

---

## 3. Data exchange contract

### 3.1 World -> Local input fields

Each local MSBG bubble should receive a compact boundary/context packet.

Minimum fields:

- water surface height at bubble footprint,
- horizontal water velocity field sampled over bubble bounds,
- background wave slope / normal,
- mean water level,
- optional turbulence or wake-energy field,
- local wind and gameplay modifiers.

Optional fields:

- depth / bathymetry,
- current maps,
- nearby bubble influence masks,
- obstacle occupancy or shoreline masks.

### 3.2 Local -> World output fields

Each local bubble should export only filtered, coarse-scale quantities.

Recommended outputs:

- height disturbance field,
- momentum source or sink field,
- wake-energy field,
- foam emission mask,
- ship drag / thrust reaction summary,
- optional coarse vorticity proxy.

Important rule:

- local outputs must be **low-pass filtered** before injection into the world layer.

### 3.3 Why filtered exchange matters

Directly injecting high-frequency local detail into a coarse world grid creates:

- aliasing,
- unstable feedback,
- energy spikes,
- visual noise.

The world sim should only receive information it can actually resolve.

---

## 4. Runtime execution strategy

### 4.1 Fixed update order

A stable frame or tick order should be:

1. advance world ocean simulation,
2. gather candidate objects for local simulation,
3. create/update/destroy local MSBG bubbles,
4. sample world boundary conditions into local bubbles,
5. advance local MSBG simulations,
6. extract filtered disturbance outputs,
7. inject outputs into world accumulation buffers,
8. resolve world post-processing and rendering fields.

This order avoids direct circular dependence inside one substep.

### 4.2 Suggested time stepping

Use multi-rate stepping.

#### World solver

- lower frequency, larger domain,
- e.g. 10-30 Hz simulation rate depending on scale.

#### Local MSBG bubbles

- higher frequency near ships,
- e.g. 20-60 Hz for visual responsiveness,
- can substep if a ship is moving fast or colliding.

#### Rendering

- interpolate both world and local outputs for render frames.

### 4.3 Bubble life-cycle

A local MSBG bubble should be created only when needed.

Possible activation rules:

- object speed above threshold,
- object size above threshold,
- object visible to camera,
- object near player interest zone,
- collision or wake relevance score.

Bubble deactivation rules:

- object leaves relevance zone,
- object becomes too small or too distant,
- simulation budget exceeded,
- fallback to world-only wake representation.

### 4.4 Bubble placement

Each local bubble should move with the ship but not snap every frame.

Preferred behavior:

- bubble has a stable center and padded extents,
- ship can move inside the bubble freely until near edge,
- recenter bubble only when drift exceeds threshold,
- use state reprojection when recentring.

---

## 5. World-scale shallow-water simulation plan

### 5.1 First implementation target

The first world sim should be intentionally simple.

Recommended fields per tile:

- water height,
- horizontal velocity x,
- horizontal velocity y,
- optional wake-energy / foam transport,
- optional depth or effective depth.

### 5.2 Solver choice

Start with a robust, game-friendly shallow-water variant.

Recommended approach:

- staggered or semi-staggered 2D grid,
- explicit or semi-implicit update,
- stable damping and clamping,
- tiled domain for streaming.

Initial features:

- ambient base wave layer,
- impulse injection from ships,
- wake advection,
- simple shoreline damping.

Deferred features:

- tides,
- currents,
- storms,
- depth-varying wave refraction.

### 5.3 Tiling model

The world ocean should be divided into tiles or chunks.

Each tile stores:

- simulation fields,
- LOD information,
- dirty/update markers,
- rendering caches,
- bubble-overlap references.

This allows:

- streaming,
- culling,
- multi-threading,
- future world partitioning.

---

## 6. Local MSBG bubble simulation plan

### 6.1 First local-sim objective

Do not begin with the full fluid projection pipeline.

Instead, the first local MSBG bubble prototype should simulate only enough to prove:

- local sparse domain activation,
- moving object interaction,
- disturbance propagation,
- filtered feedback into world ocean.

### 6.2 Minimal local field set

Initial local bubble fields should be limited to:

- occupancy / obstacle field,
- local water displacement or density-like scalar,
- optional local velocity proxy,
- wake-energy scalar,
- foam source scalar.

This can be implemented with simplified local PDE updates before introducing full pressure solves.

### 6.3 Primitive support for prototype

The prototype should support only simple analytic actors:

- spheres,
- capsules,
- boxes,
- optional simple boat hull proxy.

That avoids mesh-collision complexity early.

### 6.4 Prototype test scenario

The first test should be:

- one large world ocean,
- several spheres or capsules moving through it,
- each sphere owns a local MSBG bubble,
- local bubbles generate disturbances,
- disturbances are injected into world wake fields,
- the world surface shows persistent low-frequency spreading over kilometers.

This should be the first end-to-end demo target.

---

## 7. MSBG refactoring strategy for game-engine readiness

The current MSBG code is research-oriented. It needs a substantial packaging and API cleanup phase before it becomes engine-ready.

### 7.1 Refactoring goals

Refactor MSBG into:

- a reusable library,
- deterministic runtime systems,
- explicit data ownership,
- engine-agnostic interfaces,
- budget-aware simulation components.

### 7.2 Required structural changes

#### A. Separate core library from demo code

Current demo logic should be split from core runtime.

New modules should likely be:

- `msbg_core` — data structures and math,
- `msbg_local_sim` — ship bubble simulation layer,
- `ocean_world` — shallow-water world system,
- `coupling` — exchange and filtering,
- `msbg_render_bridge` — extraction to renderable data,
- `samples` — standalone sample apps.

#### B. Introduce stable public APIs

Public API surface should be small and explicit.

Examples:

- create/destroy simulation context,
- configure world tile system,
- create/update/destroy local bubble,
- upload obstacle primitives,
- sample world boundary packet,
- run one simulation step,
- extract outputs for rendering.

#### C. Remove editor/demo assumptions

The current code includes tracing, panels, and demo-style visual hooks. These should be isolated behind optional utilities.

Needed changes:

- disable direct panel/UI dependencies by default,
- isolate file IO from runtime hot path,
- isolate debug visualization from solver code,
- replace global state where practical.

#### D. Introduce explicit memory budgeting

For game use, simulation systems need budgets.

Add budget controls for:

- max active local bubbles,
- max blocks per bubble,
- max world tiles updated per frame,
- max temporary memory,
- quality fallback thresholds.

#### E. Introduce deterministic update configuration

Game integration benefits from deterministic or near-deterministic stepping.

Needed items:

- fixed timestep API,
- reproducible seed handling,
- configurable substep count,
- strict separation of render interpolation from simulation state.

### 7.3 Target package layout

A possible package structure:

- `src/core/`
- `src/world/`
- `src/local/`
- `src/coupling/`
- `src/render/`
- `src/platform/`
- `samples/`
- `tests/`
- `docs/`

### 7.4 Threading/runtime abstraction

Current threading should be wrapped in a clearer runtime layer.

Add abstractions for:

- job execution,
- worker pools,
- per-frame task graphs,
- engine-owned scheduler integration.

This is important for Unreal and Godot integration.

---

## 8. Game engine integration considerations

## 8.1 Unreal Engine

### Strengths

- strong C++ integration,
- task graph and async systems,
- world partition / large world support,
- rendering extension options,
- mature profiling and tooling.

### Good fit

Unreal is likely the easiest first target if the local MSBG runtime remains C++ heavy.

### Integration plan

- package the solvers as a plugin,
- expose world solver and bubble manager as subsystem classes,
- feed render data into water material or custom render component,
- use async tasks for local bubble updates,
- expose tuning knobs through editor assets.

### Risks

- rendering integration complexity,
- memory management interactions,
- platform build and plugin maintenance.

## 8.2 Godot

### Strengths

- lightweight iteration,
- easier prototyping,
- simpler custom-node logic,
- good for fast research iteration.

### Good fit

Godot is a good experimental front-end if the heavy simulation remains in a native extension.

### Integration plan

- keep all heavy simulation in a GDExtension native module,
- expose high-level nodes for world ocean, ship bubbles, and debug views,
- send only coarse mesh/texture data to the engine side,
- use compute or texture update paths for rendering.

### Risks

- less mature large-scale tooling compared with Unreal,
- lower out-of-box support for some AAA pipeline needs,
- more work if many platform targets matter.

## 8.3 Other options

### Unity

Possible, but current C++-heavy code would likely need either:

- native plugin wrapping, or
- a larger rewrite.

### Custom engine

A custom engine or simulation harness is attractive for early internal development because:

- fewer engine constraints,
- faster solver iteration,
- easier profiling.

### Recommended order

1. standalone sample app,
2. Unreal plugin or native integration,
3. optional Godot prototype wrapper for fast visualization.

---

## 9. Rendering considerations

### 9.1 World surface rendering

The world solver should render through a cheap representation:

- displaced ocean mesh,
- tiled patches,
- normal map and foam overlays,
- wake texture accumulation.

### 9.2 Local bubble rendering

Local MSBG bubbles should not necessarily render as full voxels.

Preferred output products:

- local displacement decals,
- local normal perturbation maps,
- foam/spray masks,
- near-hull mesh displacement zones,
- optional debug iso-surface extraction.

### 9.3 Blending world and local visuals

A blend strategy is needed:

- world mesh gives base water shape,
- local bubbles add near-ship displacement and detail,
- foam and wake masks are layered on top,
- distance-based falloff prevents visual seams.

---

## 10. Refactoring roadmap

## Phase 0 — Documentation and architecture freeze

Deliverables:

- this execution strategy document,
- public API sketch,
- memory budget assumptions,
- target prototype scenarios.

## Phase 1 — Core cleanup

Deliverables:

- buildable core library without demo coupling,
- public headers for runtime-facing APIs,
- removal or isolation of panel/debug dependencies,
- explicit config structures.

Success criteria:

- library builds standalone,
- simple sample initializes and destroys contexts cleanly.

## Phase 2 — World shallow-water prototype

Deliverables:

- tiled world solver,
- sea height + velocity fields,
- simple wake source injection,
- debug visualizer.

Success criteria:

- kilometer-scale map runs in real time,
- impulses spread plausibly.

## Phase 3 — Local MSBG bubble prototype

Deliverables:

- one bubble around one moving primitive,
- primitive occupancy injection,
- local displacement field update,
- local-to-world disturbance export.

Success criteria:

- moving sphere creates local near-field response,
- world receives a stable wake-like signal.

## Phase 4 — Multi-bubble support

Deliverables:

- multiple independent bubble instances,
- scheduler for update budgets,
- overlap handling,
- relevance and activation logic.

Success criteria:

- several moving primitives can run simultaneously,
- stable frame time under budget constraints.

## Phase 5 — Engine integration layer

Deliverables:

- Unreal plugin or standalone rendering bridge,
- debug tools,
- in-editor controls,
- data extraction for materials/meshes.

Success criteria:

- simple scene with moving primitives in a large ocean map,
- local detail visible around each object.

## Phase 6 — Ship-specific behavior

Deliverables:

- hull proxy support,
- thrust / rudder disturbance sources,
- wake shaping parameters,
- foam/spray heuristics.

Success criteria:

- basic ship classes produce visually distinct wakes.

---

## 11. Minimal prototype implementation target

### 11.1 The exact target demo

A super-simple proof-of-concept should include:

- an ocean area covering kilometers,
- a coarse world shallow-water grid,
- 8-32 moving spheres or capsules,
- one local MSBG bubble per object,
- local disturbance generation,
- low-pass injection into the world sim,
- world wake propagation,
- rendered ocean mesh with visible disturbance trails.

### 11.2 Why spheres first

Spheres remove uncertainty from:

- hull meshing,
- collision input,
- complex occupancy generation,
- ship control logic.

This keeps focus on the coupling architecture.

### 11.3 Prototype metrics to track

Track at minimum:

- world solver time,
- average local bubble time,
- active block count per bubble,
- total memory use,
- bubble creation/destruction churn,
- coupling transfer time,
- render extraction time.

---

## 12. Parallelism and scheduling plan

### 12.1 Job hierarchy

Parallelism should be exploited at three levels:

- world-tile updates,
- local-bubble updates,
- internal per-bubble block-level parallelism.

### 12.2 Scheduling policy

Recommended scheduler priorities:

1. visible/near-player bubbles,
2. high-speed or high-impact bubbles,
3. world tiles near relevant activity,
4. distant low-priority bubbles on reduced frequency.

### 12.3 Budget fallback system

If frame budget is exceeded, degrade in this order:

1. reduce local bubble update frequency,
2. reduce number of active bubbles,
3. shrink bubble extents,
4. reduce world tile update frequency,
5. fall back to wake-only impostors for distant objects.

---

## 13. Key technical risks

### 13.1 Coupling instability

Risk:

- local bubbles injecting too much high-frequency energy into world sim.

Mitigation:

- low-pass filtering,
- clamped source injection,
- decoupled substep timing,
- conservative feedback strength.

### 13.2 Memory growth

Risk:

- too many simultaneous bubbles,
- large bubble extents,
- fragmented active regions.

Mitigation:

- hard budgets,
- relevance-based activation,
- pooled allocations,
- block-count telemetry.

### 13.3 Engine integration friction

Risk:

- solver assumes standalone ownership and timing.

Mitigation:

- strict API boundary,
- engine-agnostic runtime module,
- no direct renderer/UI calls inside core solver.

### 13.4 Overengineering too early

Risk:

- building full 3D physically rich interaction before proving coupling.

Mitigation:

- prototype with spheres and minimal local scalar fields first.

---

## 14. Recommended immediate next steps

1. freeze Option 2 architecture and terminology,
2. split demo and solver code into core/runtime/sample layers,
3. build a standalone shallow-water world prototype,
4. define a `LocalBubbleInput` and `LocalBubbleOutput` data contract,
5. implement one MSBG local bubble driven by a sphere primitive,
6. implement filtered local-to-world wake injection,
7. create a simple viewer scene showing several spheres crossing a kilometer-scale ocean.

---

## 15. Final recommendation

The best path is to treat the current MSBG project as the seed of a **local high-detail simulation module**, not the full world solver.

The world should stay cheap and broad.
The local bubbles should stay sparse and detailed.
The exchange should stay compressed and filtered.

That combination is the most realistic way to make this codebase game-engine ready for a naval RTS while preserving the strengths of MSBG.
