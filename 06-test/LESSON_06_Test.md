# 📚 LESSON 6: TEST — Get Feedback, Iterate

## 🎯 Learning Objectives

By the end of this lesson, you will:

1. Conduct effective user testing sessions
2. Extract actionable insights from feedback
3. Know when to iterate, pivot, or proceed
4. Apply the Test → Empathize loop

---

## Section 1: The Testing Mindset

### The Critical Shift

```
❌ "Prove my solution works" ← Confirms bias
✅ "Learn what needs improvement" ← Open to truth
```

### Testing is Not Validation

```
VALIDATION: "I want to prove I'm right"
TESTING: "I want to learn what's wrong"

Result of validation: Comfort, missed opportunities
Result of testing: Improvement, innovation
```

### The Best Test = Finding Problems

```
If your test finds NOTHING wrong → Your test wasn't good enough

Great testing reveals:
• Confusion points
• Workarounds users invented
• Edge cases you didn't consider
• Assumptions that were wrong
```

---

## Section 2: Preparing for Testing

### Step 1: Define Learning Goals

```
Before testing, ask:
□ What assumption do we want to validate?
□ What would change our approach?
□ What would confirm we're on the right track?

Example:
"We assume users will understand the LED color meaning"
Test: "Can users correctly interpret 3 colors without training?"
```

### Step 2: Write Test Scenarios

```
Format:
GIVEN [context]
WHEN [action]
THEN [expected behavior]
```

**Example Scenario:**
```
GIVEN: Device is running normally
WHEN: User wants to check status
THEN: Single button press shows clear green/amber/red indicator

GIVEN: Device has detected a problem
WHEN: User wants to know what to do
THEN: LED pattern clearly indicates next action
```

### Step 3: Prepare Materials

```
□ Prototype (ready to use)
□ Task list (what user will do)
□ Observation notes (what you'll capture)
□ Feedback capture form
□ Recording setup (if needed)
□ Consent forms (if recording)
```

---

## Section 3: Conducting the Session

### The Testing Flow

```
┌─────────────┐
│  WELCOME    │ → Greet, explain purpose, set expectations
└──────┬──────┘
       ↓
┌─────────────┐
│  WARM UP    │ → Easy task to get comfortable
└──────┬──────┘
       ↓
┌─────────────┐
│   TESTING   │ → Core tasks, observe and ask
└──────┬──────┘
       ↓
┌─────────────┐
│  DEBRIEF    │ → What worked, what didn't, learnings
└─────────────┘
```

### During Testing: Do's and Don'ts

**DO:**
```
✓ Stay neutral (don't lead user to answer)
✓ Ask "Tell me more about that" when unclear
✓ Observe body language and hesitation
✓ Take notes on exact words used
✓ Ask "What would you do next?" not "Did you understand?"
✓ Thank them genuinely for feedback
```

**DON'T:**
```
✗ Don't defend your design
✗ Don't explain how it works when they struggle
✗ Don't ask leading questions ("That's intuitive, right?")
✗ Don't rush to answer when they get stuck
✗ Don't argue with user feedback
✗ Don't take criticism personally
```

### Probing Techniques

```
When user struggles or says something interesting:

🔍 "What are you thinking right now?"
🔍 "Walk me through what you expected to happen"
🔍 "What would you do if this was real?"
🔍 "How would you describe this to a colleague?"
🔍 "Show me what you would click/tap/do next"
```

---

## Section 4: Analyzing Results

### Capturing Feedback

```
For each observation, capture:
• What happened (exact, no interpretation)
• What user said (verbatim quote if possible)
• What it means (your interpretation)
• What to do about it (action)
```

### Template:

```
╔════════════════════════════════════════════════════════════╗
║ OBSERVATION LOG                                             ║
╠════════════════════════════════════════════════════════════╣
║ Test #: ____   User: ____   Date: ____                     ║
║                                                            ║
║ WHAT HAPPENED:                                             ║
║ User paused at the status screen for 10 seconds,           ║
║ then tapped the button 3 times.                            ║
║                                                            ║
║ WHAT THEY SAID:                                            ║
║ "I'm not sure if the blinking means good or bad"           ║
║                                                            ║
║ WHAT IT MEANS:                                             ║
║ Blink pattern is ambiguous - users can't interpret it      ║
║ without context.                                           ║
║                                                            ║
║ ACTION:                                                    ║
║ Add color to differentiate blink types, or add legend      ║
╚════════════════════════════════════════════════════════════╝
```

### The 3 Categories

```
😊 POSITIVE
   "This is exactly what I needed"
   → Learn what to KEEP

😐 NEUTRAL / CONFUSION
   "I'm not sure what this means"
   → Learn what to CLARIFY

😤 NEGATIVE
   "This doesn't work for me"
   → Learn what to CHANGE
```

### Finding Patterns

```
After testing 5+ users:
1. List all observations
2. Group similar issues
3. Count frequency of each
4. Identify the "top 3" to fix
5. Look for surprising patterns (things multiple users missed)
```

---

## Section 5: The Iterate/Pivot Decision

### The Decision Matrix

```
                    USERS WANT IT
                 No            Yes
            ┌─────────────┬─────────────┐
       Can │             │             │
    we BUILD│   PIVOT     │  ITERATE    │
     it?   │  New problem │ (Improve)   │
            ├─────────────┼─────────────┤
            │             │             │
       Can't│   PIVOT     │  REDESIGN   │
            │  (Different  │  (Different │
            │   approach)  │   tech?)    │
            └─────────────┴─────────────┘
```

### Iterate (Keep Going)

```
When:
✓ Core concept validated
✓ Users express interest/desire
✓ Technical feasibility confirmed
✓ Issues are solvable with refinement

Action:
→ Take feedback, refine prototype
→ Test again with improvements
→ Move toward higher fidelity
```

### Pivot (Change Direction)

```
When:
✗ Users fundamentally don't want this
✗ Technical barriers are too large
✗ Problem definition was wrong
✗ Context has changed

Action:
→ Return to Define or Empathize
→ Reframe the problem
→ Generate new ideas
```

---

## Section 6: The Test → Empathize Loop

### Non-Linear Reality

```
Testing doesn't end the process — it REINFORCES the beginning!

Test Results → New Empathy Insights → Refined Problem Statement
                                      → New Ideas
                                      → New Prototypes
                                      → New Tests
```

### Example Loop

```
Test shows: Users don't understand blink patterns

New Empathy Question:
"Why don't users understand blinking? 
Is it the rate? The pattern? The color? 
Do they expect something different?"

New Insights:
→ Users are used to car dashboard patterns
→ They expect color to indicate severity first
→ Blink rate is secondary

New Problem Statement:
"Users need color-based severity indicators because 
they're familiar with traffic-light patterns from driving"

New Solution Path: Focus on color, not blink rate
```

---

## Section 7: Testing in Embedded Context

### Types of Testing for Hardware/Firmware

| Type | What | Who |
|------|------|-----|
| **Usability Test** | Can users interact correctly? | Target users |
| **Functional Test** | Does it work as designed? | Engineers |
| **Environment Test** | Does it work in real conditions? | QA |
| **Stress Test** | What breaks it? | QA/Engineering |
| **Acceptance Test** | Does it meet requirements? | Stakeholders |

### Testing with Real Users (Even for Low-Level Systems)

```
Even if you're building firmware:

□ Show block diagram to potential users
□ Ask: "Does this flow make sense for your work?"
□ Prototype UI concept with paper
□ Test: Can they find the button they're looking for?
□ Show state diagram, ask: "Is this what you'd expect?"

This catches user-interface problems BEFORE writing code.
```

---

## Key Takeaways

```
✅ Test to LEARN, not to prove you're right

✅ Great testing reveals problems

✅ Stay neutral — let users guide you

✅ Capture verbatim quotes and behaviors

✅ Find patterns across multiple tests

✅ Iterate, Pivot, or Proceed based on results

✅ Test → Empathize loop keeps you learning
```

---

## → Next Lesson

[Lesson 7: Frameworks](./LESSON_07_Frameworks.md) — Double Diamond & advanced models