# Worked Example: Causal Biological Network Explorer

Complete implementation chain from felt situation to living interface.

This example uses a real problem: exploring causal relationships in biomolecular networks — gene regulatory pathways, protein interactions, metabolic cascades — to understand how interventions propagate through biological systems. The user is a researcher or clinician trying to reason about mechanism, not just correlation.

Biology is not a database to query. It's a living system to inhabit and reason within. The interface must feel like that.

---

## 1. GROUND in Felt Situation

### The Felt Reality

**Who is here.** A researcher looking at a biological network — maybe a clinician trying to understand why a patient's inflammatory markers are elevated, maybe a bioinformatician tracing how a genetic variant propagates through signaling cascades, maybe a drug developer evaluating which target has the best mechanistic rationale.

**What it feels like.** This is detective work with stakes. The data is complex, partially uncertain, and genuinely important. The felt quality is: focused curiosity held inside careful gravity. You're tracking causal chains through a system that's more intricate than you can hold in your head. You need the interface to hold the parts you can't hold — to be an extension of your spatial reasoning, not a display you read from.

There's a specific emotional texture here that distinguishes biology from, say, financial networks or social graphs:
- **Awe at complexity** — biological systems are deeply, beautifully interconnected. The interface should honor this, not flatten it.
- **Epistemic humility** — evidence quality varies enormously. Some edges are well-established mechanisms; others are statistical associations from a single study. The interface must make this visible without making everything feel uncertain.
- **Consequential reasoning** — downstream of "what connects to what" is "what should we do about it." The stakes — patient health, drug development, research direction — give the exploration weight.

**The somatic ground-tone**: Alert, focused, leaning in. Not anxious — this isn't crisis monitoring. Not relaxed — this requires deep engagement. The quality of a surgeon studying imaging before operating. Calm, intense focus with high tolerance for complexity and low tolerance for ambiguity about what the interface is showing you.

### Cognitive State

**Conceptual Level**:
- Not "view a graph" → "inhabit a causal landscape and reason about mechanism"
- Not "filter nodes" → "focus attention on a region of biological possibility"
- Not "read node details" → "build mechanistic understanding of how a pathway works"
- Not "compare pathways" → "hold two causal stories in mind and evaluate their evidence"

**Resource Availability**:
- Working memory: Will be saturated. The domain is inherently complex. The interface MUST serve as external spatial memory — you should be able to reason with 20+ entities by using their spatial arrangement, not by holding them in working memory.
- Attention: Deep focal engagement with specific pathways, punctuated by peripheral monitoring of the broader network for unexpected connections.
- Expertise: Users range from domain experts (who chunk at the pathway level) to cross-disciplinary researchers (who need to build understanding from individual interactions). Both must be served.

**Temporal Context**:
- Extended exploration sessions (30-90 minutes). Flow state matters.
- Frequent context switches between overview (where am I in the network?) and detail (what does this specific interaction mean?). These switches must be seamless.
- Discovery-driven — the user often doesn't know what they're looking for. They follow threads, backtrack, notice unexpected connections.

### Perceptual Channels

**Primary**: Spatial navigation — the network is experienced as a *place* with neighborhoods, paths, and landmarks.
**Secondary**: Visual focal (~50 bits/sec) — reading evidence annotations, mechanism descriptions, confidence levels. This channel serves the detail panel and expanded node views.
**Supporting**: Peripheral awareness (~2 bits/sec per visible node) — monitoring overall network structure, noticing clusters light up or pathways extend. This is why confidence is encoded as stroke pattern and biological category as color — both readable peripherally without focal attention.
**Critical**: Color and visual weight — encoding evidence quality, causal direction, activation/inhibition, and biological category simultaneously without requiring text parsing.

---

## 2. MAP to Experiential Qualities & Perceptual Primitives

### Experiential Qualities

**Atmosphere: Living territory.**
Not a diagram on a screen. A landscape you're in. The network should feel organic — this is biology, after all. Not decoratively organic (gratuitous curves) but structurally organic: the spatial layout should have the quality of a natural system that has grown into its arrangement rather than been placed on a grid. Warm-neutral color palette grounding the visual field. Dark enough to work in for extended sessions without fatigue, light enough that color signals read clearly.

The atmosphere should say: *this is a serious place where complex things become clear.* Not sterile-clinical. Not playful-exploratory. Precise, warm, capable.

**Resonance: Causal thinking made visible.**
The fundamental operation is causal reasoning — "A activates B, which inhibits C, which dysregulates D." The interface must make causal chains *perceptible as chains*: directed paths through space that you trace with your eye the way you trace an argument. The direction of causation must be visible at every scale — in edge rendering, in spatial arrangement (upstream → downstream flows in a consistent direction), in how exploration unfolds.

This resonance means: a domain expert should look at this interface and feel "this is how I think about these systems." Not "this is a nice visualization of data I know."

**Invitation: Follow the thread.**
Biological networks invite exploration because every node connects to something unexpected. The interface should amplify this: when you select a node, its connections should become visible in a way that creates curiosity — "where does this lead?" — not just information — "here are the connections." The invitation is to follow causal chains deeper, to discover mechanism.

**Tension and resolution.**
- Tension: looking at a complex pathway and not yet understanding the mechanism. Seeing nodes with different evidence quality and not yet knowing which to trust. Finding two contradictory pathways and not yet knowing which is operative.
- Resolution: tracing a causal chain and seeing the mechanism click into place. Comparing evidence and finding a clear winner. Discovering the node where two pathways converge.

The interface should hold tension clearly (show complexity, show uncertainty) and enable resolution satisfyingly (allow deep investigation, reward mechanistic understanding).

**Presence.**
The network should respond to your attention. Not just hover states — when you're focused on a region, the surrounding context should subtly adjust to support your focus (dim distant regions, strengthen nearby connections). When you shift focus, the landscape reconfigures smoothly. The interface knows where you're looking and arranges itself to help.

### Perceptual Primitives

**Spatial memory**: Primary navigation mechanism. Layout must be stable — same gene always in roughly the same place. Users will build spatial knowledge: "the inflammatory cascade is over *there*, the metabolic pathway is *here*."

**Working memory**: 4±1 chunks. But with spatial externalization, users can effectively work with 20+ entities by using position as memory. The interface converts a working memory task into a spatial memory task.

**Predictive processing**: Users will rapidly develop expectations about the interface's grammar. "Clicking a node shows its connections. Thicker edges mean stronger evidence. Color means biological category." Any violation of these learned predictions creates confusion. Consistency is non-negotiable.

**Perceptual appetite**: The pleasure of grouping (seeing a cluster of related genes and grasping their relationship). The pleasure of pattern completion (tracing a causal chain and seeing it close a loop). The pleasure of contrast (a high-confidence edge among uncertain ones — the thing you can trust). Feed these appetites.

---

## 3. DESIGN as Living Structure

### Data Structure

The data structure is a causal graph — and it must feel like one.

```typescript
// The domain's natural structure: directed, weighted, attributed graph
interface CausalNetwork {
  nodes: Map<string, BiologicalEntity>;
  edges: Map<string, CausalRelation>;
  // Spatial state: the user's current view into the landscape
  viewport: Viewport;
  // Exploration state: where the user has been, what they've focused on
  exploration: ExplorationState;
}

interface BiologicalEntity {
  id: string;
  name: string;
  type: EntityType;               // gene | protein | metabolite | pathway | phenotype
  position: Vec2;                 // Stable — spatial memory depends on this
  significance: number;           // How central in current context (drives visual weight)
  evidence: EvidenceSummary;      // Aggregate confidence
  annotations: Annotation[];
  // Living structure: each entity is a center with its own presence
  neighborhood: string[];         // Connected entities — the local world around this node
}

type EntityType = 'gene' | 'protein' | 'metabolite' | 'pathway' | 'phenotype';

interface CausalRelation {
  id: string;
  source: string;
  target: string;
  direction: 'activates' | 'inhibits' | 'regulates' | 'associates';
  confidence: ConfidenceLevel;    // Visible at every scale
  mechanism: string;              // The actual biology — available on demand
  sources: Citation[];            // Evidence trail
}

type ConfidenceLevel = {
  score: number;                  // 0-1
  tier: 'established' | 'supported' | 'preliminary' | 'inferred';
  // The tier is what renders visually — the score is for sorting/filtering
};

// Exploration state — the user's journey through the network
// This is patina: the interface remembers where you've been
interface ExplorationState {
  focused: string | null;         // Current center of attention
  expanded: Set<string>;          // Nodes whose neighborhoods are visible
  trail: string[];                // Path of exploration — where you've been
  bookmarks: Set<string>;         // Nodes you've marked as significant
  highlighted_path: string[];     // A causal chain you're currently tracing
}
```

**Why this structure**: The data is a graph because the biology is a graph. The user experiences graph structure through spatial navigation, not through querying a database. `ExplorationState` exists because this is a dwelling — you accumulate history, you leave traces, your journey matters.

### State Architecture

Three layers, matching the methodology:

```typescript
// 1. Network data — stable, loaded once, updated rarely
let network = $state<CausalNetwork>(initialNetwork);

// 2. Exploration state — changes with every user action
let exploration = $state<ExplorationState>({
  focused: null,
  expanded: new Set(),
  trail: [],
  bookmarks: new Set(),
  highlighted_path: [],
});

// 3. View state — viewport, visual settings
let viewport = $state<Viewport>({ center: { x: 0, y: 0 }, zoom: 1 });
let visual = $state<VisualSettings>({
  showConfidence: true,
  colorBy: 'entity_type',
  edgeThreshold: 0.3,
});

// Working memory budget:
// - Current focus (1 chunk)
// - Highlighted path (1 chunk — externalized as visual trail)
// - Active question ("how does X affect Y?") (1 chunk)
// - Comparison context, if any (1 chunk)
// = 4 max, with spatial memory carrying the rest
```

### Layout Algorithm

The layout must feel organic — grown, not placed. And it must be stable.

```typescript
function layoutCausalNetwork(
  nodes: BiologicalEntity[],
  edges: CausalRelation[]
): Map<string, Vec2> {
  // 1. Detect communities — biological pathways cluster naturally
  const communities = detectCommunities(nodes, edges);

  // 2. Arrange communities with causal flow
  //    Upstream (causes) on left/top, downstream (effects) on right/bottom
  //    This makes causal direction perceptible in spatial arrangement
  const communityPositions = arrangeWithCausalFlow(communities, edges);

  // 3. Within communities, force-directed layout
  //    BUT: constrain to preserve causal flow direction within the cluster
  const nodePositions = communities.flatMap(community =>
    forceDirectedWithFlow(community, {
      causalAxis: 'horizontal',     // causes → effects flows left → right
      clusterCenter: communityPositions.get(community.id),
      repulsion: 50,
      edgeLength: 80,
      iterations: 300,
    })
  );

  // 4. Organic variation — don't snap to grid
  //    Alexander's roughness: slight irregularity = life
  //    The layout should feel like it grew into place
  return addOrganicVariation(nodePositions, {
    maxDisplacement: 5,             // Subtle — not messy, just alive
    seed: hashNetwork(nodes, edges), // Deterministic — same data = same roughness
  });
}

// CRITICAL: Layout stability across updates
function updateLayout(
  currentPositions: Map<string, Vec2>,
  newNodes: BiologicalEntity[],
  newEdges: CausalRelation[]
): Map<string, Vec2> {
  const idealPositions = layoutCausalNetwork(newNodes, newEdges);

  // Interpolate toward ideal — never jump
  // Existing nodes move slowly; new nodes fade in at ideal position
  return new Map(
    [...idealPositions].map(([id, ideal]) => {
      const current = currentPositions.get(id);
      if (current) {
        // Existing node: drift toward ideal (spatial memory preserved)
        return [id, lerp(current, ideal, 0.1)];
      } else {
        // New node: appear at ideal position with fade-in
        return [id, ideal];
      }
    })
  );
}
```

**Performance Thresholds**:
- <500 nodes: Full force-directed layout on main thread (<100ms). Canvas rendering.
- 500-5000 nodes: Layout in web worker. Canvas with viewport culling — only render visible nodes.
- >5000 nodes: Pre-computed layout. LOD rendering — clusters as aggregates until zoomed in. WebGL if needed.
- Pan/zoom: Must hit 60fps. Use `requestAnimationFrame`, not reactive updates. Direct canvas transforms.
- Node focus transition: 350ms ease-out. Slow enough to register, fast enough to not break flow.

### Living Structure in the Layout

**Strong centers**: The node you're focused on is the strongest center — not just highlighted, but the element around which the visible network organizes. When you focus a node, its neighborhood becomes the visible world. The focused node has maximum visual weight; its immediate connections have high weight; further nodes recede.

**Levels of scale**: The network has natural levels — individual entities, local pathways, functional clusters, the whole network. Each level should be perceivable as a whole. At low zoom, you see clusters as colored regions with labels. At medium zoom, you see individual nodes within clusters. At high zoom, you see annotations and evidence on individual edges. Each zoom level is a complete view, not just "closer."

**Boundaries between clusters**: Not lines. The space between pathway clusters is a transition zone — wider, with a different quality. Edges that cross between clusters traverse this zone visually, making inter-pathway connections feel like longer-distance links. The boundary belongs to both clusters.

**Not-separateness**: The detail panel (showing evidence for a selected edge or annotations for a selected node) isn't a separate component — it flows from the selected element. Visually connected by a subtle line or color gradient, it feels like a zoomed-in view of part of the network, not a sidebar about the network.

---

## 4. IMPLEMENT as Inhabited World

### Network Canvas

```svelte
<!-- CausalNetworkExplorer.svelte -->
<script lang="ts">
  import type { CausalNetwork, ExplorationState, Viewport } from '$lib/types';
  import { layoutCausalNetwork, updateLayout } from '$lib/layout';
  import { TIMING, EASING } from '$lib/constants';

  let { network }: { network: CausalNetwork } = $props();

  // Exploration state — the user's journey
  let exploration = $state<ExplorationState>({
    focused: null,
    expanded: new Set(),
    trail: [],
    bookmarks: new Set(),
    highlighted_path: [],
  });

  // Viewport — where in the landscape you are
  let viewport = $state<Viewport>({ center: { x: 0, y: 0 }, zoom: 1 });

  // Layout — computed from network structure, stable across updates
  let positions = $state(layoutCausalNetwork(
    [...network.nodes.values()],
    [...network.edges.values()]
  ));

  // Derived: visible elements at current zoom/viewport
  const visibleNodes = $derived(
    [...network.nodes.values()].filter(node =>
      isInViewport(positions.get(node.id)!, viewport)
    )
  );

  const visibleEdges = $derived(
    [...network.edges.values()].filter(edge =>
      visibleNodes.some(n => n.id === edge.source) ||
      visibleNodes.some(n => n.id === edge.target)
    )
  );

  // Focus a node — this is the primary exploration gesture
  function focusEntity(id: string) {
    // Record in trail — patina
    exploration.trail = [...exploration.trail, id];
    exploration.focused = id;

    // Expand neighborhood — the focused node reveals its world
    const entity = network.nodes.get(id)!;
    exploration.expanded = new Set([
      ...exploration.expanded,
      ...entity.neighborhood
    ]);

    // Smoothly center viewport — you're traveling to this node
    panTo(positions.get(id)!, TIMING.TRANSITION);
  }

  // Trace a causal path — follow the thread
  function tracePath(fromId: string, toId: string) {
    const path = findCausalPath(network, fromId, toId);
    if (path) {
      exploration.highlighted_path = path;
      // Smoothly zoom to show the full path — you're seeing the story
      zoomToFit(path.map(id => positions.get(id)!), TIMING.TRANSITION * 2);
    }
  }

  // Viewport manipulation — embodied navigation
  function handleWheel(e: WheelEvent) {
    e.preventDefault();
    // Zoom toward cursor position — the gesture IS the meaning
    const cursorWorld = screenToWorld({ x: e.clientX, y: e.clientY }, viewport);
    const zoomDelta = e.deltaY > 0 ? 0.9 : 1.1;
    viewport.zoom *= zoomDelta;
    viewport.center = lerpToward(viewport.center, cursorWorld, 1 - (1/zoomDelta));
  }

  function handlePan(e: PointerEvent) {
    if (e.buttons !== 1) return;
    // Direct manipulation — no animation delay, move WITH the hand
    const delta = screenDeltaToWorld(
      { x: e.movementX, y: e.movementY },
      viewport
    );
    viewport.center.x -= delta.x;
    viewport.center.y -= delta.y;
  }
</script>

<!-- The landscape -->
<div
  class="network-landscape"
  on:wheel={handleWheel}
  on:pointermove={handlePan}
  role="application"
  aria-label="Causal biological network"
>
  <svg
    viewBox={computeViewBox(viewport)}
    class="network-canvas"
  >
    <!-- Layer 0: Cluster regions — the neighborhoods -->
    <!-- Visible at low-medium zoom: colored regions with soft edges -->
    {#if viewport.zoom < 2}
      {#each clusters as cluster}
        <g class="cluster-region" style:opacity={clusterOpacity(viewport.zoom)}>
          <path
            d={computeClusterHull(cluster, positions)}
            fill="oklch(var(--cluster-l) var(--cluster-c) {cluster.hue} / 0.06)"
            stroke="oklch(var(--cluster-l) var(--cluster-c) {cluster.hue} / 0.15)"
            stroke-width="1"
          />
          {#if viewport.zoom < 0.8}
            <text
              x={cluster.center.x}
              y={cluster.center.y}
              class="cluster-label"
            >
              {cluster.name}
            </text>
          {/if}
        </g>
      {/each}
    {/if}

    <!-- Layer 1: Edges — the causal relationships -->
    <!-- Rendered as curves, not straight lines — organic, follows the terrain -->
    {#each visibleEdges as edge (edge.id)}
      {@const from = positions.get(edge.source)!}
      {@const to = positions.get(edge.target)!}
      {@const isHighlighted = exploration.highlighted_path.includes(edge.source)
        && exploration.highlighted_path.includes(edge.target)}
      <g class="causal-edge" class:highlighted={isHighlighted}>
        <!-- Edge path: curved, with direction indicated by flow -->
        <path
          d={computeEdgeCurve(from, to)}
          stroke={edgeColor(edge)}
          stroke-width={edgeWidth(edge, isHighlighted)}
          stroke-opacity={edgeOpacity(edge, exploration)}
          fill="none"
          marker-end={edge.direction === 'inhibits' ? 'url(#inhibit)' : 'url(#activate)'}
        />

        <!-- Confidence: encoded in stroke pattern -->
        <!-- Established = solid. Supported = long dash. Preliminary = short dash. -->
        <!-- Inferred = dots. Visible without reading. -->
        {#if edge.confidence.tier !== 'established'}
          <path
            d={computeEdgeCurve(from, to)}
            stroke={edgeColor(edge)}
            stroke-width={edgeWidth(edge, isHighlighted)}
            stroke-opacity={edgeOpacity(edge, exploration) * 0.5}
            stroke-dasharray={confidenceDashArray(edge.confidence.tier)}
            fill="none"
          />
        {/if}
      </g>
    {/each}

    <!-- Layer 2: Nodes — the biological entities -->
    {#each visibleNodes as entity (entity.id)}
      {@const pos = positions.get(entity.id)!}
      {@const isFocused = exploration.focused === entity.id}
      {@const isInPath = exploration.highlighted_path.includes(entity.id)}
      {@const isExpanded = exploration.expanded.has(entity.id)}
      {@const isInTrail = exploration.trail.includes(entity.id)}
      <g
        class="entity-node"
        class:focused={isFocused}
        class:in-path={isInPath}
        class:visited={isInTrail}
        transform="translate({pos.x}, {pos.y})"
        onclick={() => focusEntity(entity.id)}
        role="button"
        aria-label="{entity.name} ({entity.type})"
      >
        <!-- Node shape encodes entity type — perceptible without reading -->
        <!-- Gene: circle. Protein: rounded rect. Metabolite: diamond. -->
        <!-- Pathway: hexagon. Phenotype: pill shape. -->
        <EntityShape
          type={entity.type}
          size={nodeSize(entity, exploration)}
          fill={entityFill(entity, exploration)}
          stroke={entityStroke(entity, isFocused)}
        />

        <!-- Label: visible at medium+ zoom -->
        {#if viewport.zoom > 0.6}
          <text
            class="entity-label"
            y={labelOffset(entity.type)}
            text-anchor="middle"
          >
            {entity.name}
          </text>
        {/if}

        <!-- Evidence badge: small indicator of aggregate confidence -->
        {#if viewport.zoom > 1}
          <circle
            class="confidence-badge"
            cx={nodeSize(entity, exploration) * 0.7}
            cy={-nodeSize(entity, exploration) * 0.7}
            r="4"
            fill={confidenceColor(entity.evidence)}
          />
        {/if}

        <!-- Bookmark indicator -->
        {#if exploration.bookmarks.has(entity.id)}
          <circle
            class="bookmark-indicator"
            cx={-nodeSize(entity, exploration) * 0.7}
            cy={-nodeSize(entity, exploration) * 0.7}
            r="3"
            fill="var(--accent-warm)"
          />
        {/if}
      </g>
    {/each}

    <!-- Layer 3: Exploration trail — where you've been (patina) -->
    {#if exploration.trail.length > 1}
      <path
        class="exploration-trail"
        d={computeTrailPath(exploration.trail, positions)}
        stroke="var(--trail-color)"
        stroke-width="1.5"
        stroke-opacity="0.2"
        stroke-dasharray="4 4"
        fill="none"
      />
    {/if}

    <!-- Edge markers -->
    <defs>
      <marker id="activate" viewBox="0 0 10 10" refX="10" refY="5"
        markerWidth="6" markerHeight="6" orient="auto">
        <path d="M0,0 L10,5 L0,10" fill="var(--edge-activate)" />
      </marker>
      <marker id="inhibit" viewBox="0 0 10 10" refX="10" refY="5"
        markerWidth="6" markerHeight="6" orient="auto">
        <line x1="0" y1="0" x2="0" y2="10" stroke="var(--edge-inhibit)" stroke-width="2" />
      </marker>
    </defs>
  </svg>

  <!-- Detail panel — flows from the focused entity, not a separate component -->
  {#if exploration.focused}
    {@const entity = network.nodes.get(exploration.focused)!}
    {@const pos = positions.get(exploration.focused)!}
    <aside
      class="entity-detail"
      style:--anchor-x="{worldToScreen(pos, viewport).x}px"
      transition:fly={{ x: 20, duration: TIMING.TRANSITION, easing: EASING.OUT }}
    >
      <header class="detail-header">
        <EntityShape type={entity.type} size={16} inline />
        <h2>{entity.name}</h2>
        <span class="entity-type-label">{entity.type}</span>
      </header>

      <!-- Evidence summary — the most important thing after name -->
      <div class="evidence-summary">
        <ConfidenceMeter value={entity.evidence} />
        <span class="source-count">{entity.annotations.length} sources</span>
      </div>

      <!-- Connections — grouped by relationship type -->
      <section class="connections">
        <h3>Causal Relationships</h3>
        {#each groupedConnections(entity, network) as group}
          <div class="connection-group">
            <span class="relationship-type">{group.type}</span>
            {#each group.targets as target}
              <button
                class="connection-link"
                onclick={() => focusEntity(target.id)}
              >
                <span class="target-name">{target.name}</span>
                <ConfidenceDot tier={target.confidence.tier} />
              </button>
            {/each}
          </div>
        {/each}
      </section>

      <!-- Mechanism narrative — the biology, when you want depth -->
      {#if entity.annotations.length > 0}
        <section class="mechanism">
          <h3>Mechanism</h3>
          {#each entity.annotations as annotation}
            <p class="mechanism-text">{annotation.text}</p>
            <cite class="mechanism-source">{annotation.source}</cite>
          {/each}
        </section>
      {/if}

      <!-- Path finding — "how does this connect to...?" -->
      <section class="pathfinder">
        <h3>Trace Causal Path</h3>
        <EntitySearch
          placeholder="Connect to..."
          entities={[...network.nodes.values()]}
          onSelect={(targetId) => tracePath(exploration.focused!, targetId)}
        />
      </section>
    </aside>
  {/if}
</div>

<style>
  /* === Atmosphere: serious precision with organic warmth === */
  .network-landscape {
    --surface-deep: oklch(0.13 0.01 260);
    --surface-mid: oklch(0.17 0.01 260);
    --text-primary: oklch(0.90 0.01 250);
    --text-secondary: oklch(0.65 0.02 250);
    --text-tertiary: oklch(0.45 0.01 250);

    /* Entity type colors — biologically resonant */
    --gene-hue: 210;          /* Cool blue — the code */
    --protein-hue: 150;       /* Green — the machinery */
    --metabolite-hue: 45;     /* Amber — the currency */
    --pathway-hue: 280;       /* Violet — the system */
    --phenotype-hue: 15;      /* Warm red — the outcome */

    /* Edge semantics */
    --edge-activate: oklch(0.70 0.15 145);    /* Green: promotion */
    --edge-inhibit: oklch(0.65 0.20 25);      /* Red: suppression */
    --edge-regulate: oklch(0.70 0.10 250);    /* Blue: modulation */
    --edge-associate: oklch(0.55 0.05 250);   /* Gray: statistical */

    /* Confidence encoding */
    --confidence-established: oklch(0.75 0.15 145);
    --confidence-supported: oklch(0.70 0.12 200);
    --confidence-preliminary: oklch(0.65 0.08 60);
    --confidence-inferred: oklch(0.50 0.03 250);

    /* Exploration trail */
    --trail-color: oklch(0.60 0.10 50);
    --accent-warm: oklch(0.75 0.15 50);

    background: var(--surface-deep);
    position: relative;
    width: 100%;
    height: 100vh;
    overflow: hidden;
    cursor: grab;

    /* Typography: precision with warmth */
    font-family: 'IBM Plex Sans', system-ui, sans-serif;
  }

  .network-landscape:active { cursor: grabbing; }

  .network-canvas {
    width: 100%;
    height: 100%;
  }

  /* === Cluster regions — the neighborhoods === */
  .cluster-region {
    transition: opacity 300ms ease-out;
  }

  .cluster-label {
    font-size: 14px;
    font-weight: 500;
    fill: var(--text-tertiary);
    text-anchor: middle;
    pointer-events: none;
  }

  /* === Edges — causal relationships === */
  .causal-edge path {
    transition:
      stroke-opacity 200ms ease-out,
      stroke-width 200ms ease-out;
  }

  .causal-edge.highlighted path {
    stroke-opacity: 1 !important;
    filter: drop-shadow(0 0 4px currentColor);
  }

  /* === Nodes — biological entities === */
  .entity-node {
    cursor: pointer;
    transition: transform 100ms ease-out;
  }

  .entity-node:hover {
    transform: scale(1.08);
    /* Subtle — presence, not theatrics */
  }

  .entity-node.focused {
    filter: drop-shadow(0 0 8px oklch(0.7 0.15 var(--entity-hue) / 0.5));
  }

  .entity-node.visited {
    /* Patina — you've been here before */
    opacity: 0.95;
  }

  .entity-label {
    font-size: 11px;
    fill: var(--text-secondary);
    pointer-events: none;
    /* Gentle text shadow for readability on varied backgrounds */
    paint-order: stroke;
    stroke: var(--surface-deep);
    stroke-width: 3px;
    stroke-linecap: round;
  }

  .entity-node.focused .entity-label {
    fill: var(--text-primary);
    font-weight: 600;
  }

  /* === Exploration trail — patina === */
  .exploration-trail {
    pointer-events: none;
    /* Subtle — visible if you look for it, not distracting */
  }

  /* === Detail panel — flows from the focused entity === */
  .entity-detail {
    position: absolute;
    right: 1.5rem;
    top: 1.5rem;
    bottom: 1.5rem;
    width: 360px;
    background: var(--surface-mid);
    border-radius: 12px;
    padding: 1.5rem;
    overflow-y: auto;
    color: var(--text-primary);

    /* Not-separateness: subtle visual connection to the focused node */
    /* The anchor-x custom property connects this panel to the node position */
    border-left: 3px solid oklch(0.5 0.1 var(--entity-hue) / 0.3);

    display: flex;
    flex-direction: column;
    gap: 1.25rem;
  }

  .detail-header {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .detail-header h2 {
    font-size: 1.25rem;
    font-weight: 600;
    margin: 0;
    flex: 1;
  }

  .entity-type-label {
    font-size: 0.75rem;
    color: var(--text-tertiary);
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .evidence-summary {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.75rem;
    background: oklch(0.15 0.01 260);
    border-radius: 8px;
  }

  .connection-group {
    margin-bottom: 0.75rem;
  }

  .relationship-type {
    font-size: 0.7rem;
    font-weight: 600;
    color: var(--text-tertiary);
    text-transform: uppercase;
    letter-spacing: 0.08em;
    display: block;
    margin-bottom: 0.25rem;
  }

  .connection-link {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.375rem 0.5rem;
    background: none;
    border: none;
    color: var(--text-secondary);
    cursor: pointer;
    border-radius: 4px;
    width: 100%;
    text-align: left;
    font-size: 0.875rem;
    transition: background 100ms ease-out;
  }

  .connection-link:hover {
    background: oklch(0.20 0.01 260);
    color: var(--text-primary);
  }

  /* === Mechanism text — the biology === */
  .mechanism-text {
    font-size: 0.875rem;
    line-height: 1.6;
    color: var(--text-secondary);
    max-width: 55ch;
  }

  .mechanism-source {
    font-size: 0.75rem;
    color: var(--text-tertiary);
    display: block;
    margin-top: 0.25rem;
  }

  /* === Pathfinder section === */
  .pathfinder h3 {
    font-size: 0.8rem;
    font-weight: 600;
    color: var(--text-tertiary);
    text-transform: uppercase;
    letter-spacing: 0.06em;
  }
</style>
```

### Timing Constants

```typescript
// timing.ts — tempo for deep exploration
export const TIMING = {
  // Immediate — direct manipulation, no delay
  INSTANT: 0,

  // Snap — UI acknowledges your action
  SNAP: 80,

  // Transition — moving through the landscape
  // Slightly slower than a typical UI — this is a space you traverse, not a tool you click
  TRANSITION: 350,

  // Reveal — new information appearing
  // Room to arrive, not instant dump
  REVEAL: 250,

  // Loading — data fetch threshold
  LOADING: 800,
} as const;

export const EASING = {
  // Default: deceleration — arriving
  OUT: 'cubic-bezier(0.25, 1, 0.5, 1)',

  // For things entering: gentle acceleration
  IN: 'cubic-bezier(0.5, 0, 0.75, 0)',

  // For traversal: smooth journey
  IN_OUT: 'cubic-bezier(0.45, 0, 0.55, 1)',

  // For following a path: organic ease
  ORGANIC: 'cubic-bezier(0.22, 1, 0.36, 1)',
} as const;

// The exploration tempo — slightly deliberate
// This isn't a productivity tool. It's a thinking space.
// Each transition has room for the mind to register what it's seeing.
```

### Visual Encoding Reference

```typescript
// visual.ts — the perceptual language of this interface

// Entity type → shape (perceptible without reading)
const ENTITY_SHAPES: Record<EntityType, ShapeConfig> = {
  gene:       { shape: 'circle',       hue: 210 }, // The code
  protein:    { shape: 'roundedRect',  hue: 150 }, // The machinery
  metabolite: { shape: 'diamond',      hue: 45  }, // The currency
  pathway:    { shape: 'hexagon',      hue: 280 }, // The system
  phenotype:  { shape: 'pill',         hue: 15  }, // The outcome
};

// Causal direction → edge marker + color
const EDGE_SEMANTICS: Record<CausalDirection, EdgeStyle> = {
  activates:  { marker: 'arrow',   color: '--edge-activate', label: '→' },
  inhibits:   { marker: 'flathead', color: '--edge-inhibit', label: '⊣' },
  regulates:  { marker: 'arrow',   color: '--edge-regulate', label: '→' },
  associates: { marker: 'none',    color: '--edge-associate', label: '—' },
};

// Confidence → stroke pattern (peripherally visible)
const CONFIDENCE_PATTERN: Record<string, string> = {
  established: 'none',       // Solid — certainty
  supported:   '8 4',        // Long dash — good evidence
  preliminary: '4 4',        // Short dash — emerging
  inferred:    '2 4',        // Dots — computational prediction
};

// Focus state → visual weight
function nodeSize(entity: BiologicalEntity, exploration: ExplorationState): number {
  if (entity.id === exploration.focused) return 24;          // Strong center
  if (exploration.highlighted_path.includes(entity.id)) return 18;  // In the story
  if (exploration.expanded.has(entity.id)) return 14;        // Visible neighborhood
  return 10;                                                  // Background
}

function edgeOpacity(edge: CausalRelation, exploration: ExplorationState): number {
  const inPath = exploration.highlighted_path.includes(edge.source)
    && exploration.highlighted_path.includes(edge.target);
  if (inPath) return 1.0;

  const nearFocus = edge.source === exploration.focused
    || edge.target === exploration.focused;
  if (nearFocus) return 0.8;

  // Background edges: visible but not competing
  return 0.15;
}
```

---

## 5. VALIDATE Experientially and Analytically

### Phenomenological Validation

**Dwelling test**: Open the network with a realistic dataset (500+ nodes, 2000+ edges). Don't start a task. Just be in it. Pan around. Zoom in and out.
- Does it feel like a landscape? Can I develop a sense of "neighborhoods"?
- Is the dark background calming for extended sessions, not oppressive?
- Do the cluster regions give a sense of territory?
- Is the organic layout variation perceptible but not distracting?

**Atmospheric coherence**: Move from overview → focused node → detail panel → back to overview.
- Does the atmosphere hold through all states?
- Does the detail panel feel continuous with the network, not bolted on?
- Do transitions maintain the sense of being in a place?
- Does the dark warmth persist? Any jarring brightness changes?

**Emotional arc test**: Trace a causal path from gene variant to phenotype.
- Initiating the search: is there anticipation?
- Path highlighting: does it unfold, or appear all at once?
- Following the highlighted path: can you trace it as a story?
- Arriving at the phenotype: does it feel like understanding, like resolution?

**Somatic check**: After 30 minutes of exploration with real research questions.
- Leaning in with engaged focus? → good
- Tension in shoulders from struggling to parse? → hierarchy problem
- Eyes strained from reading small text? → rendering problem
- Restless from lack of engagement? → invitation problem
- Calm, absorbed, occasionally excited by a discovery? → ideal

**Resonance test**: Show to a biologist.
- "Does this feel like biology?" Not "is the data correct" — does the *experience* of using it feel like how you think about these systems?
- Do they naturally use causal language ("this activates that, which leads to...") when describing what they see?
- Do they orient in the space using biological concepts ("the inflammatory pathway is over there") rather than UI concepts ("the left side of the screen")?

**Expert witness**: Have a domain expert explore a question they actually care about.
- Where do they get confused?
- Where do they say "oh, interesting"?
- Where do they say "that's not quite right" — about the visual encoding, the spatial arrangement, the way confidence is shown?
- Any "something feels off" responses? (These are the most valuable findings.)

### Analytical Validation

**Cognitive Load Assessment**:

| Flow | Required Chunks | Acceptable? |
|------|-----------------|-------------|
| Browse network | Goal (1) + Current location (1, spatial) = 2 | ✓ |
| Focus on entity | Goal (1) + Focused entity (1) + Connections (spatial) = 2 | ✓ |
| Trace causal path | Goal (1) + Path (1, externalized) + Endpoints (1) = 3 | ✓ |
| Compare evidence | Goal (1) + Path (1) + Evidence A (1) + Evidence B (1) = 4 | ✓ (at limit) |

**Perceptual Fidelity**:
- [x] Entity types distinguishable by shape without reading labels
- [x] Causal direction visible in edge rendering at all zoom levels
- [x] Confidence level encoded in stroke pattern — peripherally detectable
- [x] Focus state creates clear visual hierarchy (strong center)
- [x] Spatial layout stable across interactions (spatial memory works)
- [x] Cluster regions visible at low zoom (levels of scale)

**Living Structure**:
- [x] Strong centers: focused node organizes the visible network
- [x] Levels of scale: cluster → node → annotation, each a complete view
- [x] Good shape: space between clusters is positive, cluster regions have form
- [x] Boundaries: inter-cluster space is a transition zone, not a void
- [x] Not-separateness: detail panel flows from focused entity
- [x] Roughness: organic layout variation, hand-tuned padding
- [x] The void: background space is calm, holds the network, has presence

**Red Flag Check**:
- [x] No hidden state — exploration state fully visible (trail, bookmarks, highlights)
- [x] Same action always produces same result
- [x] Navigation uses spatial memory, not path memory
- [x] System behavior predictable — click = focus, path = highlight, zoom = levels of scale
- [x] Interface is alive — dwelling test passed

---

## Key Decisions Log

### Why Dark Background?

**Conventional**: Light backgrounds for "clean" interfaces.
**Chosen**: Dark with warm undertone (oklch 0.13).

**Reasoning**:
- Extended exploration sessions (30-90 min) — dark is less fatiguing
- Color signals pop against dark — the perceptual language is louder
- Atmospheric quality: dark feels like an immersive environment, light feels like a document
- Biological visualization tradition aligns with this choice
- The warm undertone (not pure neutral) prevents the "cold terminal" feeling

### Why Organic Layout with Roughness?

**Conventional**: Clean force-directed layout snapped to grid.
**Chosen**: Force-directed with causal flow + slight organic variation.

**Reasoning**:
- This is biology — the visual should feel grown, not manufactured
- Mechanical precision creates "dead correctness" — passes every check, feels lifeless
- Slight variation activates visual interest (Ramachandran's perceptual appetite for contrast)
- Deterministic randomness means the same network always looks the same — spatial memory works
- Alexander's roughness: the evidence of a shaping intelligence, not a stamping machine

### Why Stroke Pattern for Confidence?

**Conventional**: Color opacity or a separate badge for confidence level.
**Chosen**: Stroke dash pattern (solid / long dash / short dash / dots).

**Reasoning**:
- Peripherally detectable — you can see confidence without reading a label
- Color is already carrying entity type and causal direction — don't overload it
- Pattern creates visual texture — high-confidence regions have solid, certain visual quality; uncertain regions look tentative. The *texture* of the network communicates its epistemic state.
- Accessible — works in grayscale, for colorblind users

### Why Exploration Trail (Patina)?

**Conventional**: No history of exploration.
**Chosen**: Subtle dotted trail showing where you've been.

**Reasoning**:
- Extended sessions need wayfinding support — "where have I looked?"
- Creates the sense of inhabiting a space over time, not just viewing snapshots
- Helps users avoid re-exploring the same territory
- The trail is subtle (0.2 opacity, dashed) — it's patina, not a primary visual
- Supports the felt quality of *dwelling* — your presence leaves a trace

### Why Detail Panel as Extension, Not Sidebar?

**Conventional**: Sidebar with node information.
**Chosen**: Panel that visually connects to the focused entity.

**Reasoning**:
- Not-separateness (Alexander): the detail is a zoom into the network, not a departure from it
- Visual connection (colored border matching entity hue) maintains the sense of being in one continuous space
- Position is stable (right side) but felt relationship to the network is maintained
- Scrolling the panel to read mechanism text doesn't break spatial context — the network is still there
