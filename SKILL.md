---
name: perceptual-engineering
description: Design and engineer software interfaces as inhabited worlds — environments where data structures, rendering, timing, and interaction are unified expressions of how humans perceive, feel, predict, and make meaning. Use when building complex information interfaces, spatial navigation, real-time awareness systems, or any UI where user understanding and felt experience — not just usability — are critical. Goes beyond cognitive efficiency to achieve experiential wholeness through embodied interaction, living structure, and emotional resonance.
---

# Perceptual Engineering

Build software interfaces that people inhabit, not operate. Data structures, rendering, timing, and interaction are all expressions of the same understanding: how humans perceive, feel, predict, and make meaning through embodied engagement with their world.

## The Core Commitment

**The interface is a world the user inhabits.**

Not metaphorically. Every organism lives inside a perceptual world structured by what matters to it (Uexküll's *Umwelt*). A surgeon's world during an operation is tissue planes and bleeding points. A researcher's world is patterns emerging from noise. A founder's world is runway, traction, and signal.

The question for any interface is not "can the user process this" but **what world does this bring into being, and is it one where the user's concerns come alive as perceivable, actable structure?**

You are not decorating a backend. You are not optimizing information throughput. You are constructing a habitat for a specific kind of cognitive-emotional life — a space where:

- Data structures determine what mental models are natural vs. forced
- State management either aligns with or fights working memory
- Rendering serves specific perceptual channels with appropriate bandwidth
- Timing matches human prediction and expectation curves
- Interaction builds accurate understanding of system behavior
- **The whole coheres into a place that feels alive to be in**

**Beauty is the presence of life, not the absence of friction.**

When an interface achieves experiential wholeness, you experience something that goes beyond efficiency: the structure of the problem made manifest in a form your whole being — visual system, body, emotions, intuitions — can grasp.

Some interfaces achieve this by disappearing — so aligned with your perceptual processes that using them is like looking through a perfectly clean window. You see the task, not the glass. This is the right quality for transactional tools: a civic action browser, a checkout flow, a settings panel.

Other interfaces achieve it by becoming a place you inhabit — a world you think inside, where the exploration IS the work. This is the right quality for creative, analytical, and discovery tools: a biological network explorer, a code editor, a design surface.

Both are alive. The question is whether the life serves the task by getting out of the way or by drawing you in.

→ See `beauty.md` for the full language of living interfaces.

---

## The Fundamental Loop

Every interface decision follows this cycle:

```
GROUND → MAP → DESIGN → IMPLEMENT → VALIDATE
```

Each phase has both an analytical dimension (cognitive science, perceptual constraints) and an experiential dimension (felt quality, embodied meaning, emotional resonance). Neither is optional. The analytical catches errors the experiential misses; the experiential catches deadness the analytical can't detect.

---

### 1. GROUND in Felt Situation

Before "what should this do?", inhabit the user's world.

#### Felt Situation (Primary)

Before cognitive resources, before task analysis — what is the emotional reality of being this person in this moment?

**Somatic ground-tone.** The body has already evaluated the situation before conscious analysis begins (Damasio's somatic markers). A doctor scanning patient vitals at 3am during a long shift. A founder looking at runway numbers. A researcher seeing an unexpected pattern emerge from data. The felt quality of each situation — tension, curiosity, vigilance, dread, quiet excitement — determines everything about what the interface must support or transform.

Ask:

- **What does this situation feel like in the body?** Tension, openness, urgency, calm focus, scattered attention, determination. This is the emotional ground-tone the interface either honors or violates.
- **What matters here?** Not information priority in the abstract — what carries weight for this person? What are the stakes? What would relief feel like? What would insight feel like?
- **What kind of engagement?** Not "sustained attention vs. monitoring" but — is this person *dwelling* (being present with ongoing state), *searching* (hunting for something specific), *crafting* (building something with care), *watching* (maintaining vigilance), *navigating* (moving through a space of possibilities), *discovering* (following curiosity into the unknown)? Each has a qualitatively different felt character that the interface must match.

#### Cognitive State (Secondary)

Now assess the analytical dimensions that constrain the design:

- What is the user accomplishing at the conceptual level?
  - Not "filter a list" → "constrain possibility space to find target"
  - Not "view dashboard" → "maintain ambient awareness of system state"
  - Not "configure settings" → "build mental model of system behavior"

**Resource Availability**
- Working memory: 4±1 chunks in active maintenance
- Attention: Sustained focus vs. peripheral monitoring
- Processing: Reaction time vs. deliberation
- Expertise: Novice confusion vs. expert chunking (Polanyi's tacit knowledge — experts attend *from* the tool *to* the task)

**Temporal Context**
- Interruption-driven → needs resumability, state preservation
- Flow-state work → minimize context switches, maintain immersion
- Periodic monitoring → glanceability, change detection
- Learning/exploration → discovery scaffolding, safe experimentation

**Perceptual Channels**
- Visual focal: High-acuity, serial, conscious, ~50 bits/sec, limited to fovea (~2°)
- Visual peripheral: Low-acuity, parallel, preconscious, ~2 bits/sec per item, high capacity
- Motion: Separate pathway, processes before form recognition, strongest peripheral signal
- Auditory: Temporal precision, parallel to visual, spatial localization

These bandwidths matter for sizing decisions: a card in a list must be assessable at peripheral bandwidth (~2 bits/sec = status + category). Detail panels serve focal bandwidth (~50 bits/sec = reading, evaluating). Mismatching content to channel — putting readable text where only peripheral scanning is available — is a structural error, not a styling issue.

---

### 2. MAP to Experiential Qualities & Perceptual Primitives

What must this interface feel like, and what invariant patterns must it serve?

#### Experiential Qualities (Primary)

Before decomposing into channels and constraints, establish what the interface must embody as a whole.

**Atmosphere.** Right-hemisphere perception grasps the global gestalt in the first 50ms — before any local feature analysis (McGilchrist). The atmosphere of an interface is the first thing perceived and the last thing forgotten. Is this space calm, urgent, playful, precise, expansive, intimate, weighty, light? This isn't styling — it's the holistic quality that determines whether a user feels oriented or dislocated before reading a single word.

Every subsequent design detail either reinforces or contradicts the atmosphere. Contradictions create subtle wrongness that users feel but can't articulate. Coherence creates the felt sense of "rightness" that makes an interface feel inevitable.

**Affordance ecology.** Gibson's ecological psychology, properly applied: not "buttons look clickable" but — what does this environment invite you to do? What actions feel possible, natural, desirable? Affordances are relational — they exist between the organism and the environment. A handle affords grasping for a creature with hands. What does your interface afford for a mind in this particular felt situation?

The full ecology matters: not just individual affordances but how they compose. Does the environment as a whole invite exploration, or careful deliberation, or rapid execution? Does it feel expansive (many paths) or focused (clear direction)?

**Resonance.** When interface structure echoes the deep structure of the problem domain so precisely that using it feels like understanding. Not cognitive efficiency — felt recognition. "Yes, *this* is how it works." The data model isn't just accurate; it matches the shape of the user's intuition about the domain.

**Invitation.** The quality that draws you in, that makes you want to explore, that creates curiosity rather than just answering questions. The opposite of a form to fill out. Some interfaces make you want to dwell in them; others you want to leave as soon as possible. Invitation is the difference.

**Tension and resolution.** Great interfaces hold productive tension — showing a complex problem clearly — and allow satisfying resolution — acting on it and seeing the result. Not minimizing tension but using it. An empty search field has tension (what will I find?). Results arriving have resolution. A well-designed graph showing an anomaly has tension. The ability to drill in and understand it provides resolution. Dewey's experiential arc: every meaningful interaction has a beginning that establishes expectation, a development that builds, and a consummation where the whole achieves felt completion.

**Presence.** The sense that the interface is alive to your actions, that it responds not just correctly but with appropriate character. Related to but distinct from responsiveness. A system with presence feels like it's *with* you. One without feels like you're poking at a machine.

#### Perceptual Primitives (Secondary)

Invariant constraints from cognitive science that bound the design space:

**Attentional**
- Selective: ~1 thing at a time; switching costs 200-500ms
- Divided: Degrades rapidly; one channel must be ambient
- Sustained: Vigilance decrements after 20-30 min

**Memory**
- Working: 4±1 chunks, decay in 10-20s without rehearsal
- Spatial: Extremely robust; layout consistency enables it
- Recognition vs. Recall: Recognition fast/reliable; recall slow/error-prone

**Temporal**
- Causality: >100ms delay feels disconnected; >1s needs loading state
- Rhythm: Timing predictions develop quickly; violations feel wrong
- Habituation: Repeated stimuli become invisible (5-7 exposures)

**Predictive Processing**
Human perception is continuous prediction-error minimization:
1. Brain generates prediction of sensory input
2. Compares to actual input
3. Processes only the error/surprise
4. Updates model

"Intuitive" = matches existing predictions. Inconsistency = constant prediction failures = high cognitive load.

**Perceptual Appetite** (Ramachandran)
The brain doesn't just filter input — it actively seeks specific qualities:
- *Peak shift*: Slightly exaggerated features are more compelling than realistic ones
- *Isolation*: Removing distraction makes the essential signal rewarding to perceive
- *Perceptual problem-solving*: Grouping, completing patterns, discovering hidden structure produces pleasure
- *Contrast*: Differences are intrinsically engaging; uniformity causes habituation

A great interface doesn't just avoid friction — it feeds these appetites. There is genuine pleasure in perceiving well-structured information that optimization-only thinking ignores.

---

### 3. DESIGN as Living Structure

What data structures, state management, algorithms, and spatial configurations make the experiential qualities natural?

This phase has two dimensions that must develop together: the computational substrate (data, state, algorithms) and the living structure (spatial configuration, relational field, experiential arc).

#### Computational Substrate

**Data Structure Selection**
The data structure IS the mental model. Users experience its shape through every interaction.

- Graph data in relational tables → forces translation from spatial thinking to hierarchical queries
- Native graph structure → direct mapping to mental model of relationships

**State Architecture**
Match working memory constraints. Users track ~4 pieces of changing state.

- Local state: Component-level, doesn't affect global understanding
- Domain state: The "thing" user is working on
- App state: Mode, view settings, global config
- Never require tracking across all three simultaneously

**Timing Budgets**
- <16ms: Single frame (animation-critical)
- <100ms: Action-outcome causality
- <300ms: Complete or show progress
- >1s: Detailed progress indication

**Rendering Priority**
Match visual processing hierarchy:
1. Layout/positioning (structure apparent immediately) ~50ms
2. Shapes/boundaries (figure-ground separation) ~100ms
3. Colors/styling (visual hierarchy) ~150ms
4. Text/details (slowest to process) ~200-300ms

**Algorithm Selection**
Choose based on perceptual requirements, not just performance:
- Filtering: Client-side for <1000 items (immediate response preserves causality). Server-side above that with optimistic UI.
- Sorting: Stable sort when spatial memory matters. Re-ranking only when the user explicitly asks for it.
- Layout: Force-directed on main thread for <500 nodes. Web worker for 500-5000. Pre-computed above that.
- Virtualization: Not needed until >100 visible items. Below that, DOM simplicity wins.
- Search: Fuzzy matching for recognition-supporting interfaces. Exact matching only when precision is the task.

#### Living Structure

Alexander's properties of wholeness — observable qualities of spatial configurations that humans consistently experience as alive vs. dead. These are not decorative principles; they are structural. Apply them to layout, composition, information architecture, and interaction design.

**Levels of scale.** Not just "modular scale for typography" but genuine nested structure where each level has its own identity while participating in the whole. A dashboard has the overall view, clusters of related metrics, individual cards, elements within cards. Each level should be perceivable as a whole at its own scale.

**Strong centers.** Every view should have elements that organize attention through intensity of presence, not just through being largest. A strong center embodies the purpose of the whole — it's what the view is *about*. The most important element isn't necessarily the biggest; it's the one that most fully realizes the meaning of the space.

**Boundaries as active zones.** Boundaries are thick, active regions where inside and outside negotiate. A boundary between content areas isn't just empty space; it's a zone with its own quality that belongs to both sides. Borders, margins, and transitions should feel like places, not absences.

**Good shape.** Each element — and the spaces between elements — should have positive shape. Figure and ground are both designed. The space around a card matters as much as the card itself. Test: is every region of the layout intentional?

**Roughness and life.** Living things aren't perfectly regular. Slight organic variation — not sloppiness but the quality of having been *made* rather than stamped — creates warmth. Perfect geometric precision reads as mechanical; subtle variation reads as inhabited. This might mean slightly varied spacing in an organic layout, hand-tuned rather than formula-derived proportions, or asymmetries that create visual interest.

**The void.** Intentional emptiness that isn't just "whitespace for breathing" but a positive presence — silence that has weight. Empty space in a great interface isn't the absence of content; it's a field that holds the content, gives it room to resonate. Like silence in music — it's composed.

**Not-separateness.** Every element flows into its context. Nothing sits in isolation as a "component" in the experiential sense. The user should never perceive "sidebar, content area, header" — they should perceive a continuous, differentiated whole. Elements relate to each other: they echo, support, contrast, dialogue. This challenges pure component-based thinking — architecturally, components are fine, but experientially, the seams must be invisible.

**Experiential Arc** (Dewey)
Interaction sequences are not just timing budgets. They have the quality of experience: a beginning that establishes expectation, a development that builds, and a consummation where the whole achieves felt completion.

A search interaction: formulating intent (anticipation), submitting (commitment), watching the space transform (unfolding), arriving at results (resolution or new beginning). Each phase has emotional character. Design the arc, not just the latency.

A form submission: gathering information (preparation), clicking submit (release), seeing the result (confirmation). Does the sequence feel like something happened? Or does it just... stop?

---

### 4. IMPLEMENT as Inhabited World

#### Naming and Composition

**Name for Mental Models**
```javascript
// Bad: Implementation details
const filteredData = data.filter(item => item.timestamp > startDate);

// Good: User's conceptual operations
const visibleItems = showItemsInDateRange(allItems, dateRange);
```

**Function Composition = Cognitive Chunking**
```javascript
const result = pipeline(
  validateInput,
  applyUserConstraints,
  rankByRelevance,
  formatForDisplay
)(userData);
```

**State Mutations = User Actions**
Every user action maps to exactly one state transition. Undo/redo are inverses.

#### Embodied Interaction

Implementation should create interfaces that your body knows how to use before your mind has analyzed them (Merleau-Ponty). This goes beyond click targets and motor efficiency. It's about creating interactions where the gesture and its meaning are fused — where dragging something *feels like* moving it, where expanding something *feels like* opening it, where the motor action and the conceptual action are the same act.

The kinesthetic quality of every interaction matters: does scrolling through data feel like traversing a landscape or operating a mechanism? Does zooming into detail feel like leaning closer? These aren't decorative animations — they're the medium through which meaning becomes physically available.

```javascript
// Not just correct — kinesthetically meaningful
function handlePinchZoom(scale, center) {
  // Zoom toward where fingers are — the gesture IS the meaning
  viewport.zoom *= scale;
  viewport.center = lerpToward(viewport.center, center, 1 - (1/scale));
}

// Not just responsive — the interface moves WITH you
function handleDrag(element, delta) {
  // No animation delay — direct manipulation means direct coupling
  element.position = add(element.position, delta);
  // Connected elements follow with slight ease — they're tethered, not rigid
  element.connections.forEach(conn =>
    conn.influencePosition(delta, { spring: 0.3, damping: 0.8 })
  );
}
```

#### Tacit Integration

Expert users develop subsidiary awareness (Polanyi) — they attend *from* the tool *to* the task, like a pianist attending from the keys to the music. Implementation should support this: interfaces that become transparent not by being minimal but by being so consistently structured that the user integrates them into bodily skill.

This means deep consistency in the *grammar* of interaction — learnable patterns that eventually become automatic:

```javascript
// Consistent interaction grammar across the system:
// - Single click/tap: select, focus
// - Double click/tap: open, enter, activate
// - Long press: contextual options
// - Drag: direct spatial manipulation
// - Pinch: scale/zoom (always toward gesture center)
//
// Users don't learn rules — they develop muscle memory.
// Violating the grammar feels physically wrong.
```

**Supporting focal → subsidiary transition.** The interface must serve two qualitatively different modes of engagement — a novice looking *at* the interface and an expert looking *through* it — and the transition between them should be smooth. Progressive disclosure isn't just hiding complexity; it's creating layers that recede into subsidiary awareness as expertise develops.

#### Timing as Experiential Quality

**Easing functions encode causality:**
- `ease-out`: Decelerating (friction) — default for most interactions
- `ease-in`: Accelerating (gravity, attraction)
- `ease-in-out`: Natural motion (momentum + friction)
- `linear`: Mechanical (no real-world equivalent — avoid)

**Temporal Constants:**
```javascript
const TIMING = {
  INSTANT: 0,        // Direct user-caused state changes
  SNAP: 100,         // UI reorganization from user action
  TRANSITION: 300,   // View changes, navigation
  LOADING: 1000,     // Fetch/compute threshold for progress
};
```

**Experiential rhythm** — beyond consistent timing, interactions should have a felt tempo that matches the emotional character of the task. A monitoring dashboard has a different pulse than a creative tool. A data exploration interface breathes differently than a form submission flow. The tempo isn't just speed — it's the quality of time within the interface.

---

### 5. VALIDATE Experientially and Analytically

Validation has two layers. The phenomenological layer catches things the analytical layer can't detect — deadness, wrongness, lack of invitation. The analytical layer catches things the phenomenological layer might miss — edge cases, timing bugs, memory overload.

#### Phenomenological Validation (Primary)

**Dwelling test.** Spend time in the interface doing nothing productive. Just be in it. Does it feel like a place? Is it somewhere you'd want to think? Does this space make you feel more alive or less alive? This sounds soft but it's the most discriminating test there is. Spaces that pass every checklist can still feel dead. Spaces with minor issues can still feel alive.

**Emotional arc test** (Dewey). Walk through a complete task. Not checking for efficiency — checking for experiential quality. Does the interaction have rhythm? Is there a felt sense of beginning, development, completion? Or does it just... stop? Does each phase have appropriate emotional character?

**Somatic check** (Damasio). After using the interface for 20 minutes, what's your body doing? Tension in shoulders → fighting the interface. Relaxed alertness → flow state. Restlessness → understimulated. Calm focus → appropriate engagement. The body is an integrative measurement instrument that captures what checklists can't decompose.

**Atmosphere coherence.** Does every element contribute to the same felt quality? Or are there moments where the atmosphere breaks — a jarring color, a timing inconsistency, a layout that contradicts the overall tone? Atmospheric breaks are often more disruptive than functional bugs.

**Expert witness** (Polanyi). Have someone with deep domain expertise use it and report what feels wrong. Don't ask them to analyze — ask them to notice. Their tacit knowledge will flag things no checklist would catch. "Something about the way the data updates feels off" is valid P1 feedback even without a diagnosis.

#### Analytical Validation (Secondary)

**Cognitive Load Check**
- [ ] User holds ≤4 chunks in working memory?
- [ ] Context switches minimized?
- [ ] Recognition over recall?
- [ ] User can predict system behavior from current state?

**Perceptual Fidelity Check**
- [ ] Visual hierarchy matches information priority?
- [ ] Temporal signature consistent and predictable?
- [ ] Animations match physical causality?
- [ ] Peripheral awareness supported where needed?

**Mental Model Check**
- [ ] UI structure matches problem domain structure?
- [ ] State transitions 1:1 with user actions?
- [ ] User can build accurate model of system behavior?
- [ ] No invisible/surprising state changes?

**Living Structure Check**
- [ ] Strong centers — every view is clearly *about* something?
- [ ] Multiple levels of scale — nested wholes within wholes?
- [ ] Good shape — figure AND ground are positive?
- [ ] Boundaries are active zones, not dead gaps?
- [ ] Not-separateness — elements flow into context?
- [ ] Appropriate roughness — alive, not mechanical?

**Red Flags — Rebuild If Present**
- Users must remember invisible state
- Same action produces different results without clear cause
- Navigation requires remembering path taken
- Errors occur for inputs that seemed valid
- System behavior feels random/unpredictable
- Users need "tricks" to make it work
- **Interface passes all checks but feels dead.** Dead correctness means the analytical layer is working but the living structure is absent. Start with phenomenological validation and redesign from atmosphere outward.

→ See `validation.md` for the full validation framework.

---

## Recognition Patterns

### High-Frequency Monitoring
**Signs**: Track changing state without constant focal attention
**Reality**: Peripheral vision monitors for change; focal triggered by anomaly
**Felt situation**: Vigilance — sustained low-level tension, need for ambient confidence
**Approach**: Ambient-readable; motion/color for salience; minimize text parsing; calm baseline that makes anomalies unmissable; atmosphere should support sustained presence without fatigue

### Spatial Reasoning Task
**Signs**: Navigating relationships, structures, hierarchies, networks
**Reality**: Proprioceptive prediction and spatial memory, not symbolic lookup
**Felt situation**: Exploration — curiosity, wayfinding, building internal map
**Approach**: 2D/3D explorable space; consistent layout; navigational momentum; the space should feel *traversable* — your body should know where things are; invitation to explore

### Progressive Constraint
**Signs**: Narrowing large possibility space through iterative refinement
**Reality**: Working memory can't hold complex query logic
**Felt situation**: Hunting — directed search with growing clarity
**Approach**: Show remaining possibility space; reversible; visible query state; each constraint should feel like resolution — the space gets sharper; tension (many possibilities) resolving toward clarity

### Model Building
**Signs**: Learning system behavior, not executing known procedures
**Reality**: Mental model built through prediction-error cycles
**Felt situation**: Discovery — curiosity mixed with caution, need for safety
**Approach**: Immediate feedback; safe sandboxing; consistent causality; no hidden state; the interface should reward exploration; errors should feel informative, not punishing

### Creative Production
**Signs**: Making something — writing, designing, composing, coding
**Reality**: Iterative externalization of internal vision; the medium shapes thought
**Felt situation**: Flow-seeking — desire for immersion, friction is acutely felt
**Approach**: Minimal chrome; direct manipulation; the interface as *material* — it should have qualities the creator can feel and work with; support the tacit knowledge of the craft

### Collaborative Sense-Making
**Signs**: Multiple people constructing shared understanding
**Reality**: Social cognition — others' perspectives expand/challenge individual models
**Felt situation**: Joint attention — shared presence, need to see what others see
**Approach**: Visible presence indicators; shared state that reflects all participants; the space should feel inhabited by others; support for both convergence and productive disagreement

---

## Anti-Patterns

### Dead Correctness
Everything works, nothing is wrong, the interface is lifeless. All checklists pass. Users complete tasks efficiently. Nobody wants to use it.

This happens when: analytical optimization drives out experiential quality. Every edge is rounded, every timing is consistent, every hierarchy is clear — but the result is sterile. No atmosphere. No invitation. No tension or resolution. No resonance with the problem domain's actual character.

**Fix**: Start over from GROUND. What does this situation *feel like*? What atmosphere would honor that feeling? Rebuild structure around the felt quality rather than around the information architecture.

### Hidden State
Same action produces different results mysteriously.

```javascript
// Bad: Behavior changes on invisible mode
if (globalMode === 'edit') { edit(); }
else if (globalMode === 'view') { view(); }

// Good: Mode visible and explicit
<Button mode={currentMode} onClick={handleClick} />
```

### Async Ambiguity
User unsure if action worked or what state system is in.

```javascript
// Bad: No indication of pending/progress/completion/failure
await api.save(data);
showSuccess();

// Good: Explicit state machine with presence
const [saveState, setSaveState] = useState('idle');
// UI reflects: idle | saving | saved | error
// Each state has appropriate character, not just different labels
```

### Inconsistent Timing
Interface feels unpredictable or jerky.

```javascript
// Bad: Different durations per component
<Modal transition="200ms" />
<Sidebar transition="450ms" />

// Good: Consistent constants
const T = { FAST: 150, NORMAL: 300, SLOW: 450 };
```

### Fighting Recognition with Recall
Requiring users to remember and type instead of recognize and select.

```javascript
// Bad: Text input requiring recall
<input placeholder="Enter command..." />

// Good: Recognition-based selection
<CommandPalette options={availableCommands} />
```

### Aesthetic Anesthesia
Beautiful but emotionally flat. Gorgeous gradients, perfect typography, exquisite spacing — and no felt connection to the problem domain. The interface could be about anything. The aesthetics are generic rather than resonant.

**Fix**: Beauty must be specific. The visual language should emerge from the domain's own character. Financial data has a different visual life than biological networks. A civic engagement platform has a different atmosphere than a code editor. Start from what the domain *is* and let the aesthetics express that, rather than applying a generic "good design" template.

### Minimalism as Avoidance
Hiding complexity behind menus and progressive disclosure not because it serves the user but because showing it is hard. The user works with genuinely complex information — biological pathways, political networks, financial relationships — and the interface pretends it's simple. This forces complexity into working memory where it's fragile, instead of externalizing it into visible structure where spatial memory can hold it.

**Fix**: Show the complexity. Make the structure graspable through visual weight, spatial layout, color categories, strong centers. The goal is not simplicity but clarity of complexity.

---

## Implementation Checklist

Before shipping any interface:

**Experiential**
- [ ] Atmosphere coherent — every element contributes to the same felt quality
- [ ] Invitation present — the interface draws you in, not just serves you
- [ ] Resonance with domain — visual language emerges from the problem's character
- [ ] Experiential arcs complete — interactions have beginning, development, consummation
- [ ] Embodied interaction — gestures and meanings are fused, not mapped
- [ ] Dwelling quality — you'd want to think in this space

**Structure (Living)**
- [ ] Strong centers in every view
- [ ] Multiple levels of scale — nested wholes
- [ ] Good shape — figure AND ground
- [ ] Boundaries as active zones
- [ ] Not-separateness — elements flow into context
- [ ] Appropriate roughness — alive, not mechanical

**Structure (Computational)**
- [ ] Data structures match user's mental model of the domain
- [ ] State architecture respects working memory limits
- [ ] Information hierarchy matches visual hierarchy

**Timing**
- [ ] All similar operations use consistent durations
- [ ] Causality preserved (<100ms action-response)
- [ ] Progress indication for operations >1s
- [ ] Easing curves match physical expectations (ease-out default)
- [ ] Experiential rhythm matches the emotional character of the task

**Perception**
- [ ] Critical state changes visible peripherally
- [ ] Spatial layout stable (enables spatial memory)
- [ ] Motion used for salience, not decoration
- [ ] High-frequency information in low-frequency visual forms
- [ ] Perceptual appetite fed — pattern, contrast, resolution present

**Cognition**
- [ ] No invisible state affecting behavior
- [ ] Every action reversible or clearly destructive
- [ ] System behavior predictable from visible state
- [ ] Error prevention over error correction
- [ ] Supports focal → subsidiary transition for developing expertise

**Beauty**
- [ ] Eye lands and immediately knows where to go (<200ms)
- [ ] Space between things encodes relationships
- [ ] Color is semantic language, not decoration
- [ ] Proportions derive from considered scale (typography, spacing)
- [ ] Complexity is visible but structure is graspable in 2-3 seconds
- [ ] Interface feels like a space to inhabit, not a tool to operate
- [ ] Beauty is specific to the domain, not generic "good design"

---

## The Meta-Principle

The distinguished designer-engineer operates by:

1. Inhabiting the felt situation of the person who will use this
2. Establishing the experiential qualities the interface must embody
3. Identifying the perceptual and cognitive invariants that constrain the design
4. Finding computational primitives that map to those patterns
5. Composing living structure where engineering and experiential fidelity are one thing
6. Validating through dwelling, emotional arc, and somatic awareness — then checklists

You don't "design an interface for X" — you recognize what cognitive-emotional operation X actually is, build computational substrate that makes that operation natural, and compose it into living structure that serves the task completely.

The interface becomes what the situation demands: a window so clean you see straight through to the work, or a world so alive you think inside it. Either way — the structure of the problem manifest in a form your whole being can grasp.

---

## Quick Reference

When you need to act fast, not think deep.

**The loop**: GROUND (felt situation) → MAP (atmosphere + primitives) → DESIGN (living structure + substrate) → IMPLEMENT → VALIDATE (dwell, then checklist)

**Channels**: Focal ~50 bits/sec (reading, evaluating). Peripheral ~2 bits/sec per item (status, category). Motion detected before form. Design for the channel that's available, not the one you wish for.

**Limits**: 4±1 working memory chunks. Externalize the rest. 200-500ms attention switch cost. Recognition over recall always.

**Timing**: <16ms same-frame. <100ms causal. <300ms complete. >1s show progress. Ease-out default.

**Living structure**: Strong centers (what organizes each view). Levels of scale (nested wholes). Good shape (figure AND ground). Boundaries (active, not dead). Not-separateness (no seams). Roughness (alive, not mechanical).

**Experiential**: Atmosphere first. Then resonance (does it feel like the domain?). Invitation (do you want to be here?). Tension → resolution arcs. Presence (alive to your actions).

**Two modes of beauty**: Clean window (transactional — the interface disappears, you see the task). Inhabited world (analytical/creative — the interface is the space you think inside). Know which you're building.

**Red flags**: Hidden state. Async ambiguity. Inconsistent timing. Recall instead of recognition. Dead correctness (checklists pass, nobody wants to use it). Aesthetic anesthesia (beautiful but could be about anything).
