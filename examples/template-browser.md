# Worked Example: Template Browser Interface

Complete implementation chain from felt situation to shipping code.

This example uses a real problem: browsing and selecting action templates from a large collection, filtered by location and topic. The user is someone who cares about an issue and wants to act on it — write to their representative, file a comment, join a campaign.

---

## 1. GROUND in Felt Situation

### The Felt Reality

**Who is here.** Someone motivated. They've read something that made them angry, or hopeful, or determined. They've arrived at this interface because they want to *do something* — not browse abstractly but find the right vehicle for action they already feel ready to take.

**What it feels like.** The emotional ground-tone is purposeful urgency with uncertainty about *how*. They know what they care about; they don't know what's available or which template fits their situation. There's energy here — the momentum of caring about something — and the interface's job is to channel that energy toward effective action, not dissipate it with friction or confusion.

Two modes:
- **Mission-driven**: Found the issue, determined to act. Energy is high, patience for browsing is low. They want to find the right template fast and move to customizing it.
- **Discovery-driven**: Checking in between tasks, seeing what's available. Energy is lower, openness to exploration is higher. They want to be invited into action they hadn't considered.

Both need: quick assessment of fit, visible progress toward commitment, and the sense that the platform respects their time and intelligence.

**The somatic ground-tone**: Leaning forward slightly. Ready to act but not sure where to click. The interface should meet this energy — responsive, clear, progressive. Not slow and contemplative (this isn't a reading experience) and not frantic (this isn't crisis response). Purposeful.

### Cognitive State

**Conceptual Level**:
- Not "browse a list" → "discover relevant opportunities for action"
- Not "filter templates" → "progressively focus on what matters to me"
- Not "view template" → "build confidence this is the right action"
- Not "select template" → "commit to this as my vehicle for expression"

**Resource Availability**:
- Working memory: Must hold their issue/goal + current filter state + comparison criteria. This is 3-4 chunks already. The interface must externalize filter state completely — visible chips, not remembered selections.
- Attention: Scanning mode (browsing titles) → Focal mode (evaluating a candidate). The transition between these modes should be smooth and reversible.
- Expertise: Likely unfamiliar with available templates and political vocabulary. Discovery must work through recognition, not recall.

**Temporal Context**:
- Mission-driven users: 2-5 minutes to find and select. Flow matters less than clarity.
- Discovery-driven users: 5-15 minutes browsing. Invitation matters more than speed.
- Both: easy resumption if interrupted, clear sense of progress.

### Perceptual Channels

**Primary**: Visual focal — reading template titles and summaries, evaluating fit.
**Secondary**: Visual peripheral — scanning the list, noticing result count changes, seeing applied filters.
**Supporting**: Spatial memory — remembering where promising templates were in the list.

---

## 2. MAP to Experiential Qualities & Perceptual Primitives

### Experiential Qualities

**Atmosphere: Capable and inviting.**
This is a civic platform — the atmosphere should feel trustworthy, purposeful, and slightly warm. Not corporate-sterile (this is about democratic participation, not productivity). Not casual (the actions have real consequences). The visual quality should say: *you're in a serious place that's genuinely on your side.*

Light background — this is a reading-heavy interface with short sessions, not a monitoring tool. Clean without being cold. Enough color to feel alive, not so much that it competes with the content.

**Resonance: Civic agency made tangible.**
Templates aren't database records — they're vehicles for democratic participation. The interface should make each template feel like a real action with real recipients and real impact, not an item in a catalog. The "347 sent" count isn't a popularity metric; it's a signal that other people like you took this action. Social proof as democratic solidarity.

**Invitation: What can I do about this?**
The primary experiential quality should be invitation to act. When you arrive, the interface should answer: "here are things you can do." Not "here is our database." Every element should orient toward action — the template card should feel like something you pick up and use, not something you inspect.

**Tension and resolution.**
- Tension: "I care about this issue but I don't know what to do about it." The arrival state.
- Progressive resolution: Each filter narrows the space. Each card scanned is a possibility assessed. The count dropping is the space clarifying.
- Resolution: Selecting a template and reading the detail. "This is the one." The confirm action is the culmination — commitment to act.

**Presence.**
The interface should feel responsive to your intentions. Filters apply instantly. Selections highlight immediately. The result count updates in the same frame. This isn't presence in the deep "alive system" sense — it's the snappier presence of a tool that never makes you wait, never makes you wonder if your click registered.

### Perceptual Primitives

**Figure-Ground**: Templates are figure; filters, chrome, and navigation are ground. The template list should carry the most visual weight. Filters should be visible but not competing.

**Channel Bandwidth**: The template list is scanned peripherally at ~2 bits/sec per visible card — enough for title + target type tag, not enough for summary text. The detail panel is read focally at ~50 bits/sec — full mechanism descriptions, evidence, customization options. Design cards for peripheral assessment; design the detail panel for focal reading. Putting information that requires focal reading onto cards wastes the user's scanning time.

**Grouping**: Templates within a topic should be visually related. The topic filter doesn't just reduce the count — it reveals a coherent cluster.

**Change Detection**: When a filter is applied, the list updating is the primary feedback. The result count changing is secondary but peripherally important — it confirms the filter had effect.

**Recognition over Recall**: Show available filter options (don't require typing categories). Show template targets visually (don't require knowing legislative terminology). Show applied filters explicitly (don't require remembering what's active).

**Spatial Stability**: Template positions should be stable after filtering. Removing items, not resorting. "That template was near the top" should remain true after adding a filter.

---

## 3. DESIGN as Living Structure

### Data Structure

```typescript
// Template as the user conceives it — a vehicle for action
interface Template {
  id: string;
  title: string;
  summary: string;           // One-line scannable description
  topic: Topic;              // Categorization user understands
  targetType: TargetType;    // Who receives this (Congress, corporate, etc.)
  jurisdictions: Jurisdiction[];  // Where this applies
  popularity: number;        // Social proof — others who took this action
  recentActivity: number;    // Timeliness — is this active now?
}

// Filter state — externalized working memory
// Every applied filter is visible as a chip. Nothing hidden.
interface AppliedFilter {
  id: string;
  type: 'location' | 'topic' | 'target' | 'search';
  label: string;              // Human-readable, always
  value: unknown;
}

// View state — separate from data, separate from filters
interface BrowserState {
  templates: Template[];
  filters: AppliedFilter[];
  selectedId: string | null;
  scrollPosition: number;     // Preserved on filter changes — spatial memory
}
```

### State Architecture

Three layers, each with its own rate of change:

```typescript
// 1. Data layer — stable, loaded once
let allTemplates = $state<Template[]>([]);

// 2. Filter layer — changes with user refinement
let filters = $state<AppliedFilter[]>([]);

// 3. View layer — changes with navigation
let selectedId = $state<string | null>(null);
let scrollPosition = $state(0);

// Derived: filtered results (immediate, same frame)
const filteredTemplates = $derived(
  applyFilters(allTemplates, filters)
);

// Derived: selected template
const selectedTemplate = $derived(
  selectedId ? filteredTemplates.find(t => t.id === selectedId) : null
);

// Working memory budget:
// - Goal/issue (1 chunk) — the user brings this
// - Active filters (1 chunk) — externalized to chips
// - Current candidate (1 chunk) — externalized to selection highlight
// - Comparison criteria (1 chunk) — the user brings this
// = 4 max. Interface externalizes 2 of them.
```

### Algorithm Selection

**Filtering**: Client-side for <1000 templates (immediate response, no server round-trip). Server-side above that, with optimistic UI.
**Sorting**: Stable sort preserving relative position. Never re-rank on filter change — spatial memory depends on position stability.
**Virtualization**: Not needed until >100 visible templates. Below that threshold, the DOM cost is negligible and the simplicity is worth it.

**Timing Budget**:
- Filter application: <16ms (same frame — the user must never wonder if the filter took)
- List update: <50ms (imperceptible restructuring)
- Detail panel load: <100ms (feels immediate — causal connection between click and content)

### Living Structure in the Layout

**Strong center**: The template list. Everything else — filters, detail panel, navigation — serves the list. When no template is selected, the list fills the view. When a template is selected, the detail panel appears but the list remains visible — the center shifts but doesn't disappear.

**Levels of scale**: The browser as a whole → the template list as a scannable column → individual template cards → metadata within cards. At each level, the view is complete and meaningful.

**Good shape**: Template cards have figure (the content) and ground (the white space, the border, the gap between cards). The space between cards matters — tight enough to scan efficiently, generous enough that each card reads as a distinct object you can select.

**Boundaries**: The filter bar sits at a boundary between the user's intent (what they care about) and the available actions (what's in the database). This boundary zone should feel like a translation layer — you express your interests, and the space below responds.

**Not-separateness**: The detail panel, when it appears, should feel like an expansion of the selected card — not a separate component. Visual continuity between the selected card's highlight and the detail panel's content. The slide-in animation should feel like the detail is *unfolding from* the selection.

---

## 4. IMPLEMENT as Unified System

### Component Structure

```svelte
<!-- TemplateBrowser.svelte -->
<script lang="ts">
  import type { Template, AppliedFilter, Jurisdiction } from '$lib/types';
  import { TIMING, EASING } from '$lib/constants';

  let {
    templates,
    userLocation,
    onSelect
  }: {
    templates: Template[];
    userLocation: Jurisdiction | null;
    onSelect: (template: Template) => void;
  } = $props();

  // Filter state — externalized working memory
  // Pre-populate with location if known — one less thing to configure
  let filters = $state<AppliedFilter[]>(
    userLocation
      ? [{ id: 'location', type: 'location', label: userLocation.name, value: userLocation }]
      : []
  );

  // View state
  let selectedId = $state<string | null>(null);

  // Derived: filtered results
  const filteredTemplates = $derived(
    applyFilters(templates, filters)
  );

  const resultCount = $derived(filteredTemplates.length);

  const selectedTemplate = $derived(
    selectedId ? filteredTemplates.find(t => t.id === selectedId) : null
  );

  // Filter operations
  function addFilter(filter: AppliedFilter) {
    if (filters.some(f => f.id === filter.id)) return;
    filters = [...filters, filter];
  }

  function removeFilter(id: string) {
    filters = filters.filter(f => f.id !== id);
  }

  function clearFilters() {
    // Keep location — it's their context, not a filter they chose
    filters = filters.filter(f => f.type === 'location');
  }

  function selectTemplate(id: string) {
    selectedId = selectedId === id ? null : id;
  }

  function confirmSelection() {
    if (selectedTemplate) {
      onSelect(selectedTemplate);
    }
  }
</script>

<!-- Layout: filter bar (boundary) | facets (ground) + list (figure) + detail (focal) -->
<div class="template-browser">

  <!-- Filter bar — the boundary between intent and available actions -->
  <header class="filter-bar">
    <div class="filter-chips">
      {#each filters as filter (filter.id)}
        <button
          class="filter-chip"
          class:location={filter.type === 'location'}
          onclick={() => removeFilter(filter.id)}
          aria-label="Remove filter: {filter.label}"
        >
          <span class="chip-label">{filter.label}</span>
          <span class="chip-remove" aria-hidden="true">×</span>
        </button>
      {/each}

      {#if filters.length > 1}
        <button class="clear-all" onclick={clearFilters}>
          Clear all
        </button>
      {/if}
    </div>

    <!-- Result count — peripheral resolution signal -->
    <div class="result-count" aria-live="polite">
      {resultCount} template{resultCount !== 1 ? 's' : ''}
    </div>
  </header>

  <div class="browser-content">

    <!-- Filter facets — ground, recognition-based -->
    <aside class="filter-facets">
      <FilterSection
        title="Topics"
        options={availableTopics}
        selected={filters.filter(f => f.type === 'topic').map(f => f.value)}
        onToggle={(topic) => toggleTopicFilter(topic)}
      />

      <FilterSection
        title="Target"
        options={availableTargets}
        selected={filters.filter(f => f.type === 'target').map(f => f.value)}
        onToggle={(target) => toggleTargetFilter(target)}
      />
    </aside>

    <!-- Template list — the strong center -->
    <main class="template-list">
      {#if filteredTemplates.length === 0}
        <!-- Empty state: invitation to open up, not dead end -->
        <div class="empty-state">
          <p class="empty-message">No templates match these filters.</p>
          <button class="empty-action" onclick={clearFilters}>
            Open it up
          </button>
        </div>
      {:else}
        {#each filteredTemplates as template (template.id)}
          <TemplateCard
            {template}
            selected={selectedId === template.id}
            onclick={() => selectTemplate(template.id)}
          />
        {/each}
      {/if}
    </main>

    <!-- Detail panel — unfolds from selection, not a separate view -->
    {#if selectedTemplate}
      <aside
        class="template-detail"
        transition:fly={{ x: 20, duration: TIMING.TRANSITION, easing: EASING.OUT }}
      >
        <TemplateDetail
          template={selectedTemplate}
          onConfirm={confirmSelection}
          onClose={() => selectedId = null}
        />
      </aside>
    {/if}

  </div>
</div>

<style>
  .template-browser {
    display: flex;
    flex-direction: column;
    height: 100%;
    background: var(--surface-base);
    color: var(--text-primary);
    font-family: 'Inter', system-ui, sans-serif;
  }

  /* === Filter bar — the boundary zone === */
  .filter-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.75rem 1.25rem;
    border-bottom: 1px solid var(--border);
    background: var(--surface);
  }

  .filter-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 0.375rem;
  }

  .filter-chip {
    display: inline-flex;
    align-items: center;
    gap: 0.25rem;
    padding: 0.25rem 0.625rem;
    border-radius: 100px;
    font-size: 0.8125rem;
    background: var(--chip-bg);
    border: 1px solid var(--chip-border);
    cursor: pointer;
    transition: background-color 150ms ease-out;
  }

  .filter-chip:hover {
    background: var(--chip-hover);
    border-color: var(--chip-border-hover);
  }

  .filter-chip.location {
    background: var(--location-bg);
    border-color: var(--location-border);
  }

  .chip-remove {
    font-size: 0.75rem;
    opacity: 0.5;
    transition: opacity 100ms ease-out;
  }

  .filter-chip:hover .chip-remove {
    opacity: 1;
  }

  .clear-all {
    font-size: 0.75rem;
    color: var(--text-tertiary);
    background: none;
    border: none;
    cursor: pointer;
    padding: 0.25rem 0.375rem;
  }

  .clear-all:hover {
    color: var(--text-secondary);
  }

  .result-count {
    font-size: 0.875rem;
    color: var(--text-secondary);
    font-variant-numeric: tabular-nums;
  }

  /* === Main content — three zones === */
  .browser-content {
    display: grid;
    grid-template-columns: 200px 1fr auto;
    flex: 1;
    overflow: hidden;
  }

  .filter-facets {
    padding: 1rem;
    border-right: 1px solid var(--border);
    overflow-y: auto;
    background: var(--surface-subtle);
  }

  .template-list {
    padding: 1rem;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 0.625rem;
  }

  .template-detail {
    width: 400px;
    border-left: 1px solid var(--border);
    background: var(--surface);
    overflow-y: auto;
  }

  .empty-state {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
    padding: 3rem 1rem;
    text-align: center;
  }

  .empty-message {
    color: var(--text-secondary);
    font-size: 0.9375rem;
  }

  .empty-action {
    padding: 0.5rem 1rem;
    border-radius: 6px;
    background: var(--accent-subtle);
    color: var(--accent);
    border: 1px solid var(--accent-border);
    cursor: pointer;
    font-size: 0.875rem;
    transition: background-color 150ms ease-out;
  }

  .empty-action:hover {
    background: var(--accent-subtle-hover);
  }
</style>
```

### Template Card Component

```svelte
<!-- TemplateCard.svelte -->
<script lang="ts">
  import type { Template } from '$lib/types';

  let {
    template,
    selected,
    onclick
  }: {
    template: Template;
    selected: boolean;
    onclick: () => void;
  } = $props();
</script>

<!-- Each card is an action you could take, not a data record you inspect -->
<button
  class="template-card"
  class:selected
  {onclick}
  aria-pressed={selected}
>
  <h3 class="card-title">{template.title}</h3>
  <p class="card-summary">{template.summary}</p>

  <div class="card-meta">
    <span class="card-target">{template.targetType}</span>
    <span class="card-activity">
      {template.popularity} sent
    </span>
  </div>
</button>

<style>
  .template-card {
    display: flex;
    flex-direction: column;
    gap: 0.375rem;
    padding: 0.875rem 1rem;
    border-radius: 8px;
    border: 1px solid var(--border);
    background: var(--surface);
    text-align: left;
    cursor: pointer;
    transition:
      border-color 150ms ease-out,
      box-shadow 150ms ease-out,
      background-color 150ms ease-out;
  }

  .template-card:hover {
    border-color: var(--border-hover);
    background: var(--surface-hover);
  }

  .template-card.selected {
    border-color: var(--accent);
    box-shadow: 0 0 0 2px var(--accent-subtle);
  }

  .card-title {
    font-size: 0.9375rem;
    font-weight: 600;
    color: var(--text-primary);
    line-height: 1.3;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }

  .card-summary {
    font-size: 0.8125rem;
    color: var(--text-secondary);
    line-height: 1.45;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }

  .card-meta {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    font-size: 0.6875rem;
    color: var(--text-tertiary);
    margin-top: 0.125rem;
  }

  .card-target {
    padding: 0.0625rem 0.375rem;
    border-radius: 3px;
    background: var(--tag-bg);
    font-weight: 500;
    letter-spacing: 0.01em;
  }

  .card-activity {
    font-variant-numeric: tabular-nums;
  }
</style>
```

### Timing Constants

```typescript
// timing.ts — tempo for purposeful action
export const TIMING = {
  // Immediate — filter application, selection highlight
  INSTANT: 0,

  // Snap — small UI acknowledgments
  SNAP: 100,

  // Transition — panel slides, view changes
  TRANSITION: 200,

  // Reveal — content loading
  MOVE: 300,
} as const;

export const EASING = {
  // Default: deceleration — arriving
  OUT: 'cubic-bezier(0.33, 1, 0.68, 1)',

  // For elements entering
  IN: 'cubic-bezier(0.32, 0, 0.67, 0)',

  // For continuous motion
  IN_OUT: 'cubic-bezier(0.65, 0, 0.35, 1)',
} as const;
```

---

## 5. VALIDATE

### Phenomenological Validation

**Dwelling test**: Open the browser with 200+ templates and no filters. Sit with it.
- Does it feel like a place with real opportunities, or a database dump?
- Is there invitation to start filtering, or does the volume feel overwhelming without guidance?
- Does the empty filter bar feel like a question waiting to be answered?

**Atmospheric coherence**: Move through the full flow — arrive → filter → scan → select → read detail → confirm.
- Does the atmosphere hold through every state? The filter bar, the card list, the detail panel — do they feel like one space?
- Does the detail panel feel like an expansion of the selected card, or a separate view that replaced context?
- Does the empty state feel inviting, or like a dead end?

**Emotional arc test**: Start from "I care about climate policy" and end at "I'm sending this letter."
- Arriving with filters empty: is there a slight productive tension? ("So many options — let me focus.")
- Adding a topic filter: does the count dropping feel like resolution? ("Good, narrowing down.")
- Scanning filtered results: does each card feel assessable in a glance?
- Selecting a template: does the detail panel feel like commitment deepening?
- Confirming selection: does it feel like a decision, like agency? ("This is my action.")

**Somatic check**: After browsing for 10 minutes, switching between mission-driven and discovery-driven modes.
- Leaning in with purpose? → good
- Frustrated by not finding relevant templates? → filtering or categorization problem
- Bored by sameness? → card design or lack of visual differentiation
- Clicking confidently? → good
- Hesitating before clicks, unsure what will happen? → affordance problem

**Resonance test**: Show to someone who has actually written to their representative.
- Does it feel like a civic tool? Not a shopping catalog, not a government form.
- Does "347 sent" feel like solidarity, or just a number?
- Does selecting a template feel like choosing a megaphone, or filling out a form?

### Analytical Validation

**Cognitive Load Assessment**:

| Flow | Required Chunks | OK? |
|------|-----------------|-----|
| Initial browse | Goal (1) + Scanning (1) = 2 | ✓ |
| Add filter | Goal (1) + Current filters (1, externalized) + New filter (1) = 3 | ✓ |
| Evaluate template | Goal (1) + Filters (1, externalized) + Candidate (1) + Criteria (1) = 4 | ✓ |
| Compare templates | Goal (1) + Candidate A (1) + Candidate B (1) + Criteria (1) = 4 | ✓ (list visible alongside detail) |

**Perceptual Fidelity**:
- [x] Template titles scannable without full reading (figure-ground, line clamp)
- [x] Filter state peripherally visible (chips always in view)
- [x] Result count updates instantly (change detection feedback)
- [x] Card visual hierarchy works: title > summary > metadata
- [x] Template positions stable after filtering (spatial memory preserved)
- [x] Detail panel position stable (always right side)
- [x] Selected card visually connected to detail panel

**Living Structure**:
- [x] Strong center: template list carries primary visual weight
- [x] Good shape: cards have figure (content) and ground (gaps, borders)
- [x] Boundaries: filter bar is active zone between intent and results
- [x] Not-separateness: detail panel flows from selected card's highlight
- [x] Levels of scale: browser → list → card → metadata, each a complete view

**Red Flag Check**:
- [x] No hidden state affecting behavior
- [x] Same action always produces same result
- [x] Navigation doesn't require remembering path
- [x] All filters visible and removable
- [x] System behavior predictable from visible state
- [x] Empty state is invitation, not dead end

---

## Key Decisions Log

### Why Filter Chips Instead of Form?

**Conventional**: Filter sidebar with checkboxes.
**Chosen**: Horizontal filter chips in a bar above the list.

**Reasoning**:
- Chips externalize working memory — applied constraints are visible objects, not remembered selections
- Each chip is independently removable — reversibility is a gesture, not a process
- Chips above the list keep filters peripheral to the primary scanning task
- The filter bar becomes a boundary zone — your expressed intent, visible as tangible objects, shaping the space below

### Why Detail Panel Instead of Modal?

**Conventional**: Click template → modal with details.
**Chosen**: Side panel that slides in alongside the list.

**Reasoning**:
- Modal breaks spatial context — the list disappears, your position is lost
- Panel maintains list visibility for comparison and orientation
- Panel position is stable (right side) — spatial memory works
- The panel can be dismissed by selecting a different card or clicking again — no "close" gesture needed, just continued browsing
- The selected card's highlight and the panel's content feel continuous — one focus, not two components

### Why Stable Sort Instead of Relevance Re-rank?

**Conventional**: Re-sort by relevance after each filter change.
**Chosen**: Stable filter that removes non-matching items without reordering.

**Reasoning**:
- Spatial memory: "that template was near the top" remains true after filtering
- Prevents the disorientation of "where did it go"
- Each filter change feels like the space clarifying, not rearranging
- The experiential arc of filtering is resolution (noise dropping away), not reorientation (everything moving)

### Why No Prominent Search Box?

**Conventional**: Search bar as primary interaction.
**Chosen**: Faceted filters primary, search secondary.

**Reasoning**:
- Search is recall — the user must know the right terminology
- Facets are recognition — the user sees what's available and selects
- Discovery mode benefits from browsing, not retrieval
- Most users arriving at a civic action tool don't know the vocabulary of available templates
- Search is available for power users who know what they want, but it's not the front door

### Why "Open it up" Instead of "No Results Found"?

**Conventional**: "No results found. Try different search terms."
**Chosen**: "No templates match these filters." + "Open it up" button.

**Reasoning**:
- "No results found" is a dead end — the system telling you it failed. Energy dissipates.
- "Open it up" is an invitation — the system suggesting a next move. Energy redirects.
- The language implies the space is still there, just constrained too tightly. Removing filters isn't undoing damage — it's widening the lens.
- The empty state is intentional emptiness with presence, not absence.
