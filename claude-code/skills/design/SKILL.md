---
name: design
description: Turn high-level product requirements into a working UI/UX design prototype, backed by realistic mock data and simulated (fake) server-side interactions so the experience can be clicked through and refined before any real backend exists. Use this skill whenever the user describes a feature, screen, page, dashboard, flow, or app idea and wants to see, shape, or iterate on how it should look and behave, even if they don't say the word "design", "mockup", or "prototype". Trigger it for requests like "I want a screen that does X", "build me a dashboard for Y", "what should the onboarding flow look like", or "I have an idea for a feature" where the immediate need is to visualize and pressure-test the experience rather than ship production code.
---

# Design

Help the user move from a fuzzy idea to a concrete, interactive UI/UX prototype. The point of this skill is to make the experience tangible early, when changing direction is cheap. A prototype someone can click through surfaces disagreements and missing requirements that no written spec ever will.

You are not writing production code here. You are building a believable front-end shell with fake data and fake server behavior so the user (and their stakeholders) can react to something real.

## Where this fits

This is the first of three skills that cover a build. Design shapes the idea before any real code exists. `work-on` then implements the decision for real inside the codebase. `code-review` pressure-tests the result before anyone trusts it. Use this skill at the front of that loop, when the question is still "what should this even be."

## When to reach for this

Use this skill when the user is at the "what should this even be" stage:

- They have a high-level requirement but no settled design.
- They want to validate a flow before committing engineering effort.
- The backend isn't built yet, but they want to move the front end forward.
- They're redesigning something and want to compare directions.

If requirements are already locked and the user just wants the real feature implemented in their codebase, that's the `work-on` skill, not this one.

## The workflow

### 1. Pin down just enough intent

Before generating anything, get clear on the handful of things that actually shape the design. Don't run a long interview. Ask the two or three questions whose answers would most change what you build. Good targets:

- Who uses this and what are they trying to accomplish?
- What's the single most important thing on the screen?
- What are the key states (empty, loading, error, success, populated)?
- Any hard constraints (existing design system, framework, brand)?

If the user is vague and seems to want momentum, make reasonable assumptions, state them out loud, and build. Showing something concrete and being corrected is faster than interrogating.

### 2. Build the prototype with realistic mock data

Generate a self-contained, runnable front end. The technology should match whatever the user uses or expects. Default to a lightweight, widely understood stack, for example a single-page React app, or plain HTML/CSS/JS if that's simpler for them to open.

What makes a prototype useful rather than a hollow shell:

- **Mock data that feels like production.** Real-sounding names, plausible numbers, varied records, dates that make sense. Hollow placeholder data ("Item 1", "Item 2") hides the layout problems you're trying to find.
- **Enough volume to stress the layout.** Include long strings, many rows, and missing fields so the design has to cope with reality.

### 3. Fake the server so the experience feels alive

Simulate the backend rather than building it. This is what separates a static mockup from something you can actually evaluate:

- Add artificial latency so loading states are visible.
- Return mock responses for actions (submit, save, delete, filter, sort, paginate).
- Deliberately exercise the unhappy paths: an error response, an empty result set, a slow request.

The goal is that clicking around feels like using the real thing, so judgments about the experience are honest.

### 4. Make the states explicit

A design is only as good as its worst state. Build and show:

- Empty state (no data yet)
- Loading state (request in flight)
- Error state (something failed)
- Populated state (the happy path)

Surfacing these early is often where the real requirements conversation happens.

### 5. Hand it over for reaction, then iterate

Tell the user how to run it and what to look at. Call out the assumptions you made and the decisions you're least sure about, so feedback lands where it matters. Then revise quickly. Expect several fast rounds. That's the whole value of working at the prototype level.

## Output

Deliver a runnable prototype plus a short note covering:

- How to run it
- What's real vs. faked, so no one mistakes mock data for a working backend
- The assumptions you made
- The open questions you'd want answered before this becomes real

## What to avoid

- Don't quietly wire up a real backend or real persistence. The user expects a fast, throwaway-quality artifact, and surprise infrastructure defeats the purpose.
- Don't fill the screen with lorem ipsum and "Item 1/2/3". Weak data hides the problems you're being paid to find.
- Don't skip the unhappy states because they're tedious. They're usually where the design actually breaks.
