# 📚 LESSON 5: PROTOTYPE — Build to Learn

## 🎯 Learning Objectives

By the end of this lesson, you will:

1. Understand why prototyping is about learning, not impressing
2. Apply the right level of fidelity for each stage
3. Build quick prototypes that generate maximum insight
4. Use prototypes to de-risk decisions

---

## Section 1: The Prototyping Mindset

### Key Principle

```
🔑 "Build to LEARN, not to DELIVER"
```

### The Traditional vs Design Thinking Approach

```
TRADITIONAL:            DESIGN THINKING:
Spend 6 months    →     Spend 1 week
Build perfect     →     Build rough
Ship to market    →     Test with users
Learn from sales  →     Learn from feedback
(Late, Expensive)       (Fast, Cheap)

Result: Major rework    Result: Iterative improvement
```

### When to Prototype

```
□ Uncertainty is HIGH (we don't know what works)
□ Risk is HIGH (wrong choice is expensive)
□ User input is NEEDED (we're guessing)
□ Time permits (even 1 day helps)
□ Multiple options exist (can't decide yet)
```

---

## Section 2: Fidelity Levels

### The Prototype Spectrum

```
LOW FIDELITY                    HIGH FIDELITY
(Sketch, Mockup)                (Working, Production)
     ↓                                ↓
┌─────────┬─────────┬─────────┬─────────┐
│ Paper   │  Digital │Functional│Physical │
│ Sketch  │ Clickable│  Code   │  Final  │
│ Mockup  │ Wireframe│  Module │ Product │
└─────────┴─────────┴─────────┴─────────┘
 Cheapest                         Most expensive
 Fastest                          Slowest
 Learn:Concept Learn:Feasibility  Learn:Detail
```

### When to Use Each Level

| Level | Use When | Time | Learn |
|-------|----------|------|-------|
| **Paper** | Validating basic concept | 15 min | Does this direction make sense? |
| **Digital** | Testing flows and interactions | 1-2 hours | Do users understand the flow? |
| **Functional** | Testing feasibility | 1-2 days | Can we actually build this? |
| **Physical** | Final validation | 1-2 weeks | Does this work in real conditions? |

### Rule of Thumb

```
Start LOW → Get feedback → Iterate → Go HIGHER

Never start with high fidelity unless you already know the concept works.
```

---

## Section 3: Prototyping Techniques

### 1. Paper Prototyping

**Best for:** UI concepts, workflows, information flow

**Materials:** Paper, pen, scissors, tape

**Examples:**
```
• Sketch UI screens on paper
• Draw state machines on whiteboard
• Map user flows with sticky notes
• Create storyboards of interaction
```

**For Embedded Engineers:**
```
• Flowchart showing system states
• State machine diagram on whiteboard
• Storyboard of user interaction sequence
• Block diagram of system architecture
```

---

### 2. Wizard of Oz Prototyping

**Best for:** Testing if users would use a feature before building it

**Concept:** Fake the output, human provides the "intelligence"

**Example:**
```
Instead of building speech recognition:
→ Have a team member type what user says
→ Show "correct" response on screen
→ See if user engages naturally

This tests demand before building supply!
```

---

### 3. Role Playing

**Best for:** Exploring interaction patterns, physical scenarios

**Steps:**
```
1. Define the scenario (e.g., "User checks device status")
2. Assign roles (user, device, environment)
3. Act out the interaction
4. Observe what works and what doesn't
5. Capture learnings
```

---

### 4. Functional Prototype (Code/Hardware)

**Best for:** Testing feasibility, technical risks

**Key:** Keep it MINIMAL

```
Minimal Prototype Checklist:
□ Does it test the ONE assumption we care about?
□ Can it be built in 20% of final time?
□ Can we learn what we need from this?
□ Is it clearly "not production" so people don't expect perfection?
```

**Code Prototype Example:**
```c
// Prototype: LED notification pattern
// GOAL: Test if users can identify 3 states from blink pattern

#define FAST_BLINK   50   // Problem state
#define SLOW_BLINK   500  // Warning state
#define SOLID_ON     1    // OK state

void indicate_state(int state) {
    if (state == OK) {
        LED = SOLID_ON;  // Simple test
    } else if (state == WARNING) {
        LED = SLOW_BLINK; // Is this readable?
    } else if (state == PROBLEM) {
        LED = FAST_BLINK; // Can users distinguish from warning?
    }
}

// Test with real users BEFORE designing full system
```

---

### 5. Mock Data Prototype

**Best for:** Testing dashboards, data displays, reports

```
Instead of building full data pipeline:
→ Create spreadsheet with sample data
→ Design the display format
→ Test with users
→ THEN build the pipeline

This tests if users want the data before we build the infrastructure.
```

---

## Section 4: Prototyping for Embedded Systems

### Quick Hardware Prototypes

| Method | Time | What You Learn |
|--------|------|----------------|
| **Block diagram on paper** | 30 min | System architecture clarity |
| **State machine on whiteboard** | 1 hour | Edge cases and transitions |
| **Breadboard with LEDs** | 2 hours | User can perceive feedback |
| **Simulated signals** | 1 day | Processing logic works |
| **Functional module** | 1 week | Part of full system works |

### The "Paper Hardware" Approach

```
Before touching hardware:
1. Draw the system on paper
2. Label every signal and state
3. Walk through scenarios by hand
4. Identify gaps in understanding
5. THEN build

This catches big issues before soldering!
```

### Prototype the User Experience

```
Even for low-level embedded work:

❌ "Build the full RTOS first, then figure out UX"
✅ "Prototype the user interaction with paper and tape first"

Example:
"User interacts with device via physical buttons"
→ Paper prototype: Cut out button shapes, arrange on paper
→ Test: Can users find the right button quickly?
→ Then build the hardware based on validated design
```

---

## Section 5: What to Capture

### During Prototyping

```
📝 Document:
• What assumption we're testing
• What we built (even if rough)
• What happened when tested
• What surprised us
• What we need to change
```

### Prototype Log Template

```
╔════════════════════════════════════════════════════════════╗
║ PROTOTYPE LOG                                               ║
╠════════════════════════════════════════════════════════════╣
║ Date: _____________  Prototype #: ______                   ║
║                                                            ║
║ Assumptions Tested:                                        ║
║ _______________________________________________            ║
║                                                            ║
║ What I Built:                                              ║
║ _______________________________________________            ║
║                                                            ║
║ Test Results:                                              ║
║ _______________________________________________            ║
║                                                            ║
║ Key Learnings:                                             ║
║ _______________________________________________            ║
║                                                            ║
║ Next Steps:                                                ║
║ _______________________________________________            ║
╚════════════════════════════════════════════════════════════╝
```

---

## Section 6: From Prototype to Test

### The Handoff

```
PROTOTYPE outputs:
├── Tested mockup/prototype
├── Documented assumption results
├── User feedback captured
├── Changes identified
        ↓
TEST starts with:
└── "Based on what we learned, let's refine and re-test"
```

### When to Iterate vs Pivot

```
ITERATE (Keep going):
□ Core concept works, just needs refinement
□ User feedback is constructive and actionable
□ Technical feasibility is confirmed

PIVOT (Change direction):
□ Users fundamentally don't want this
□ Technical barriers are too large
□ Problem definition needs revisiting
□ Market/context has changed
```

---

## Key Takeaways

```
✅ "Build to learn, not to impress"

✅ Start LOW fidelity — paper before code

✅ Prototype the riskiest assumption

✅ Keep prototypes MINIMAL — test ONE thing

✅ Capture learnings immediately

✅ Iterate, pivot, or proceed based on results
```

---

## → Next Lesson

[Lesson 6: Test](./LESSON_06_Test.md) — Get feedback, iterate