# Perception-Implementation Pattern Library

Concrete mappings from felt situations through perceptual requirements to computational approaches. Each pattern begins in the experiential reality of the person using it, then moves to implementation.

**Quick Index — match your situation:**

| Pattern | Signs | Core felt quality |
|---------|-------|-------------------|
| Peripheral Monitoring | Track changing state without focal attention | Vigilance |
| Spatial Navigation | Navigate relationships, structures, networks | Wayfinding |
| Progressive Constraint | Narrow large possibility space iteratively | Hunting with growing clarity |
| Model Building | Learn system behavior, not execute procedures | Discovery with caution |
| Real-Time Collaboration | Multiple people constructing shared understanding | Joint attention |
| Data-Dense Display | Maintain awareness across many variables | Stewardship |
| Form Input | Structured data entry toward a goal | Transaction |

---

## Peripheral Monitoring

**When**: User needs ambient awareness of changing state without focal attention

**Felt Situation**: Vigilance — sustained low-level attention, a background readiness to respond. The user is doing something else (writing, analyzing, planning) while monitoring happens in the margins of awareness. The emotional ground-tone is calm confidence when things are normal, with the capacity for immediate alertness when something changes. Think of a parent working while a child plays — most of the time attention is elsewhere, but the monitoring channel never turns off.

**Atmosphere**: Calm at baseline. Signals should emerge from calm, not compete within noise. The monitoring interface should be the quietest thing in the room when everything is fine, and the most vivid thing when something isn't. This means the baseline visual state carries almost no visual energy — desaturated, still, recessive. Signal states carry proportional energy — amber pulses gently, red demands attention.

**Perceptual Reality**:
- Peripheral vision detects motion, color change, appearance/disappearance
- Cannot read text or parse symbols peripherally
- Attention automatically drawn to unexpected changes
- ~20° from fixation = functional periphery

**Living Structure**:
- The monitoring indicators are *not* strong centers — they're background. The user's primary task is the strong center. Indicators serve the primary task by staying quiet until needed.
- The boundary between monitoring region and working region should be active — a zone that belongs to both. Not a hard frame around status indicators but a gradient of attention.
- The void around indicators is positive — it's the calm field that makes signals visible. Don't fill it.

**Data Structure**:
```typescript
type SystemHealth = 'nominal' | 'warning' | 'critical';
// Discrete states, not continuous values
// Each state maps to distinct visual treatment
// The discreteness IS the design — continuous would require reading
```

**Rendering**:
```svelte
<!-- Bad: Requires reading -->
<span class="status-text">{status}</span>

<!-- Good: Peripherally detectable, atmospherically appropriate -->
<div
  class="status-indicator"
  class:nominal={status === 'nominal'}
  class:warning={status === 'warning'}
  class:critical={status === 'critical'}
/>

<style>
  .status-indicator {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    transition: background-color 300ms ease-out;
    /* Baseline: quiet. Almost invisible when nominal. */
  }

  .nominal {
    background: oklch(0.55 0.08 145);
    /* Desaturated, still — present but not pulling attention */
  }

  .warning {
    background: oklch(0.75 0.18 70);
    animation: breathe 3s ease-in-out infinite;
    /* Slow pulse — "be aware" not "react now" */
    /* Named 'breathe' not 'pulse' — the rhythm should feel organic */
  }

  .critical {
    background: oklch(0.65 0.25 25);
    animation: alert 0.8s ease-in-out infinite;
    /* Faster — urgency proportional to frequency */
    /* But still eased, not mechanical. A heartbeat, not a siren. */
  }

  @keyframes breathe {
    0%, 100% { opacity: 0.7; transform: scale(1); }
    50% { opacity: 1; transform: scale(1.05); }
  }

  @keyframes alert {
    0%, 100% { opacity: 0.8; transform: scale(1); }
    50% { opacity: 1; transform: scale(1.12); }
  }
</style>
```

**State Management**:
```typescript
// Derive visual state from domain state
const healthStatus = $derived(
  errors.length > 0 ? 'critical' :
  warnings.length > 0 ? 'warning' :
  'nominal'
);
```

**Timing**:
- State transitions: 300ms (visible change, not jarring)
- Warning pulse: Slow (3s) — awareness without anxiety
- Critical pulse: Faster (0.8s) — urgency without panic
- Motion attracts attention proportional to urgency
- **Tempo note**: The monitoring rhythm should match the domain. A medical monitor breathes differently than a deployment pipeline. Adjust pulse frequency to the expected response time — if the user has minutes to respond, don't pulse every 0.5s.

---

## Spatial Navigation

**When**: User exploring relationships, hierarchies, networks, or connected data

**Felt Situation**: Wayfinding — the experience of being somewhere in a space of relationships and wanting to move, discover, and build an internal map. This isn't data retrieval; it's exploration. The user develops a sense of place: "the authentication system is over *here*, the data layer is *there*." The emotional quality is curiosity when exploring, confidence when navigating known territory, and disorientation as the primary failure mode.

**Atmosphere**: Expansive and traversable. The space should feel open — like a landscape you can move through, not a diagram you inspect. Dark backgrounds work well (the space feels like it extends beyond the viewport). Warm accent colors create landmarks. The overall feeling should be: "this is a place I can learn."

**Perceptual Reality**:
- Humans use proprioceptive prediction (spatial memory)
- Remember locations, not labels
- Navigate efficiently through understood space
- Disorientation = lost spatial model

**Living Structure**:
- **Strong centers**: Landmark nodes that orient you. Not every node is equal — some are hubs, crossroads, key entities. These should be visually heavier. They're the reference points spatial memory locks onto.
- **Levels of scale**: At low zoom, clusters are visible as regions. At medium zoom, individual nodes appear. At high zoom, details become readable. Each level is a complete view, not just a cropped version of another.
- **Boundaries between clusters**: The space between groups is a transition zone — wider gaps, different visual quality. Edges crossing this zone feel like longer-distance connections.
- **Not-separateness**: Any detail panels or tooltips should flow from the selected element, not float disconnected.
- **Roughness**: Layouts that are slightly organic — not grid-snapped — feel more navigable. Your spatial memory has more distinct texture to latch onto.

**Embodied Interaction**:
Pan and zoom should feel like moving through the space, not operating a viewport widget. Direct manipulation is essential:
- Drag = move WITH the hand. Zero animation delay.
- Pinch/scroll zoom = approach or retreat. Always zoom toward the gesture point.
- Momentum after releasing a pan = the space has inertia, like a physical surface.

```typescript
// Embodied: the gesture IS the movement
function handlePan(e: PointerEvent) {
  // Direct coupling — hand moves, space moves, same frame
  const worldDelta = screenDeltaToWorld(
    { x: e.movementX, y: e.movementY },
    viewport
  );
  viewport.center.x -= worldDelta.x;
  viewport.center.y -= worldDelta.y;
}

// Momentum: the space has weight
function handlePanEnd(velocity: Vec2) {
  // Decelerate naturally — friction, not stop
  animateWithDecay(velocity, {
    friction: 0.92,
    onFrame: (v) => {
      viewport.center.x -= v.x;
      viewport.center.y -= v.y;
    }
  });
}

// Zoom toward attention — the kinesthetic is the concept
function handleZoom(delta: number, center: Vec2) {
  const worldCenter = screenToWorld(center, viewport);
  viewport.zoom *= delta > 0 ? 1.1 : 0.9;
  viewport.center = lerpToward(
    viewport.center, worldCenter, 1 - (1 / (delta > 0 ? 1.1 : 0.9))
  );
}
```

**Data Structure**:
```typescript
// Spatial with stable coordinates — position IS identity
interface SpatialNode {
  id: string;
  position: { x: number; y: number };  // Stable across sessions
  connections: string[];
  visualWeight: number;                  // Landmark quality
}

interface SpatialGraph {
  nodes: Map<string, SpatialNode>;
  viewport: { x: number; y: number; zoom: number };
  // Patina: the user's history in this space
  visitedNodes: Set<string>;
  lastViewport: { x: number; y: number; zoom: number };
}
```

**Rendering**:
```svelte
<svg viewBox={viewBox}>
  <!-- Layer 0: Cluster regions (low zoom only) — levels of scale -->
  {#if viewport.zoom < 1.5}
    {#each clusters as cluster}
      <path
        d={clusterHull(cluster)}
        class="cluster-region"
        fill="oklch(0.3 0.05 {cluster.hue} / 0.08)"
      />
    {/each}
  {/if}

  <!-- Layer 1: Connections (ground) -->
  {#each connections as conn}
    <path
      d={curvedEdge(conn)}
      class="connection"
      stroke-opacity={conn.isNearFocus ? 0.6 : 0.12}
    />
  {/each}

  <!-- Layer 2: Nodes (figure) -->
  {#each nodes as [id, node]}
    <g
      transform="translate({node.position.x}, {node.position.y})"
      class="node"
      class:landmark={node.visualWeight > 0.7}
      class:focused={focusedNode === id}
      class:visited={visitedNodes.has(id)}
    >
      <circle r={nodeRadius(node)} />
      {#if viewport.zoom > 0.5}
        <text class="node-label">{node.label}</text>
      {/if}
    </g>
  {/each}
</svg>
```

**Timing**:
- Direct manipulation (pan/drag): Immediate — 0ms. The hand and the space are coupled.
- Animated navigation (panTo, zoomToFit): 350ms with ease-out (arriving at a destination)
- Never teleport — always animate to preserve spatial understanding
- Maintain landmarks visible during transitions
- **Momentum decay**: ~600ms. The space settles naturally.

---

## Progressive Constraint (Filtering)

**When**: User narrowing large possibility space through iterative refinement

**Felt Situation**: Hunting with growing clarity. You start with too many possibilities and progressively sharpen your focus. Each constraint applied should feel like resolution — the noise drops away, the signal gets clearer. The emotional arc is: overwhelm (too many) → curiosity (narrowing) → satisfaction (found it or found the right set). If removing a filter feels like "undoing damage," the interaction grammar is wrong. Removing a filter should feel like "opening up again."

**Atmosphere**: The results space should feel like it's *responding* to your constraints — not being filtered by a machine but clarifying itself for you. When you add a filter, the remaining items should feel more present, not like survivors. When you remove a filter, the space should open up generously, not flood.

**Perceptual Reality**:
- Working memory can't hold complex multi-clause queries
- Need to see results of each constraint immediately
- Must be reversible (exploration, not commitment)
- Query state must be externalized and manipulable

**Living Structure**:
- **Strong center**: The results are the strong center, not the filters. Filters are ground — they shape the figure but don't compete with it.
- **Tension and resolution**: Each added filter creates a micro-resolution — the space sharpens. The result count changing is the feedback that drives this arc.
- **Good shape**: The filter chips themselves should have good shape — tangible, removable objects, not just labels. The space between filter area and results area is an active boundary — a transition zone where the filtering "takes effect."

**Experiential Arc**:
1. Arrival: see the full space. Slightly overwhelming — invitation to constrain.
2. First filter: noticeable reduction. "Good, I'm getting somewhere."
3. Subsequent filters: progressive refinement. Each one feels like clarity.
4. Resolution: the remaining set is small enough to browse with confidence.
5. If needed: removing filters reopens generously, inviting a different approach.

**Data Structure**:
```typescript
type FilterPredicate = (item: Item) => boolean;

interface AppliedFilter {
  id: string;
  label: string;
  predicate: FilterPredicate;
  resultCount?: number;    // Impact of this specific filter
}

let filters = $state<AppliedFilter[]>([]);
```

**Rendering**:
```svelte
<!-- Filters: ground, not figure -->
<div class="filter-bar">
  <div class="filter-chips">
    {#each filters as filter (filter.id)}
      <button
        class="filter-chip"
        animate:flip={{ duration: 200 }}
        onclick={() => removeFilter(filter.id)}
      >
        <span class="filter-label">{filter.label}</span>
        <span class="filter-impact">{filter.resultCount}</span>
        <span class="filter-remove" aria-label="Remove">×</span>
      </button>
    {/each}
  </div>

  <div class="result-count" aria-live="polite">
    <span class="count-value">{filteredItems.length}</span>
    <span class="count-label">of {allItems.length}</span>
  </div>
</div>

<!-- Results: the strong center -->
<div class="results">
  {#each filteredItems as item (item.id)}
    <ItemCard {item} />
  {/each}

  {#if filteredItems.length === 0}
    <div class="empty-invitation">
      <p>No matches with these constraints.</p>
      <button onclick={clearFilters}>Open it up</button>
    </div>
  {/if}
</div>

<style>
  .filter-chip {
    display: inline-flex;
    align-items: center;
    gap: 0.375rem;
    padding: 0.25rem 0.625rem;
    border-radius: 100px;
    background: var(--surface-interactive);
    border: 1px solid var(--border-subtle);
    cursor: pointer;
    font-size: 0.8125rem;
    transition: all 150ms ease-out;
  }

  .count-value {
    font-weight: 600;
    font-size: 1.1rem;
    font-variant-numeric: tabular-nums;
  }

  .empty-invitation {
    text-align: center;
    padding: 3rem 1rem;
    color: var(--text-secondary);
    /* The void: intentional emptiness with invitation */
  }
</style>
```

**State Management**:
```typescript
function addFilter(filter: AppliedFilter) {
  filters = [...filters, filter];
}

function removeFilter(id: string) {
  filters = filters.filter(f => f.id !== id);
}

const filteredItems = $derived(
  filters.reduce(
    (items, filter) => items.filter(filter.predicate),
    allItems
  )
);

$effect(() => {
  filters.forEach(filter => {
    const withoutThis = filters.filter(f => f.id !== filter.id);
    const baseItems = withoutThis.reduce(
      (items, f) => items.filter(f.predicate),
      allItems
    );
    filter.resultCount = baseItems.filter(filter.predicate).length;
  });
});
```

**Timing**:
- Filter application: Immediate UI response (<16ms)
- Results update: <100ms or show skeleton
- Chip add/remove: 200ms flip animation
- **Result count**: Animate the number change (count up/down over 200ms). The number isn't just data — it's the felt signal of constraint taking effect.

---

## Model Building (Learning Systems)

**When**: User learning system behavior, not executing known procedures

**Felt Situation**: Discovery — curiosity held inside caution. You're trying to understand how something works by poking at it. You need the freedom to experiment and the safety to fail. The ideal emotional quality is playful seriousness: "let me try this... ah, I see." Every action teaches you something. The worst outcome isn't an error — it's confusion about what happened.

**Atmosphere**: Safe and responsive. The system should feel like a patient collaborator that shows you its state openly. No hidden information, no mysterious behavior. When you act, the response should feel clear and informative — even errors should feel like learning. Warm colors, generous spacing, visible state.

**Living Structure**:
- **Presence**: The system should feel alive to your actions. State changes should be visible and characterful — not just correct, but communicative.
- **Strong center**: The current state is always the strong center. What the system IS right now should be the most prominent thing in the view.
- **Boundaries**: The boundary between "what you can do" and "what happened" should be active — the transition zone between action and feedback is where learning happens.

**Embodied Interaction**:
Where possible, make the learning interactions direct manipulation rather than indirect commands. Dragging a slider and watching a value change is kinesthetically clearer than typing a number and clicking submit. The body's participation in the action reinforces the causal model.

**Experiential Arc for each learning cycle**:
1. Observation: see the current state clearly
2. Hypothesis: form an expectation of what will happen
3. Action: do something
4. Feedback: see the result, compare with prediction
5. Integration: updated mental model

**Data Structure**:
```typescript
type SystemState =
  | { status: 'idle' }
  | { status: 'processing'; progress: number }
  | { status: 'success'; result: Result }
  | { status: 'error'; message: string; recoveryActions: Action[] };

type Transition = {
  from: SystemState['status'];
  to: SystemState['status'];
  trigger: string;
  sideEffects?: () => void;
};
```

**Rendering**:
```svelte
<div class="system-state">
  {#if state.status === 'idle'}
    <div class="state-idle">
      <IdleView onAction={handleAction} />
    </div>
  {:else if state.status === 'processing'}
    <div class="state-processing">
      <ProcessingView progress={state.progress} />
    </div>
  {:else if state.status === 'success'}
    <div class="state-success">
      <SuccessView result={state.result} onReset={reset} />
    </div>
  {:else if state.status === 'error'}
    <div class="state-error">
      <ErrorView
        message={state.message}
        recoveryActions={state.recoveryActions}
      />
    </div>
  {/if}
</div>

<footer class="state-indicator">
  <span class="current-state">{state.status}</span>
  {#if canUndo}
    <button onclick={undo}>Undo</button>
  {/if}
  {#if history.length > 0}
    <span class="action-count">{history.length} actions</span>
  {/if}
</footer>

<style>
  /* Each state has its own atmospheric quality */
  .state-idle { border-left: 3px solid oklch(0.7 0.1 250 / 0.3); }
  .state-processing { border-left: 3px solid oklch(0.7 0.15 200); }
  .state-success { border-left: 3px solid oklch(0.72 0.19 145); }
  .state-error {
    /* Warm amber, not harsh red — errors are learning, not failures */
    border-left: 3px solid oklch(0.75 0.18 70);
  }
</style>
```

**State Management**:
```typescript
interface Command {
  execute(): SystemState;
  undo(): SystemState;
  description: string;
}

let history = $state<Command[]>([]);
let historyIndex = $state(-1);

function executeCommand(command: Command) {
  history = history.slice(0, historyIndex + 1);
  const newState = command.execute();
  history = [...history, command];
  historyIndex = history.length - 1;
  return newState;
}

function undo() {
  if (historyIndex >= 0) {
    const state = history[historyIndex].undo();
    historyIndex--;
    return state;
  }
}

function redo() {
  if (historyIndex < history.length - 1) {
    historyIndex++;
    return history[historyIndex].execute();
  }
}
```

**Timing**:
- Feedback on action: <50ms (the learning cycle depends on causal immediacy)
- State transition animation: 200ms
- Error display: Immediate, persistent until acknowledged
- **Undo response**: <50ms. Instant reversal reinforces safety.

---

## Real-Time Collaboration

**When**: Multiple users modifying shared state simultaneously

**Felt Situation**: Joint attention — the experience of working in a shared space where others are present and active. The emotional quality is social awareness mixed with individual focus. You need to know what others are doing without being distracted by it. The space should feel *inhabited by others* — not just showing cursors but creating the sense that other minds are engaged with the same material.

**Atmosphere**: Warm, social, professional. Others' presence should feel like colleagues at adjacent desks — aware of each other, occasionally glancing over, mostly focused on your own work. Color-coded presence should feel personal (these are people) not mechanical (these are user sessions).

**Living Structure**:
- **Presence**: This is the pattern where presence matters most. Other users' activity creates a sense of liveness.
- **Not-separateness**: Others' cursors and selections are part of the same space, not overlaid on it.
- **Boundaries**: The boundary between "your work" and "their work" should be visible but soft.

**Perceptual Reality**:
- Need awareness of others without distraction
- Must distinguish own actions from others'
- Conflicts must be visible and resolvable
- Presence indicates "liveness" of system

**Data Structure**:
```typescript
interface Collaborator {
  id: string;
  name: string;
  color: string;
  cursor?: Position;
  selection?: Selection;
  lastActive: number;
}

interface CollaborativeState<T> {
  data: T;
  collaborators: Map<string, Collaborator>;
  pendingOperations: Operation[];
  conflicts: Conflict[];
}
```

**Rendering**:
```svelte
{#each collaborators as collab (collab.id)}
  {#if collab.id !== currentUser.id && collab.cursor}
    <div
      class="collaborator-cursor"
      style:--collab-color={collab.color}
      style:transform="translate({collab.cursor.x}px, {collab.cursor.y}px)"
    >
      <CursorIcon color={collab.color} />
      <span class="collaborator-name">{collab.name}</span>
    </div>

    {#if collab.selection}
      <div
        class="collaborator-selection"
        style:--collab-color={collab.color}
        style:left="{collab.selection.x}px"
        style:top="{collab.selection.y}px"
        style:width="{collab.selection.width}px"
        style:height="{collab.selection.height}px"
      />
    {/if}
  {/if}
{/each}

<aside class="presence-bar">
  {#each collaborators as collab (collab.id)}
    <div
      class="presence-avatar"
      class:active={Date.now() - collab.lastActive < 30000}
      class:idle={Date.now() - collab.lastActive >= 30000}
      style:--collab-color={collab.color}
    >
      {collab.name[0]}
    </div>
  {/each}
</aside>

<style>
  .collaborator-cursor {
    position: absolute;
    pointer-events: none;
    transition: transform 80ms ease-out;
    /* Smoothed at 80ms — feels like watching a hand, not a data point */
  }

  .collaborator-selection {
    position: absolute;
    background: oklch(from var(--collab-color) l c h / 0.08);
    border: 1px solid oklch(from var(--collab-color) l c h / 0.2);
    pointer-events: none;
  }

  .presence-avatar.idle {
    opacity: 0.4;
    /* Faded but present — they're still here, just not active */
  }
</style>
```

**State Management**:
```typescript
function applyLocalChange(operation: Operation) {
  state = applyOperation(state, operation);
  pendingOperations.push(operation);

  sendOperation(operation).then(serverState => {
    pendingOperations = pendingOperations.filter(op => op.id !== operation.id);
    state = reconcile(state, serverState, pendingOperations);
  });
}

function detectConflict(local: Operation, remote: Operation): Conflict | null {
  if (operationsOverlap(local, remote)) {
    return { local, remote, resolution: null };
  }
  return null;
}
```

**Timing**:
- Local changes: Immediate (optimistic)
- Remote cursor updates: Smoothed over 80ms (human motion quality)
- Presence timeout: 30s → idle, 5min → away
- Conflict notification: Immediate, non-blocking

---

## Data-Dense Displays (Dashboards)

**When**: Monitoring multiple metrics, KPIs, or system states simultaneously

**Felt Situation**: Stewardship — maintaining awareness of a complex system's health. You're not reading each metric individually; you're taking in the gestalt. Normal looks a certain way. Anomalies break the visual pattern before you've read the number. The emotional quality shifts between calm confidence (everything is nominal) and alert focus (something's off — *where?*).

**Atmosphere**: Command center. Ordered without being rigid. Dense without being cluttered. The baseline should feel calm — anomalies emerge from calm, not compete within noise. Dark backgrounds serve extended monitoring sessions well and make color signals vivid.

**Living Structure**:
- **Strong centers are dynamic**: When everything is nominal, no strong center — calm field. When something goes critical, that metric becomes the strong center automatically through visual weight.
- **Levels of scale**: Dashboard → metric clusters → individual cards → sparklines within cards.
- **Good shape**: Grid gutters are positive space — breathing room that makes cards readable.
- **Not-separateness**: Causally related metrics should be spatially proximate.

**Perceptual Reality**:
- Peripheral vision scans for anomalies
- Spatial position encodes meaning (consistency essential)
- Small multiples enable comparison
- Color/size encode magnitude, position encodes identity

**Data Structure**:
```typescript
interface Metric {
  id: string;
  label: string;
  value: number;
  unit: string;
  trend: 'up' | 'down' | 'stable';
  status: 'nominal' | 'warning' | 'critical';
  history: { time: number; value: number }[];
  position: { row: number; col: number };  // STABLE
  group: string;
}
```

**Rendering**:
```svelte
<div
  class="dashboard"
  style:--rows={layout.rows}
  style:--cols={layout.cols}
>
  {#each metrics as [id, metric] (id)}
    <div
      class="metric-card"
      class:warning={metric.status === 'warning'}
      class:critical={metric.status === 'critical'}
      style:grid-row={metric.position.row}
      style:grid-column={metric.position.col}
    >
      <div class="metric-header">
        <span class="metric-label">{metric.label}</span>
        <TrendIndicator trend={metric.trend} />
      </div>

      <div class="metric-value">
        <span class="value">{formatValue(metric.value)}</span>
        <span class="unit">{metric.unit}</span>
      </div>

      <Sparkline data={metric.history} status={metric.status} />
    </div>
  {/each}
</div>

<style>
  .dashboard {
    display: grid;
    grid-template-rows: repeat(var(--rows), 1fr);
    grid-template-columns: repeat(var(--cols), 1fr);
    gap: 0.875rem;
    padding: 1.25rem;
    background: var(--surface-deep);
  }

  .metric-card {
    padding: 1rem 1.125rem;
    border-radius: 8px;
    background: var(--surface-card);
    transition: background-color 300ms ease-out, border-color 300ms ease-out;
  }

  .metric-card:not(.warning):not(.critical) {
    border-left: 3px solid transparent;
  }

  .metric-card.warning {
    background: oklch(0.20 0.02 70 / 0.3);
    border-left: 3px solid oklch(0.75 0.18 70);
  }

  .metric-card.critical {
    background: oklch(0.20 0.03 25 / 0.3);
    border-left: 3px solid oklch(0.65 0.25 25);
    animation: attention-pulse 1.5s ease-in-out infinite;
  }

  .value {
    font-size: 1.75rem;
    font-weight: 600;
    font-variant-numeric: tabular-nums;
    line-height: 1;
  }
</style>
```

**State Management**:
```typescript
let updateQueue = $state<MetricUpdate[]>([]);

function queueUpdate(update: MetricUpdate) {
  updateQueue.push(update);
}

$effect(() => {
  const frame = requestAnimationFrame(() => {
    if (updateQueue.length > 0) {
      metrics = applyUpdates(metrics, updateQueue);
      updateQueue = [];
    }
  });
  return () => cancelAnimationFrame(frame);
});
```

**Timing**:
- Value updates: Batch per frame (16ms)
- Status changes: 300ms transition
- Sparkline updates: Smooth append, no full redraw
- Critical alerts: Immediate state change + pulse animation
- **Dashboard tempo**: Measured. Updates should arrive smoothly, not frantically.

---

## Form Input (Data Entry)

**When**: User providing structured information to the system

**Felt Situation**: Transaction — providing what's needed to move forward. The emotional quality should be: clear, progressive, achievable. Never "how much more of this is there?"

**Atmosphere**: Clean, focused, progressive. Generous spacing between fields creates breathing room. Each step should feel finite and achievable.

**Living Structure**:
- **Experiential arc**: A form is a journey with beginning (context), middle (details), and end (confirmation).
- **Good shape**: Fields have figure (input) and ground (label, surrounding space). Both need care.
- **Tension and resolution**: The submit button is resolution. The disabled-to-enabled transition is a micro-arc of growing readiness.

**Perceptual Reality**:
- Typing is slow; minimize it
- Validation should prevent, not correct
- Focus management guides attention
- Progress should be visible in multi-step flows

**Data Structure**:
```typescript
interface FormField<T> {
  value: T;
  touched: boolean;
  valid: boolean;
  errors: string[];
  constraints: Constraint<T>[];
}

interface Form {
  fields: Map<string, FormField<unknown>>;
  currentStep: number;
  steps: FormStep[];
  canSubmit: boolean;
}

type Constraint<T> = {
  validate: (value: T) => boolean;
  message: string;
};
```

**Rendering**:
```svelte
<form onsubmit={handleSubmit}>
  {#if steps.length > 1}
    <nav class="form-progress">
      {#each steps as step, i}
        <div
          class="step"
          class:complete={i < currentStep}
          class:current={i === currentStep}
        >
          <span class="step-indicator">{i + 1}</span>
          <span class="step-label">{step.label}</span>
        </div>
      {/each}
    </nav>
  {/if}

  <div class="step-content">
    {#each currentStepFields as field (field.id)}
      <div class="field" class:error={field.touched && !field.valid}>
        <label for={field.id}>{field.label}</label>

        {#if field.type === 'select'}
          <select id={field.id} bind:value={field.value}>
            {#each field.options as option}
              <option value={option.value}>{option.label}</option>
            {/each}
          </select>
        {:else if field.type === 'text'}
          <input
            id={field.id}
            type="text"
            bind:value={field.value}
            oninput={() => field.touched = true}
            maxlength={field.maxLength}
          />
        {/if}

        {#if field.touched && field.errors.length > 0}
          <div class="field-feedback">
            {#each field.errors as error}
              <p class="field-error">{error}</p>
            {/each}
          </div>
        {/if}
      </div>
    {/each}
  </div>

  <footer class="form-actions">
    {#if currentStep > 0}
      <button type="button" onclick={prevStep}>Back</button>
    {/if}

    {#if currentStep < steps.length - 1}
      <button type="button" onclick={nextStep} disabled={!stepValid}>
        Continue
      </button>
    {:else}
      <button type="submit" disabled={!canSubmit}>
        Submit
      </button>
    {/if}
  </footer>
</form>

<style>
  .field {
    margin-bottom: 1.5rem;
    /* Generous — each field has room to breathe */
  }

  .field-error {
    font-size: 0.8125rem;
    color: oklch(0.65 0.18 25);
    margin-top: 0.375rem;
    /* Guidance, not punishment */
  }

  .submit-action:disabled { opacity: 0.4; }
  .submit-action:not(:disabled) {
    background: var(--accent);
    color: white;
  }
</style>
```

**State Management**:
```typescript
$effect(() => {
  for (const [id, field] of fields) {
    const errors: string[] = [];
    for (const constraint of field.constraints) {
      if (!constraint.validate(field.value)) {
        errors.push(constraint.message);
      }
    }
    field.errors = errors;
    field.valid = errors.length === 0;
  }
});

const stepValid = $derived(currentStepFields.every(f => f.valid));
const canSubmit = $derived([...fields.values()].every(f => f.valid));
```

**Timing**:
- Validation: On keystroke (debounced 150ms for expensive checks)
- Error display: After field touched + blur
- Step transition: 250ms (phase transition, slightly deliberate)
- Submit feedback: Immediate button state → loading → completion
- **Completion arc**: Success state persists ~800ms before redirect. Let the user register completion.
