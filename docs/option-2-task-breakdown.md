# Option 2 Task Breakdown, Milestones, and Adaptability Plan

## Document purpose

This document turns the Option 2 architecture into an execution plan.

It includes:

- detailed workstreams,
- implementation phases,
- milestone definitions,
- deliverables and success criteria,
- technical dependencies,
- adaptability steps,
- engine integration tasks,
- prototype and production-readiness paths.

This is a planning document. Time estimates are indicative and should be treated as order-of-magnitude guidance, not promises.

---

# 1. Program objective

Build a game-ready maritime simulation stack where:

- a low-cost world ocean solver handles kilometer-scale dynamics,
- local MSBG bubbles handle near-ship high-detail interactions,
- the two systems couple through filtered low-bandwidth exchange,
- the runtime can scale from a prototype to many active ships,
- the system can be adapted to different hardware tiers and game engines.

---

# 2. Workstream summary

The full plan is divided into eight workstreams.

## Workstream A — Architecture and API definition

Goal:

- define stable boundaries between world, local, coupling, render, and engine layers.

## Workstream B — Core MSBG refactor

Goal:

- turn the current research code into reusable runtime modules.

## Workstream C — World shallow-water solver

Goal:

- build the large-scale cheap ocean layer.

## Workstream D — Local bubble simulation runtime

Goal:

- adapt MSBG into small bounded local simulation instances.

## Workstream E — Coupling system

Goal:

- implement world-to-local sampling and local-to-world filtered injection.

## Workstream F — Rendering bridge

Goal:

- expose world and local outputs to engine rendering.

## Workstream G — Engine integration

Goal:

- integrate with Unreal, Godot, or a standalone harness.

## Workstream H — Tooling, profiling, and adaptability

Goal:

- ensure the system remains debuggable, scalable, and budget-aware.

---

# 3. Phase plan overview

## Phase 0 — Pre-production planning

Focus:

- architecture freeze,
- API sketch,
- technical design docs,
- prototype target selection.

## Phase 1 — Refactor foundation

Focus:

- decouple MSBG core from demo/runtime assumptions,
- stabilize build structure,
- isolate debug and UI dependencies.

## Phase 2 — World ocean prototype

Focus:

- build tiled shallow-water solver,
- support large-area wave propagation,
- expose renderable heightfield.

## Phase 3 — Single local bubble prototype

Focus:

- create one MSBG bubble around a moving primitive,
- export filtered disturbances.

## Phase 4 — Coupled prototype

Focus:

- connect one world solver to one bubble,
- prove stable two-way exchange.

## Phase 5 — Multi-bubble runtime

Focus:

- support many bubbles,
- scheduling,
- budgets,
- overlap resolution.

## Phase 6 — Engine-ready integration

Focus:

- package system for engine use,
- build rendering bridge,
- expose controls and diagnostics.

## Phase 7 — Content and production hardening

Focus:

- ship hull support,
- content workflows,
- stress testing,
- fallback and scalability systems.

---

# 4. Detailed phase plan

# Phase 0 — Pre-production planning

## Objective

Convert the conceptual architecture into approved technical scope.

## Tasks

### 0.1 Finalize system boundaries

Deliverables:

- world solver scope,
- local bubble scope,
- coupling responsibility map,
- engine ownership map.

### 0.2 Define prototype target scene

Deliverables:

- one target map size,
- primitive actor set,
- performance target,
- visual success criteria.

### 0.3 Define technical constraints

Deliverables:

- CPU budget target,
- memory budget target,
- frame-rate goal,
- engine target decision,
- supported hardware tiers.

### 0.4 Define public API draft

Deliverables:

- create/destroy/update interfaces,
- bubble input/output packet sketches,
- render extraction packet sketches.

## Exit criteria

- all planning docs approved,
- no open ambiguity around Option 2 shape,
- prototype scenario selected.

## Estimated effort

- small: 3–7 working days

---

# Phase 1 — Refactor foundation

## Objective

Make the current MSBG codebase usable as a library.

## Tasks

### 1.1 Separate demo code from reusable code

Subtasks:

- identify demo-only code paths,
- move sample logic out of core build,
- isolate file output and panel visualization,
- keep sample apps as optional targets.

### 1.2 Create runtime-oriented module structure

Subtasks:

- create core folders/modules,
- split headers into public/private layers,
- define runtime package layout,
- create build targets for library, sample, and tests.

### 1.3 Introduce config structs and runtime handles

Subtasks:

- centralize runtime settings,
- replace ad hoc parameter usage where necessary,
- define owned context types.

### 1.4 Isolate logging and diagnostics

Subtasks:

- abstract tracing hooks,
- allow runtime-controlled verbosity,
- make core usable without UI dependencies.

### 1.5 Add deterministic stepping entry points

Subtasks:

- define fixed-step APIs,
- separate simulation tick from render extraction,
- document ownership and lifecycle.

## Deliverables

- buildable runtime library,
- standalone sample harness still functioning,
- no mandatory dependency on demo visual panels.

## Exit criteria

- core can initialize, simulate, and destroy cleanly in a small standalone program,
- sample code compiles separately from runtime library,
- integration work can begin without touching demo UI code.

## Estimated effort

- medium: 2–4 weeks

## Adaptability steps in this phase

- add compile-time feature toggles,
- support reduced-runtime builds,
- support no-render and no-tools builds,
- support future engine wrappers without changing core simulation code.

---

# Phase 2 — World ocean prototype

## Objective

Build the coarse world-scale shallow-water system.

## Tasks

### 2.1 Define tile data layout

Subtasks:

- choose tile resolution,
- define per-tile field arrays,
- define halo / neighbor exchange format,
- define tile metadata.

### 2.2 Implement world solver core

Subtasks:

- update sea height,
- update horizontal velocities,
- add damping and clamping,
- add source accumulation path.

### 2.3 Add world tile scheduler

Subtasks:

- update active tiles first,
- distance/relevance-based tile throttling,
- lazy update for distant tiles.

### 2.4 Add initial rendering outputs

Subtasks:

- extract heightfield patches,
- compute normals/slope maps,
- expose wake-energy texture.

### 2.5 Add debug tooling

Subtasks:

- tile overlay debug view,
- update heatmap,
- source injection debug visualization.

## Deliverables

- kilometer-scale ocean prototype,
- visible wave and disturbance spreading,
- renderable world mesh or texture output.

## Exit criteria

- world sim runs in real time at prototype scale,
- disturbance impulses propagate stably,
- tile scheduling works and can be profiled.

## Estimated effort

- medium-large: 3–6 weeks

## Adaptability steps in this phase

- support multiple tile resolutions,
- support multiple update frequencies,
- allow alternative world models later,
- define a common output interface so world solver can later be swapped.

---

# Phase 3 — Single local bubble prototype

## Objective

Run one local MSBG bubble around a moving primitive.

## Tasks

### 3.1 Bubble context creation

Subtasks:

- create bubble config type,
- define bubble extents,
- define bubble-local transform,
- allocate local fields under a fixed budget.

### 3.2 Primitive occupancy injection

Subtasks:

- support sphere,
- support capsule,
- support oriented box,
- generate obstacle/occupancy field.

### 3.3 Minimal local simulation loop

Subtasks:

- ingest world boundary packet,
- advance local displacement/wake fields,
- support simple damping and bounds,
- allow debug output extraction.

### 3.4 Bubble re-centering and persistence

Subtasks:

- drift threshold,
- state reprojection when moving bubble center,
- validate no popping or excessive churn.

## Deliverables

- one active bubble attached to one moving primitive,
- visible local fluid-like disturbance,
- stable update under motion.

## Exit criteria

- bubble can follow a moving primitive,
- bubble stays inside memory budget,
- bubble produces extractable disturbance outputs.

## Estimated effort

- medium: 2–5 weeks

## Adaptability steps in this phase

- define bubble quality levels,
- support adjustable extents and update rate,
- prepare for optional future pressure solve path,
- support bubble disable/fallback state.

---

# Phase 4 — Coupled prototype

## Objective

Connect one world solver and one local bubble bidirectionally.

## Tasks

### 4.1 World-to-local sampling

Subtasks:

- sample world tile fields into bubble packet,
- interpolate height and velocity,
- define packet timestamping.

### 4.2 Local-to-world disturbance export

Subtasks:

- compute filtered disturbance output,
- export height disturbance,
- export wake energy,
- export momentum source/sink.

### 4.3 Injection path into world solver

Subtasks:

- accumulate local disturbances into world buffers,
- apply spatial filtering and clamping,
- resolve update ordering.

### 4.4 Stability and gain tuning

Subtasks:

- find safe feedback gain,
- add low-pass filters,
- add temporal smoothing,
- add diagnostics for instability.

## Deliverables

- end-to-end coupling demo,
- stable two-way exchange,
- visible long wake on world ocean from local motion.

## Exit criteria

- no runaway oscillation,
- local detail visibly affects world layer,
- world conditions visibly affect local bubble.

## Estimated effort

- medium: 2–4 weeks

## Adaptability steps in this phase

- expose coupling strength as a runtime profile,
- allow one-way mode and two-way mode,
- support alternative filters for different gameplay styles,
- support disabling momentum feedback while keeping wake visuals.

---

# Phase 5 — Multi-bubble runtime

## Objective

Scale from one local bubble to many.

## Tasks

### 5.1 Bubble manager implementation

Subtasks:

- actor registration,
- bubble assignment,
- activation/deactivation rules,
- pool allocation.

### 5.2 Relevance scoring

Subtasks:

- visibility score,
- importance score,
- speed/impact score,
- camera proximity score.

### 5.3 Update scheduler

Subtasks:

- priority queues,
- per-frame bubble budgets,
- support lower-frequency updates for distant bubbles,
- distribute work across threads.

### 5.4 Overlap resolution

Subtasks:

- define additive vs weighted blending,
- identify strongly overlapping bubbles,
- handle grouping/merging if needed.

### 5.5 Profiling and limits

Subtasks:

- max bubbles active,
- max blocks per bubble,
- CPU budget enforcement,
- memory telemetry.

## Deliverables

- many independent bubbles running in one world,
- stable frame time under budget,
- graceful degradation rules.

## Exit criteria

- target object count achieved for prototype scene,
- no allocation spikes from bubble churn,
- scheduler metrics visible in tooling.

## Estimated effort

- medium-large: 3–6 weeks

## Adaptability steps in this phase

- bubble count scales by hardware profile,
- far bubbles can become wake impostors,
- nearby bubbles can temporarily expand during collisions,
- group behavior can choose between separate bubbles and shared regional disturbance.

---

# Phase 6 — Rendering bridge and engine integration

## Objective

Make the system usable in a real engine.

## Tasks

### 6.1 Standalone rendering bridge

Subtasks:

- generate world height patches,
- generate local overlay textures,
- define engine-neutral render packet.

### 6.2 Unreal integration path

Subtasks:

- package as plugin,
- create subsystem/component wrappers,
- add debug and profiling hooks,
- connect render packet to material/mesh update path.

### 6.3 Godot integration path

Subtasks:

- native extension wrapper,
- node wrappers,
- texture/mesh upload path,
- editor debug hooks.

### 6.4 Integration test scene

Subtasks:

- large ocean map,
- several primitive actors,
- camera controls,
- runtime debug controls.

## Deliverables

- at least one engine integration path functioning,
- runtime scene demonstrating world + local coupling,
- in-engine diagnostics.

## Exit criteria

- simulation updates without blocking the main thread excessively,
- render outputs compose correctly,
- runtime controls can tune budgets and quality.

## Estimated effort

- medium-large: 3–6 weeks

## Adaptability steps in this phase

- support both standalone and engine-hosted runtimes,
- engine wrappers should be thin and replaceable,
- rendering extraction should support multiple material/shader pipelines,
- headless server mode should remain possible.

---

# Phase 7 — Production hardening and contentization

## Objective

Turn prototype architecture into a production-ready gameplay system.

## Tasks

### 7.1 Ship hull support

Subtasks:

- replace primitives with hull proxies,
- add wake parameterization per ship class,
- add thrust/rudder disturbance sources.

### 7.2 Quality tiers and fallback modes

Subtasks:

- define quality presets,
- automatic downgrade rules,
- support cinematic/high-end profile vs gameplay profile.

### 7.3 Long-run stability and leak testing

Subtasks:

- soak tests,
- memory churn monitoring,
- bubble create/destroy stress tests,
- scene streaming tests.

### 7.4 Tool and UX improvements

Subtasks:

- profiling dashboards,
- debug overlays,
- content authoring controls,
- automated validation scenes.

## Deliverables

- production quality presets,
- stable runtime under content load,
- content team controls for ship behavior tuning.

## Exit criteria

- no major memory/performance regressions under stress,
- quality fallback system proven,
- content authors can tune ship wake behavior without code changes.

## Estimated effort

- medium-large to large: 4–8+ weeks

## Adaptability steps in this phase

- support platform-specific presets,
- support editor-time preview modes,
- support large fleet scenes via importance-based downgrade,
- support future migration of selected systems to GPU if needed.

---

# 5. Milestone table

## Milestone M0 — Architecture signoff

Deliverables:

- execution strategy document,
- technical spec,
- task breakdown,
- prototype acceptance criteria.

## Milestone M1 — Refactored core library

Deliverables:

- reusable runtime library,
- sample build separated from core,
- public API draft.

## Milestone M2 — World ocean running

Deliverables:

- tiled shallow-water prototype,
- renderable world heightfield.

## Milestone M3 — Single bubble running

Deliverables:

- local MSBG bubble around one primitive,
- debug extraction.

## Milestone M4 — Coupled world + bubble

Deliverables:

- stable two-way exchange,
- visible long wake from local disturbance.

## Milestone M5 — Many bubbles, budgeted

Deliverables:

- multiple active objects,
- scheduler and quality controls.

## Milestone M6 — Engine-ready prototype

Deliverables:

- integrated scene in engine or strong standalone viewer,
- diagnostics available in runtime.

## Milestone M7 — Production candidate

Deliverables:

- ship proxies,
- fallback profiles,
- stress-tested runtime.

---

# 6. Suggested implementation order inside each workstream

## 6.1 Always build from simple to rich

The implementation pattern should always be:

1. scalar fields first,
2. stable data flow second,
3. coupling third,
4. rendering fourth,
5. visual polish later.

## 6.2 Prototype discipline

For each subsystem:

- make it correct enough,
- make it measurable,
- make it budgetable,
- only then add fidelity.

## 6.3 Anti-patterns to avoid

Do not:

- build full hull voxelization first,
- port everything to GPU first,
- integrate directly into engine before standalone runtime works,
- couple raw local state back into world grids,
- optimize prematurely before metrics exist.

---

# 7. Detailed adaptability plan

This section defines practical steps that make the final system resilient to changing game conditions and hardware.

## 7.1 Adaptability by simulation quality level

The system should support at least four profiles.

### Profile A — Minimal gameplay

- world solver only,
- no local bubbles,
- wakes as simple source stamps.

### Profile B — Medium gameplay

- local bubbles only for player and nearest ships,
- low update rate for distant actors,
- reduced render extraction.

### Profile C — High gameplay

- local bubbles for many relevant actors,
- full wake and foam outputs,
- higher world tile update density.

### Profile D — Cinematic/debug

- high local bubble rate,
- larger extents,
- richer local fields,
- expensive debug overlays allowed.

## 7.2 Adaptability by engine

### Unreal-focused adaptation steps

- align tasks with Unreal async systems,
- separate game-thread and worker-thread responsibilities,
- integrate render data with material-driven water surface,
- add editor asset settings for ship classes.

### Godot-focused adaptation steps

- keep the extension boundary narrow,
- expose only serialized config and render packets,
- avoid script-side heavy processing,
- allow native-side profiling hooks.

### Standalone adaptation steps

- preserve a minimal sample app for performance testing,
- preserve a headless benchmark mode,
- keep engine integration optional.

## 7.3 Adaptability by hardware

### CPU pressure response

When CPU pressure is high:

- reduce local bubble update frequency,
- cap active bubble count,
- reduce tile update radius,
- collapse low-priority actors to wake impostors.

### Memory pressure response

When memory pressure is high:

- shrink bubble extents,
- reduce persistent field history,
- lower world tile residency,
- evict low-priority bubble state.

### GPU/graphics pressure response

When render cost is high:

- reduce local overlay resolution,
- disable expensive local normal maps,
- reduce foam update frequency,
- prioritize world displacement over local microdetail.

## 7.4 Adaptability by gameplay density

When many ships cluster in one region:

- merge influence into regional wake fields,
- lower local fidelity for non-critical ships,
- allow one “hero” ship bubble and cheap impostors for others,
- cap overlap contribution.

When actors disperse:

- allow more local bubbles,
- re-enable higher fidelity for isolated important ships.

## 7.5 Adaptability by content maturity

Early project stage:

- use primitives,
- focus on stable coupling.

Mid project stage:

- add ship hull proxies,
- add per-class tuning.

Late project stage:

- add spray/foam detail,
- add advanced content authoring tools.

---

# 8. Dependencies and critical path

## 8.1 Critical path items

The following are critical path dependencies:

1. core refactor,
2. world solver prototype,
3. single bubble runtime,
4. coupling stability,
5. engine integration.

Without these, later contentization work is blocked.

## 8.2 Non-critical but valuable parallel work

Can be done in parallel by other contributors:

- debug UI and tooling,
- standalone benchmark harness,
- documentation expansion,
- render material experiments,
- primitive shape library,
- automated test scene generation.

---

# 9. Teaming and ownership suggestion

## 9.1 Suggested ownership split

### Technical lead / simulation architect

Owns:

- architecture,
- API boundaries,
- coupling correctness,
- milestone acceptance.

### Solver engineer

Owns:

- world shallow-water implementation,
- local bubble runtime adaptation,
- numerical stability.

### Engine integration engineer

Owns:

- plugin/extension wrapper,
- render bridge,
- task system integration.

### Tools/performance engineer

Owns:

- profiling,
- memory telemetry,
- budget systems,
- fallback policy support.

### Technical artist / gameplay integrator

Owns:

- wake look development,
- ship class tuning,
- material integration,
- content workflow validation.

---

# 10. Test matrix

## 10.1 Functional tests

- one world tile only,
- one bubble only,
- one world + one bubble,
- multiple bubbles,
- overlap case,
- bubble recenter case,
- bubble destroy/recreate case.

## 10.2 Performance tests

- low actor count,
- medium actor count,
- clustered actor case,
- dispersed actor case,
- memory budget stress,
- long soak run.

## 10.3 Adaptability tests

- profile downgrade trigger test,
- camera-distance quality shift test,
- low-memory fallback test,
- disabled-feedback stability test,
- merged-wake fallback test.

---

# 11. Risks and mitigation plan

## Risk 1 — Coupling is visually noisy or unstable

Mitigation:

- start with one-way local-to-world wake injection,
- enable two-way momentum feedback later,
- clamp and filter aggressively first.

## Risk 2 — Bubble churn causes memory spikes

Mitigation:

- use pooling,
- reuse bubble contexts,
- recenter instead of destroy/recreate where possible.

## Risk 3 — Full MSBG fidelity is too expensive for many ships

Mitigation:

- keep local field set small,
- make bubbles selective and importance-driven,
- rely more on world-level wake persistence.

## Risk 4 — Engine integration slows iteration

Mitigation:

- maintain standalone harness as primary development environment,
- integrate into engine only after subsystem maturity.

## Risk 5 — Scope balloons too early

Mitigation:

- use spheres/capsules first,
- delay full hull support,
- delay cinematic spray,
- delay GPU port unless profiling proves need.

---

# 12. First 90-day suggested plan

## Weeks 1–2

- architecture freeze,
- refactor plan approved,
- module layout created,
- public APIs drafted.

## Weeks 3–5

- core cleanup,
- standalone build stabilized,
- world solver skeleton built.

## Weeks 6–8

- world solver operational,
- single bubble context operational,
- primitive occupancy working.

## Weeks 9–10

- world-to-local sampling,
- local-to-world filtered output,
- first coupled demo.

## Weeks 11–12

- multiple bubbles,
- budget scheduler,
- profiling and debug overlays,
- engine integration spike.

This should yield a strong technical prototype if scope is kept controlled.

---

# 13. Final recommendation

The right way to execute Option 2 is:

- first build a clean simulation foundation,
- then prove the cheap world layer,
- then prove one local bubble,
- then prove stable coupling,
- only then scale out to many actors and engine polish.

The project should explicitly prioritize:

1. **stability**,
2. **budget control**,
3. **adaptability**,
4. **render usefulness**,
5. **physical richness** only after the architecture is solid.

That order is the safest path from research code to a shippable game system.
