# Validation Framework

How to verify that an interface is both alive and correct — experientially whole and analytically sound.

Validation has two layers. The phenomenological layer catches what analysis cannot: deadness, atmospheric incoherence, lack of invitation, missing felt quality. The analytical layer catches what experience alone might miss: edge cases, timing bugs, memory overload, perceptual failures. Neither layer is optional. Together they verify that the interface is a world worth inhabiting.

---

## Phenomenological Validation (Primary)

Before any checklist, encounter the interface as a whole.

### Dwelling Test

**Method**: Spend 3-5 minutes in the interface doing nothing productive. Just be in it.

Ask yourself:
- Does this feel like a place? Could I think here?
- Does it make me feel more alive or less alive? (Alexander's "mirror of the self" test)
- Is there a quality of invitation — do I want to explore further?
- Or does it feel sterile, mechanical, like a form to fill out?

**What you're testing**: Whether the interface has *life* — the emergent quality of living structure that no individual property creates alone. An interface can have correct hierarchy, consistent timing, clear affordances, and still feel dead. The dwelling test catches this.

**If it feels dead**: Don't proceed to analytical validation. Go back to GROUND. Ask what this situation *feels like*. Rebuild the atmosphere first — the felt quality of the whole — before refining parts.

### Atmospheric Coherence Test

**Method**: Move through the interface paying attention to felt quality, not content.

Notice:
- Does every region contribute to the same atmosphere? Or do some areas break it?
- Are there moments where the emotional tone shifts unexpectedly?
- Does the visual temperature (warm/cool), density (sparse/rich), and pace (quick/measured) remain coherent?
- Do transitions between views maintain or violate the atmosphere?

**What you're testing**: Whether the interface has a unified felt quality or is a collage of separately-designed parts. Atmospheric breaks are often more disorienting than functional bugs — they create a subtle sense of "something is wrong" that users feel but can't diagnose.

**Common atmospheric breaks**:
- A modal with different visual temperature than the main interface
- Transitions that are too fast or too slow for the overall tempo
- Color saturation that spikes in one component (pulls attention, breaks calm)
- Typography that changes voice between sections
- A loading state that has different spatial density than the loaded state

### Emotional Arc Test

**Method**: Walk through one complete core task from beginning to end. Don't evaluate efficiency — evaluate experiential quality.

For each phase of the task, note:
1. **Initiation**: Is there anticipation? Does starting feel like a beginning?
2. **Development**: Does the interaction build? Does it unfold? Is there a sense of progression?
3. **Consummation**: Does completion feel like arrival? Is there a felt sense of "done"?

Or does the interaction just... start and stop, with no arc?

**What you're testing**: Whether interactions have the quality of experience (Dewey). A search that has anticipation → unfolding → resolution feels fundamentally different from one that's just input → wait → output, even if the timing is identical.

**Signs of missing arc**:
- Completion feels arbitrary — "wait, is it done?"
- No emotional difference between phases
- The result appears without a sense of arrival
- Starting a new task doesn't feel like a fresh beginning

### Somatic Check

**Method**: Use the interface for 20 minutes on a realistic task. Then check your body.

- **Shoulders**: Tension → you're fighting the interface (struggling to predict, straining to parse)
- **Jaw**: Clenched → frustration or concentration beyond what the task requires
- **Hands**: Restless → understimulated, the interface isn't engaging your motor system
- **Breath**: Shallow → anxiety or tension; deep and even → calm engagement
- **Eyes**: Strained → too much focal parsing; relaxed → appropriate use of peripheral vision
- **Posture**: Leaning in → engaged; leaning back → disengaged or overwhelmed

**What you're testing**: Whether the interface creates appropriate somatic state for the task. The body is an integrative instrument that captures what checklists can't decompose (Damasio). If the task is monitoring and your body is tense, the interface is creating inappropriate urgency. If the task is creative production and your body is restless, the interface isn't engaging you.

### Resonance Test

**Method**: Look at the interface and ask: "Could this be about anything else?"

- If the visual language, spatial structure, and interaction quality feel generic — applicable to any domain — the interface lacks resonance.
- If the interface feels like it couldn't be about anything *other* than this specific domain — if the aesthetics emerge from the problem's character — resonance is present.

**What you're testing**: Whether beauty is specific or generic. Aesthetic anesthesia — gorgeous but emotionally disconnected from the domain — is as much a failure as ugliness. Financial data should feel like financial data. Biological networks should feel like biological networks.

### Expert Witness

**Method**: Have someone with deep domain expertise use the interface. Don't ask them to evaluate — ask them to *notice*.

Prompt them:
- "What feels right? What feels off?"
- "Where did you feel confident? Where did you hesitate?"
- "Does this match how you think about this domain?"

**What you're testing**: Tacit knowledge (Polanyi) — the integrated expertise that can't be decomposed into explicit rules. An expert will feel misalignments between the interface structure and the domain structure that no amount of analytical validation would catch. "Something about how the data flows doesn't feel right" is a P1 finding.

---

## Analytical Validation

After phenomenological validation confirms the interface is alive, verify precision.

### Pre-Implementation Validation

Before writing code, simulate the experience.

#### Temporal Simulation

**Method**: Physically wait the durations.

1. Set a timer for each interaction's timing constant
2. Perform the mental action, wait the duration, observe the mental response
3. Notice:
   - Where you feel impatient (timing too long)
   - Where you feel rushed (timing too short)
   - Where the rhythm breaks
   - **Where the experiential arc feels incomplete**

**Example**:
```
User clicks submit → wait 0ms → button depresses
→ wait 100ms → loading spinner appears
→ wait 800ms → result appears
→ wait 300ms → success animation completes

Total: 1200ms

Does this feel right? Is the 100ms gap before spinner noticeable?
Is 800ms too long without progress indication?
Does the completion feel like arrival or just cessation?
```

#### Spatial Simulation

**Method**: Trace eye movements on paper/whiteboard.

1. Sketch the layout (doesn't need to be pretty)
2. Mark the entry point (where does the eye land first?)
3. Trace the expected scan path
4. Notice:
   - Efficient or chaotic movement?
   - Do you find information or search for it?
   - Are related items grouped or scattered?
   - Does hierarchy guide the eye correctly?
   - **Is there a strong center? Does the layout have good shape?**

**Questions to answer**:
- [ ] Can you extract the primary information in <200ms?
- [ ] Is the scan path mostly linear/predictable?
- [ ] Do you ever have to search (bad) vs. navigate (good)?
- [ ] Do figure AND ground have positive shape?
- [ ] Is there a clear strong center — what this view is *about*?

#### Motor Simulation

**Method**: Physically gesture the interactions.

1. Air-gesture through the complete interaction sequence
2. Notice:
   - Natural or awkward movements?
   - Repetitive motions that would cause strain?
   - **Does the gesture feel like the meaning?**
   - Click target sizes (minimum 44px touch, 24px cursor)

**Questions to answer**:
- [ ] Can the interaction complete without looking at controls?
- [ ] Are motor patterns learnable/automatable?
- [ ] Do gestures and meanings fuse? (dragging feels like moving, expanding feels like opening)
- [ ] Any precision requirements that would slow users down?

#### Cognitive Walkthrough

**Method**: Role-play as user with limited knowledge.

For each step of the interaction:

1. **Will the user know what to do?**
   - Is the correct action visible and obviously correct?

2. **Will the user see how to do it?**
   - Is the control visible without searching?
   - Is it clearly interactive (honest affordance)?

3. **Will the user understand the feedback?**
   - Does the response match expectations?
   - Is progress/completion clear?
   - **Does the feedback feel like part of an arc, not just a status update?**

4. **Will the user know they succeeded?**
   - Is the end state obviously different from start?
   - **Does completion feel like consummation?**

---

### Implementation Validation

During development, verify alignment at each layer.

#### Data Structure Audit

**Question**: Does the data structure match the user's mental model?

**Checklist**:
- [ ] Can you explain the data structure using user's vocabulary?
- [ ] Do relationships in data mirror relationships in user's mind?
- [ ] Are there hidden fields that affect behavior invisibly?
- [ ] Does querying the data feel like the user's mental operation?
- [ ] **Does the structure resonate with domain experts' intuition?**

**Red Flags**:
- You need to "translate" between user intent and data operations
- Multiple tables/joins to represent a single user concept
- Domain experts say "that's not how it works" about the data model
- Computed properties that should be explicit state

#### State Management Audit

**Question**: Does state architecture respect cognitive limits AND support presence?

**Checklist**:
- [ ] Total active state chunks ≤ 4?
- [ ] Each state change maps to one user action?
- [ ] No hidden state affecting visible behavior?
- [ ] Undo/redo possible for all destructive actions?
- [ ] State transitions deterministic and predictable?
- [ ] **System state visible enough to create presence?**

**Red Flags**:
- Global state that's hard to reason about
- Actions that depend on non-obvious preconditions
- Computed state that could be stale
- Race conditions possible in async operations
- System feels "dead" — no sense that it's tracking or responding to user state

#### Rendering Audit

**Question**: Does visual output serve perceptual channels AND create atmosphere?

**Checklist**:
- [ ] Information hierarchy matches visual hierarchy?
- [ ] Critical state visible peripherally (color, motion, size)?
- [ ] Layout stable (enables spatial memory)?
- [ ] Progressive rendering (structure → detail)?
- [ ] Text only where focal attention available?
- [ ] **Atmosphere coherent across all rendered states?**
- [ ] **Strong centers present in every view?**
- [ ] **Figure AND ground have positive shape?**

**Red Flags**:
- Important information requires reading small text
- Layout shifts during loading
- Color alone carries critical meaning (accessibility)
- Visual noise competing for attention
- Different views/states have inconsistent atmospheric quality

#### Timing Audit

**Question**: Does temporal behavior create appropriate rhythm and arc?

**Checklist**:
- [ ] Action-response < 100ms?
- [ ] Consistent durations for similar operations?
- [ ] Easing curves match physical causality?
- [ ] Progress indication for operations > 1s?
- [ ] No perceptible jank (frame drops)?
- [ ] **Tempo matches emotional character of the task?**
- [ ] **Interaction sequences have experiential arc?**

**Red Flags**:
- Variable latency for same operation
- Linear easing (feels mechanical)
- Loading states that appear/disappear too fast to read
- Animations that interrupt user actions
- Interactions that end abruptly without sense of completion

---

### Pre-Ship Validation

Before release, comprehensive verification combining both layers.

#### Cognitive Load Assessment

Run through complete user flows and assess:

**Working Memory Load**
| Flow | Required Chunks | Acceptable? |
|------|-----------------|-------------|
| [Flow 1] | [count] | ≤ 4 |
| [Flow 2] | [count] | ≤ 4 |

**Context Switches**
| Flow | Switch Points | Avoidable? |
|------|---------------|------------|
| [Flow 1] | [list] | [Y/N] |

**Recall Requirements**
| Element | Type | Acceptable? |
|---------|------|-------------|
| [Element] | Recall/Recognition | Prefer Recognition |

#### Perceptual Fidelity Test

For each major view/state:

**Visual Processing Time**
1. Glance at screen for 200ms, look away
2. What did you perceive?
   - [ ] Overall structure/layout
   - [ ] Primary content area
   - [ ] Current state/mode
   - [ ] Available actions
   - [ ] **Atmosphere/felt quality**

If you missed something critical, visual hierarchy is wrong.

**Change Detection**
1. Look at a stable state
2. Have someone trigger a state change
3. Did you notice immediately?
   - [ ] Critical changes (errors, alerts)
   - [ ] Progress updates
   - [ ] Content changes in focus area

If critical changes can be missed, salience is insufficient.

**Predictability Test**
1. Perform an action
2. Before seeing result, predict what will happen
3. Was prediction correct?
   - [ ] Visual outcome
   - [ ] Timing
   - [ ] System state

If predictions frequently fail, mental model is wrong.

#### Living Structure Assessment

For the interface as a whole:

| Property | Present? | Notes |
|----------|----------|-------|
| Strong centers in every view | | |
| Multiple levels of scale | | |
| Good shape (figure AND ground) | | |
| Boundaries as active zones | | |
| Not-separateness (elements flow into context) | | |
| Appropriate roughness | | |
| The void (positive emptiness) | | |
| Atmosphere coherent throughout | | |
| Resonance with domain | | |
| Invitation to dwell | | |

#### Mental Model Verification

**Explain-Back Test**
Ask a user to explain how the system works. Listen for:

- [ ] Accurate causal model ("when I do X, Y happens")
- [ ] Correct vocabulary (using terms that match actual behavior)
- [ ] Understanding of state (knowing what affects what)
- [ ] Confidence (not hedging or guessing)
- [ ] **Domain resonance** (their explanation sounds like the domain, not like the interface)

**Prediction Test**
Give users novel scenarios and ask what will happen.

- [ ] Can they extrapolate from learned patterns?
- [ ] Do they know the boundaries of their knowledge?
- [ ] Are their errors sensible (wrong but logical)?

**Recovery Test**
Put users in error states. Observe:

- [ ] Do they understand what went wrong?
- [ ] Can they identify the path to recovery?
- [ ] Do they avoid the error next time?
- [ ] **Does recovery feel like a natural part of the experience, not a rupture?**

---

## Diagnostic Questions

When something feels wrong but you can't identify why:

### Feels Dead (But Everything Works)

- Is there an atmosphere? Or is it visually neutral/generic?
- Are there strong centers, or is everything equally weighted?
- Does the visual language resonate with this specific domain?
- Is there experiential arc in interactions, or do they just start and stop?
- Is there presence — does the system feel alive to your actions?
- Has everything been optimized until the life was squeezed out?
- Are proportions formula-derived or hand-tuned?

### Feels Slow (But Metrics Say Fast)

- Is there a gap between action and first visual feedback?
- Are you showing progress that doesn't feel like progress?
- Is there unexpected work happening (GC, layout thrash)?
- Does the timing signature vary unpredictably?
- **Is the tempo wrong for the emotional character of the task?**

### Feels Confusing (But Users Complete Tasks)

- Are users succeeding through trial-and-error instead of understanding?
- Is there invisible state affecting behavior?
- Are error messages telling them what's wrong or just that something's wrong?
- Can they predict what will happen before they act?
- **Does the data structure not match domain experts' mental model?**

### Feels Cluttered (But Information Is Necessary)

- Is information density matched to importance?
- Are you using focal-vision presentation for peripheral-vision information?
- Is there visual noise competing with signal?
- Can users find what they need or are they searching?
- **Do figure and ground both have positive shape? Or is the ground just leftover?**
- **Are there strong centers, or is visual weight evenly distributed?**

### Feels Janky (But Animations Are Smooth)

- Are timing signatures inconsistent between elements?
- Are you interrupting animations with new state changes?
- Is there layout shift during loading?
- Do easing curves match physical expectations?
- **Does the tempo shift between different parts of the interface?**

### Feels Unpredictable (But Behavior Is Deterministic)

- Is state visible that affects behavior?
- Are there mode-dependent behaviors without visible mode indicators?
- Do similar-looking controls behave differently?
- Is the user's mental model simply wrong?

### Feels Generic (But Design Is "Good")

- Could this interface be about anything? Or does it feel specific to its domain?
- Are the aesthetics emerging from the problem's character or applied from a template?
- Does the typography have voice appropriate to the content?
- Is the color palette atmospheric or just "nice"?
- Would a domain expert recognize their world in this interface?

---

## Severity Classification

When issues are found:

### P0: Ship Blocker

- Users cannot complete core tasks
- System behavior contradicts visible state
- Critical information invisible or missed
- Error states with no recovery path
- **Interface feels hostile or anxiety-producing for calm tasks**

### P1: Significant Friction

- Working memory overload in common flows
- Frequent prediction failures
- Context switches that could be avoided
- Timing inconsistencies causing confusion
- **Interface feels dead — passes checks, lacks life**
- **Atmospheric breaks between views/states**
- **Expert witness reports domain mismatch**

### P2: Polish Issues

- Suboptimal but functional flows
- Minor timing refinements
- Visual hierarchy tweaks
- Animation refinements
- **Missing experiential arc in secondary flows**
- **Minor atmospheric inconsistencies**

### P3: Enhancements

- Expert shortcuts
- Edge case optimizations
- Aesthetic improvements
- Performance beyond perceptual threshold
- **Patina features (history, personalization)**
- **Refinement of roughness/organic variation**

---

## Validation Report Template

```markdown
# Validation Report: [Feature/Component Name]

## Phenomenological Validation
- [ ] Dwelling test complete
- [ ] Atmospheric coherence test complete
- [ ] Emotional arc test complete
- [ ] Somatic check complete
- [ ] Resonance test complete
- [ ] Expert witness (if available)

### Felt Qualities
- Atmosphere: [describe]
- Invitation: [present/absent/partial]
- Resonance: [specific/generic]
- Presence: [alive/mechanical]
- Overall dwelling quality: [would think here / would leave]

### Phenomenological Issues
[List issues — these often can't be severity-classified analytically.
Trust the felt assessment. "Feels dead" is a valid P1.]

## Analytical Validation

### Pre-Implementation
- [ ] Temporal simulation complete
- [ ] Spatial simulation complete
- [ ] Motor simulation complete
- [ ] Cognitive walkthrough complete

### Implementation
- [ ] Data structure audit complete
- [ ] State management audit complete
- [ ] Rendering audit complete
- [ ] Timing audit complete

### Pre-Ship
- [ ] Cognitive load assessment complete
- [ ] Perceptual fidelity test complete
- [ ] Living structure assessment complete
- [ ] Mental model verification complete

### Analytical Issues
[List issues with severity]

## Ship Decision
- [ ] No P0 issues (either layer)
- [ ] P1 issues documented with mitigation plan
- [ ] Interface is alive (dwelling test passed)
- [ ] Atmosphere is coherent
- [ ] P2/P3 issues tracked for future iteration

## Sign-off
Validated by: [Name]
Date: [Date]
Dwelling quality: [Brief felt assessment]
```
