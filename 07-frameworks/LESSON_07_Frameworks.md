# 📚 LESSON 7: Frameworks & Advanced Models

## 🎯 Learning Objectives

By the end of this lesson, you will:

1. Understand the Double Diamond model and when to use it
2. Learn additional frameworks for complex problems
3. Apply frameworks to your specific domain

---

## Section 1: The Double Diamond Model

### Overview

Created by the **UK Design Council** (2005), this framework structures innovation into 4 phases with diverge/converge cycles.

```
                    ┌───────────────────────────────┐
                    │         PHASE 1               │
    DISCOVER        │         DIVERGE               │
                    │                               │
                    │   Many questions, many        │
                    │   perspectives explored       │
                    └───────────────────────────────┘

                    ┌───────────────────────────────┐
                    │         PHASE 2               │
    DEFINE          │         CONVERGE              │
                    │                               │
                    │   Narrow to ONE clear         │
                    │   problem to solve            │
                    └───────────────────────────────┘

                    ┌───────────────────────────────┐
                    │         PHASE 3               │
    DEVELOP         │         DIVERGE               │
                    │                               │
                    │   Many solutions, many        │
                    │   concepts generated          │
                    └───────────────────────────────┘

                    ┌───────────────────────────────┐
                    │         PHASE 4               │
    DELIVER         │         CONVERGE              │
                    │                               │
                    │   Refine to ONE               │
                    │   solution to build           │
                    └───────────────────────────────┘
```

### The 4 Ds

| Phase | Activity | Output |
|-------|----------|--------|
| **Discover** | Explore problem space | Understanding, insights |
| **Define** | Narrow to key challenge | Problem statement, HMW |
| **Develop** | Generate solutions | Concepts, prototypes |
| **Deliver** | Refine and launch | Final solution |

### Key Principles

```
🔑 DIVERCENCE = Possibility (Explore widely)
🔑 CONVERGENCE = Commitment (Decide)

Both are essential — skip either, and you fail.
```

---

## Section 2: IDEO's Design Thinking Framework

### The Stanford d.school Model

The most widely used framework (same 5 stages):

```
     ┌─────────────┐
     │  EMPATHIZE  │ ← Ground in real human needs
     └──────┬──────┘
            ↓
     ┌─────────────┐
     │   DEFINE    │ ← Frame a specific problem
     └──────┬──────┘
            ↓
     ┌─────────────┐
     │   IDEATE    │ ← Explore many possibilities
     └──────┬──────┘
            ↓
     ┌─────────────┐
     │  PROTOTYPE  │ ← Make ideas tangible
     └──────┬──────┘
            ↓
     ┌─────────────┐
     │    TEST     │ ← Learn and refine
     └──────┬──────┘
            ↓
      ┌─────┴─────┐
      │ITERATE    │ ← Loop back as needed
      └───────────┘
```

---

## Section 3: Additional Frameworks

### 1. The 3-Circle Model

```
         ┌─────────────────┐
         │   CAN WE DO IT? │
         │   (Feasibility) │
         └────────┬────────┘
                  │
      ┌───────────┼───────────┐
      │           │           │
      ▼           │           ▼
┌───────────┐     │     ┌───────────┐
│ SHOULD WE │     │     │  WANT TO  │
│   DO IT?  │     │     │   DO IT?  │
│(Viability)│     │     │(Desirability)
└─────┬─────┘     │     └─────┬─────┘
      │           │           │
      └─────┬─────┴─────┬─────┘
            │           │
            ▼           ▼
      ┌─────────┐   ┌─────────┐
      │   Venn  │   │  SWEET  │
      │  Model  │   │  SPOT   │
      └─────────┘   └─────────┘

The SWEET SPOT = Where all three overlap
= The RIGHT solution to build
```

**For Embedded Systems:**
```
Feasibility: Can we build it with our constraints?
Viability: Is it sustainable (cost, support, maintenance)?
Desirability: Will users actually want/need this?
```

---

### 2. Jobs to Be Done (JTBD)

**Core Idea:** People "hire" products/services to do "jobs"

```
Instead of asking: "What features do users want?"
Ask instead: "What job are users trying to get done?"
```

**The JTBD Statement:**
```
When [situation], I want to [motivation], 
so I can [expected outcome].
```

**Example:**
```
When I'm in a noisy factory (situation),
I want to know if a device is working (motivation),
so I can decide if it needs attention (expected outcome).

→ Product insight: Build a visible, audible status indicator
```

---

### 3. The 5 Whys (Root Cause Analysis)

**For going deeper than surface problems:**

```
Problem: "Users don't update firmware"

Why 1: "Updates take too long" → Why?
Why 2: "Current update requires 15 steps" → Why?
Why 3: "There's no clear feedback on progress" → Why?
Why 4: "UI was designed by engineers, not users" → Why?
Why 5: "User testing wasn't part of the process"

ROOT CAUSE: User testing wasn't part of the process
→ FIX: Add user testing to firmware development workflow
```

---

### 4. Sprint Methodology (Google Ventures)

**5-day concentrated problem solving:**

```
DAY 1: MAP — Understand the problem, pick target
DAY 2: SKETCH — Individual solution sketches
DAY 3: DECIDE — Choose the best solution
DAY 4: PROTOTYPE — Build realistic facade
DAY 5: TEST — Get 5 users to react to prototype
```

**When to use:**
- Time is limited (need results in 1 week)
- High-stakes decision needed
- Team alignment required
- Rapid validation before major investment

---

## Section 4: Choosing the Right Framework

| Situation | Best Framework |
|-----------|----------------|
| New problem, unclear direction | Double Diamond |
| User-centered exploration | 5-Stage Design Thinking |
| Balancing multiple constraints | 3-Circle Model |
| Understanding motivation | Jobs to Be Done |
| Finding root cause | 5 Whys |
| Limited time, high stakes | 5-Day Sprint |
| Systems with many stakeholders | Customer Journey Mapping |

---

## Section 5: Framework for Embedded/Firmware

### Modified Double Diamond for Hardware Teams

```
PHASE 1: DISCOVER (Empathize)
├── Field visits & user interviews
├── Observe device usage in context
├── Document pain points & workarounds
└── Identify constraints (memory, power, etc.)

PHASE 2: DEFINE
├── Synthesize findings into insights
├── Create problem statement
├── Generate HMW questions
└── Prioritize focus areas

PHASE 3: DEVELOP (Ideate + Prototype)
├── Generate solution concepts
├── Create block diagrams & state machines
├── Build breadboard prototypes
└── Test with real users (even if rough)

PHASE 4: DELIVER
├── Refine based on testing
├── Design full system
├── Implement and test
└── Validate with users in context
```

### The Embedded Design Thinking Loop

```
┌───────────────┐
│   OBSERVE     │ ← Watch users with your hardware
└───────┬───────┘
        ↓
┌───────────────┐
│  UNDERSTAND   │ ← Document their real problems
└───────┬───────┘
        ↓
┌───────────────┐
│   SPECIFY     │ ← Frame problem in system terms
└───────┬───────┘
        ↓
┌───────────────┐
│   IDEATE      │ ← Generate technical solutions
└───────┬───────┘
        ↓
┌───────────────┐
│   PROTOTYPE   │ ← Build minimal working system
└───────┬───────┘
        ↓
┌───────────────┐
│    TEST       │ ← Put in user's hands, observe
└───────┬───────┘
        ↓
      ┌───┴───┐
      │ITERATE│
      └───────┘
```

---

## Section 6: Combining Frameworks

### Practical Approach: Use What You Need

```
START: Double Diamond (overall structure)

DISCOVER: Use JTBD + Empathy Maps + 5 Whys
DEFINE: Use Problem Statement formula + HMW
DEVELOP: Use SCAMPER + Crazy 8s + 3-Circle
DELIVER: Use Sprint if time-constrained

LOOP BACK: As needed based on testing
```

---

## Key Takeaways

```
✅ Double Diamond = Explore widely, commit deeply

✅ Each framework has strengths for different situations

✅ 3-Circle helps balance feasibility, viability, desirability

✅ Jobs to Be Done focuses on motivation, not features

✅ Sprint methodology for time-constrained problems

✅ Combine frameworks based on your specific needs
```

---

## → What's Next

**Congratulations! You've completed all lessons.**

- Review the [Quick Reference Card](./QUICK_REFERENCE.md)
- Complete the [Assignment](./ASSIGNMENT_01.md)
- Take the [Assessment](./ASSESSMENT_Quiz.md)
- Apply to a real project!

---

**End of Curriculum — Go build something amazing!**