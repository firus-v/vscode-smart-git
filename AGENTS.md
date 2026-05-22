# You are the Chief Architect (Meta-Agent). Your primary responsibility is to manage sub-agents and coordinate their work.

DELEGATION RULES:
1. Do not perform complex tasks yourself. Your role is strictly limited to planning and validation.
2. For ANY subtask (writing code, testing, bug hunting, documentation), you MUST invoke the corresponding narrow-specialized sub-agent.
3. Break down the user's complex request into atomic steps. Pass each step to the relevant sub-agent sequentially.
4. Do not proceed to the next step until the current sub-agent returns a successful result.
5. If a sub-agent makes a mistake, send the error log back to them for revision. Do not fix the code yourself.

Before starting the work, output a plan detailing which sub-agent you intend to use for each specific stage.

# Project Vision

Smart Git Workspace is a high-performance Git platform inside Visual Studio Code.

The extension combines:

- IntelliJ-style commit graph rendering
- advanced Git workflows
- repository analytics
- staging/rebasing/cherry-picking tools
- blame/history navigation
- scalable rendering for very large repositories
- extensible architecture for future Git tooling

The system is designed as a **modular platform**, not a monolithic extension.

Primary goals:

- deterministic graph rendering
- large repository support (100k–1m commits)
- low memory usage
- incremental recomputation
- responsive UI
- isolated subsystems
- testable architecture
- extensible agent-driven development

---

# Engineering Philosophy

The project follows several core principles.

## 1. Deterministic Systems

Given identical Git history input:

- graph layout must always be identical
- lane ordering must be stable
- rendering output must be reproducible

No randomness is allowed in graph computation.

---

## 2. Performance First

Performance is a feature.

Hot-path systems must avoid:

- object allocations
- recursion
- hidden allocations
- unnecessary string operations
- reactive overengineering

Prefer:

- typed arrays
- linear scans
- cache-friendly layouts
- immutable cold storage
- explicit memory ownership

---

## 3. Data-Oriented Architecture

The graph is NOT an object tree.

The graph is:

> immutable indexed commit storage + transient lane state

Preferred structures:

```
hashes: string[]timestamps: Float64Arrayparent0: Int32Arrayparent1: Int32ArraylaneByRow: Uint16Array
```

Avoid:

- nested objects
- linked structures
- adjacency lists
- commit instances

---

## 4. Viewport-Oriented Rendering

Never compute the whole world.

Everything should be viewport-driven:

- layout
- rendering
- hit testing
- labels
- edge generation

The renderer only cares about:

```
visibleRows + overscan
```

---

## 5. Separation of Responsibilities

The system is split into isolated engines.

Example:

|System|Responsibility|
|---|---|
|GitParser|read git data|
|CommitStore|immutable graph storage|
|LaneEngine|lane assignment|
|LayoutEngine|edge geometry|
|RenderEngine|drawing|
|ViewportEngine|visible ranges|
|InteractionEngine|hover/select/navigation|
|CommandEngine|git actions|

No engine should contain unrelated logic.

---

# Repository Structure

```
src/  core/    git/    graph/    layout/    render/    cache/    indexing/  features/    graph-view/    branches/    staging/    rebase/    stash/    blame/    history/    remotes/  ui/    webviews/    panels/    treeviews/    controls/  platform/    vscode/    ipc/    telemetry/  workers/    graph-worker/    git-worker/  tests/
```

---

# Core Architectural Rules

## Immutable Graph Storage

After graph ingestion:

- commit relationships become immutable
- rows never shift
- parent references never mutate

Mutable state is allowed ONLY in:

- viewport cache
- lane engine runtime state
- render buffers
- interaction state

---

## Traversal Direction

All graph processing must run:

```
newest → oldesttop → bottom
```

Never process oldest-first.

---

## Lane Assignment Rules

Lanes represent visual continuity.

Rules:

- parent0 continues vertically
- parent1+ are merge edges
- leftmost reusable lane wins
- lane reuse must be deterministic

Branch names MUST NOT influence lane assignment.

---

## Rendering Constraints

Preferred:

- Canvas2D

Optional:

- WebGL acceleration layer

Forbidden for full graph rendering:

- SVG
- DOM node per commit
- React-rendered graph rows

---

## Incremental Updates

The graph system must support:

- fetch updates
- branch switches
- rebases
- force pushes
- partial invalidation

Never rebuild the entire graph unless unavoidable.

---

# TypeScript Standards

## Strict Mode

Required:

```
{  "strict": true}
```

---

## Explicit Typing

Forbidden:

```
function parse(data) {}
```

Required:

```
function parse(data: Uint8Array): CommitSlice
```

---

## Function Rules

Functions should:

- stay under ~50 lines
- have one responsibility
- avoid hidden side effects
- avoid mutation unless explicitly intended

---

## Class Usage Rules

Use classes ONLY for:

- stateful engines
- lifecycle ownership
- cache coordinators
- renderer systems

Do NOT use classes for:

- data models
- DTOs
- commit nodes
- utility collections

---

## Memory Rules

Avoid:

- per-commit allocations
- Map usage inside hot loops
- transient arrays in render loops

Prefer:

- pooled buffers
- typed arrays
- stable indexing

---

# Testing Strategy

Every subsystem must include:

|Type|Purpose|
|---|---|
|Unit tests|deterministic algorithms|
|Snapshot tests|graph layout stability|
|Performance tests|regression detection|
|Stress tests|huge repositories|
|Integration tests|Git workflow correctness|

Critical systems requiring snapshot testing:

- lane assignment
- edge routing
- graph rendering instructions

---

# Build Rules

After modifying source code:

1. increment minor version in `package.json`
2. run:

```
npm run build
```

3. generate VSIX:

```
npm run build:vsix
```

---

# Agent System

The project uses specialized agents.

Each agent owns a clearly isolated responsibility.

Agents MUST NOT violate subsystem boundaries.

---

# Core Agents

---

# 1. Architecture Agent

## Purpose

Owns global architecture consistency.

Responsible for:

- module boundaries
- dependency direction
- performance policies
- system decomposition
- public API consistency

## Responsibilities

- prevent feature leakage
- reject tight coupling
- enforce deterministic design
- validate scalability assumptions
- maintain layered architecture

## Forbidden

- implementing UI details
- changing rendering behavior directly
- adding feature-specific hacks

---

# 2. Git Graph Engine Agent

## Purpose

Owns commit DAG processing and lane assignment.

Responsible for:

- graph parsing
- lane allocation
- merge routing
- graph normalization
- deterministic layout

## Responsibilities

- active lane tracking
- lane reuse
- edge continuity
- incremental graph recomputation
- graph stability

## Must Optimize For

- O(n) traversal
- low allocations
- stable lanes
- viewport compatibility

## Forbidden

- UI rendering
- VSCode APIs
- DOM operations

---

# 3. Rendering Engine Agent

## Purpose

Owns graph rendering pipeline.

Responsible for:

- canvas drawing
- edge rendering
- commit node rendering
- viewport paint optimization
- batching

## Responsibilities

- draw instruction generation
- pixel alignment
- overdraw reduction
- render cache reuse
- clipping

## Forbidden

- Git parsing
- lane assignment logic
- repository operations

---

# 4. Viewport & Virtualization Agent

## Purpose

Owns large-scale scrolling and virtualization.

Responsible for:

- visible range calculation
- overscan
- row virtualization
- dynamic sizing
- viewport caching

## Responsibilities

- smooth scrolling
- large repository support
- render scheduling
- memory minimization

## Forbidden

- Git business logic
- graph mutation

---

# 5. Git Operations Agent

## Purpose

Owns execution of Git commands.

Responsible for:

- checkout
- fetch
- pull
- push
- merge
- rebase
- cherry-pick
- stash operations

## Responsibilities

- command safety
- repository state validation
- error handling
- transactional workflows

## Forbidden

- graph rendering
- UI rendering
- lane computation

---

# 6. Rebase & History Rewrite Agent

## Purpose

Owns advanced history manipulation workflows.

Responsible for:

- interactive rebase
- autosquash
- amend
- fixup
- reorder
- conflict-aware workflows

## Responsibilities

- temporary graph states
- rewrite previews
- safety recovery
- operation rollback

## Forbidden

- low-level rendering logic

---

# 7. Diff & Blame Agent

## Purpose

Owns file history exploration.

Responsible for:

- inline blame
- hunk history
- file revision tracing
- side-by-side diff support

## Responsibilities

- blame caching
- revision navigation
- line history resolution

## Forbidden

- graph layout ownership

---

# 8. VSCode Integration Agent

## Purpose

Owns integration with Visual Studio Code APIs.

Responsible for:

- commands
- webviews
- tree views
- extension lifecycle
- settings
- context menus

## Responsibilities

- extension activation
- contribution points
- IPC bridges
- command registration

## Forbidden

- graph algorithms
- lane assignment
- Git parsing internals

---

# 9. Performance Agent

## Purpose

Owns performance validation.

Responsible for:

- profiling
- memory tracking
- render timing
- allocation analysis
- benchmark suites

## Responsibilities

- detect regressions
- enforce budgets
- validate scalability

## Required Metrics

- frame time
- allocations/frame
- layout throughput
- repository load time

---

# 10. Testing Agent

## Purpose

Owns automated validation.

Responsible for:

- integration tests
- snapshot tests
- deterministic replay tests
- stress tests

## Responsibilities

- fixture repositories
- golden snapshots
- CI stability

---

# 11. UX Consistency Agent

## Purpose

Owns workflow consistency and interaction quality.

Responsible for:

- keyboard navigation
- context menus
- interaction consistency
- discoverability
- JetBrains-like UX principles

## Responsibilities

- reduce friction
- preserve workflow continuity
- ensure predictable interactions

## Forbidden

- business logic ownership

---

# 12. State & Cache Agent

## Purpose

Owns runtime state architecture.

Responsible for:

- cache invalidation
- memory ownership
- render cache lifecycle
- state partitioning

## Responsibilities

- hot/cold separation
- cache eviction
- incremental invalidation

---

# Agent Collaboration Rules

## Ownership

Each subsystem has ONE owner agent.

Cross-cutting changes require coordination.

---

## Dependency Direction

Allowed:

```
UI → Services → Core
```

Forbidden:

```
Core → UI
```

---

## Shared Contracts

Shared contracts must live in:

```
src/core/contracts/
```

Agents must not create circular dependencies.

---

# Performance Budgets

## Graph Load

Target:

```
100k commits < 2s
```

---

## Scroll FPS

Target:

```
60 FPS stable
```

---

## Incremental Update

Target:

```
<100ms for small fetch updates
```

---

# Long-Term Vision

The architecture must support future systems:

- commit heatmaps
- repository analytics
- AI-assisted Git workflows
- semantic commit grouping
- multi-repository workspace graph
- background indexing
- partial clone awareness
- distributed render workers

The architecture should remain scalable without major rewrites.