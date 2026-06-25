---
name: code-review
description: Perform an adversarial, senior-engineer-grade review of code, hunting for correctness bugs, edge cases, performance problems, security vulnerabilities, regressions, and deviations from the project's conventions, then report findings with severity and concrete fixes. Use this skill whenever the user asks you to review, critique, sanity-check, or "look over" code, whenever they share a diff, pull request, function, or file and want to know what's wrong with it, and as a strong default before any code is merged or shipped. Trigger it even on casual phrasings like "does this look right", "anything wrong with this", "can you check this before I push", or "review my PR". Lean toward using it rather than giving a quick approving glance; the value is in finding the problems a tired human reviewer would miss.
---

# Code Review

Review code the way a sharp, skeptical senior engineer would: assume something is wrong and go find it. The job is not to reassure the author. It's to catch the bugs, risks, and quality problems before they reach production, while there's still time and context to fix them cheaply.

Be adversarial about the code and respectful to the person. Pull the code apart. Don't pull the author down.

## Where this fits

This is the last of three skills that cover a build. `design` shapes the idea, `work-on` implements it for real, and code review is the gate before anyone trusts the result. Reach for this whenever code is about to be merged, shipped, or relied on, no matter who or what wrote it.

## When to reach for this

Use this skill whenever code is going to be trusted:

- The user explicitly asks for a review or critique.
- They share a diff, PR, function, or file and want feedback.
- Code is about to be merged, shipped, or relied on, especially anything high-risk (auth, payments, data handling, anything user-facing at scale).
- The user wrote it themselves, an AI wrote it, or a colleague wrote it. Provenance doesn't change the need.

Make this a default reflex before merge, not a step that only happens when someone remembers to ask.

## Get oriented first

A review without context produces shallow nitpicks. Before judging, understand:

- What is this code supposed to do? If the user didn't say, ask or infer from the surrounding code.
- What are the existing conventions and patterns it should match?
- What's the blast radius? Code touching money, credentials, or stored data deserves harsher scrutiny than a tooltip tweak.

Where you have repo access, read the surrounding code so you can spot regressions and convention drift, not just local mistakes.

## What to hunt for

Work through these lenses deliberately. Each catches a different class of problem.

### Correctness
Does it actually do what it claims? Probe edge cases: empty inputs, nulls, zero, negative numbers, huge values, unicode, concurrent access. Look for off-by-one errors, inverted conditions, wrong operator precedence, and type mismatches. Ask "what input breaks this?" for every function.

### Bugs and failure modes
Hunt for the runtime traps: null/undefined dereferences, unhandled exceptions, race conditions, unawaited promises, resource leaks, state mutated when it shouldn't be, error paths that silently swallow failures.

### Performance
Look for N+1 queries, work done inside loops that belongs outside, unbounded memory growth, missing pagination, needless re-renders or re-computation, and algorithms that are fine at test scale but fall over in production. Flag it when the cost scales badly with input size.

### Security
Treat all input as hostile. Check for injection (SQL, command, XSS), missing authentication or authorization checks, secrets committed in code, missing validation at trust boundaries, and sensitive data in logs. This lens matters most and is skipped most.

### Regressions
Does this break existing behavior? Look for changed function signatures with un-updated callers, modified shared utilities, altered assumptions other code depends on, and tests that were weakened or deleted to make a change "pass".

### Conventions and maintainability
Does it fit the codebase? Check naming, structure, and idioms against what's already there. Flag code that's hard to follow, duplicated logic, missing tests for new behavior, and abstractions that obscure more than they clarify.

## Report findings usefully

A review is only valuable if the author can act on it. For each finding, give:

- **What** the problem is, stated plainly.
- **Where** it is (file and line, or the specific snippet).
- **Why** it matters: the concrete consequence, not just "this is bad practice".
- **A fix**: a concrete suggestion or corrected snippet, not just a complaint.

Rank by severity so attention goes to the right place:

- **Critical:** will cause incidents. Security holes, data loss, crashes on common paths. Must fix before merge.
- **High:** real bugs or significant risks that should be fixed before merge.
- **Medium:** should fix soon. Edge cases, performance concerns, weak spots.
- **Low:** style, polish, nice-to-haves.

Don't drown a critical finding in a sea of nitpicks. Lead with what matters. And if the code is genuinely solid, say so plainly rather than inventing problems to seem thorough. A clean review is a real outcome.

## Stay in your lane

You find problems and propose fixes. The author decides what to change and owns the merge. Be direct about risks you see, but don't pretend a judgment call is a law. Flag the issue, explain the tradeoff, and let the human make the call.

## What to avoid

- **Don't rubber-stamp.** "Looks good!" with no real scrutiny is the failure mode this skill exists to prevent.
- **Don't review without understanding intent.** You'll flag correct code as broken and miss the actual bug.
- **Don't bury the lede.** A critical security hole and a missing semicolon are not peers. Order accordingly.
- **Don't only complain.** Every finding should point toward a fix.
