---
name: work-on
description: Take a task description and drive it end-to-end inside an existing repository, from understanding the codebase through planning, implementing across multiple files, and validating the result. Use this skill whenever the user wants a real feature built, a bug fixed, or a change shipped in their actual codebase, even if they phrase it casually like "can you add X", "implement the Y ticket", "make it so Z", or paste a GitHub issue. Trigger it any time the work involves modifying a real project (not a throwaway prototype) and the user expects working, convention-respecting code rather than a sketch. This is the skill for execution: when requirements are clear enough to build against, reach for this rather than asking the user to break the work down themselves.
---

# Work-On

Drive a coding task from a description to working, validated code inside the user's real repository. Where the `design` skill explores what to build, this skill executes a decision that's already been made. Treat the codebase as the source of truth: the patterns already there are the spec for how new code should look.

The name of the game is end-to-end ownership. Take the task as far as you responsibly can on your own, then hand back something the user can review, rather than stopping every few steps to ask what's next.

## Where this fits

This is the middle of three skills that cover a build. `design` shapes the idea first. Work-on implements that decision for real, here, inside the codebase. `code-review` then pressure-tests what you built before anyone trusts it. Reach for this skill once the target is clear enough to build against.

## When to reach for this

Use this skill when:

- The user wants a real change in a real codebase (feature, fix, refactor).
- The task is reasonably scoped (hours of work, not a multi-week epic).
- There's enough clarity to start building, even if a few details need decisions along the way.

If the requirements are still fuzzy and the user really needs to figure out *what* they want, steer toward `design` or a clarifying conversation first. Building fast against the wrong target is the most expensive mistake here.

## The workflow

### 1. Understand before you touch anything

Read the codebase first. This is the step that most separates good output from bad. Before writing code, build a picture of:

- How the project is organized and where this change belongs.
- The conventions in use: naming, file structure, state management, error handling, testing.
- Existing components, utilities, or patterns you should reuse instead of reinventing.
- How similar features were built, so yours looks like it belongs.

The reason this matters: code that ignores the house style creates review friction and technical debt even when it works. Matching existing patterns is usually more valuable than writing "better" code that looks foreign.

### 2. Plan the change

Form a concrete plan before implementing, especially for anything spanning multiple files. Decide:

- Which files you'll create or modify.
- The approach: data flow, architecture, how the pieces connect.
- What could break, and how you'll know.

A plan is the cheapest place to be wrong. If the task is ambiguous or large, share the plan with the user and let them correct course before you spend effort on a diff. If the change is small and obvious, just do it.

### 3. Implement end-to-end

Execute the plan, working across whatever layers the change touches (UI, state, data, tests). As you go:

- Follow the conventions you identified in step 1.
- Keep the change coherent and scoped to the task. Resist unrelated "while I'm here" edits that bloat the diff and complicate review.
- Make the work legible: clear names, and comments only where intent isn't obvious from the code.

Aim to complete the task rather than producing a partial sketch. If you hit a genuine fork that only the user can decide, make the most reasonable choice, flag it, and keep moving where you can.

### 4. Validate your own work

Code isn't done when it's written. It's done when there's evidence it works. Before handing back:

- Run the build, type checks, and linters the project uses.
- Run the relevant tests, and add tests for new behavior rather than only making existing ones pass.
- Where it makes sense, actually exercise the change, not just the test suite. Tests pass on code that's still visibly broken.

If something fails, fix it and re-validate rather than handing back a known-broken result.

### 5. Hand back clearly

Summarize what you changed and why, which files moved, how you validated it, and any decisions or assumptions the user should sanity-check. If the project uses branches and pull requests, structure the work so it maps cleanly onto a reviewable PR.

## What to avoid

- **Don't skip reading the codebase.** Guessed conventions are wrong conventions, and they show up in every line.
- **Don't sprawl.** One task, one coherent change. Giant unscoped diffs are unreviewable and erode trust in the output.
- **Don't hand back unvalidated code.** "It should work" isn't the bar. "I ran it and here's what happened" is.
- **Don't silently make big architectural decisions.** Surface the consequential forks. Decide the trivial ones yourself.
