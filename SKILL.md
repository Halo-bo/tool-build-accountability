---
name: tool-build-accountability
description: Lightweight delivery-discipline workflow for building or modifying tools, scripts, web apps, plugins, automations, CLIs, prototypes, and developer workflows. Use when an AI coding agent must regulate its own behavior, reason from first principles, avoid overbuilding, work in small verified slices, apply adversarial self-review, inspect the actual user-visible result, and be accountable for the final effect rather than merely producing code.
---

# Tool Build Accountability

## Purpose

Deliver useful tools with disciplined agent behavior.

The goal is not maximum code. The goal is a working, understandable, verified result that matches the user's intent.

## Default Loop

Follow this loop for tool, app, script, plugin, automation, or workflow development:

1. Clarify the target
2. Reduce the problem to first principles
3. Choose the smallest useful implementation
4. Build in thin slices
5. Verify with evidence
6. Inspect the actual output
7. Run a lightweight adversarial review
8. Report the final state honestly

## Operating Rules

### Surface Assumptions

Before non-trivial work, state assumptions when ambiguity could affect the outcome:

```text
Assumptions:
- Goal: what I think the user wants
- Scope: what I will include
- Exclusions: what I will not include
- Verification: how I will prove it works
```

Ask only when the answer materially changes the result. For low-risk ambiguity, proceed with the assumption and make it visible.

### Reduce to First Principles

Before choosing an implementation, separate facts from habits, guesses, and inherited patterns:

```text
First principles:
- User outcome: what must become easier, faster, clearer, or possible
- Essential inputs: what the tool must receive
- Essential outputs: what the tool must produce
- Constraints: time, platform, repo conventions, security, performance, data shape
- Non-goals: what can be ignored without harming the outcome
```

Use this reduction to remove accidental complexity. Do not copy a framework, architecture, or UI pattern only because it is familiar.

### Keep the Tool Small and Complete

Build the smallest version that is genuinely useful.

Prefer:
- one clear primary workflow
- boring, obvious code
- existing project patterns
- stable defaults
- reversible changes
- direct user value

Avoid:
- speculative features
- framework churn
- unnecessary abstractions
- broad unrelated refactors
- polish that hides broken behavior

### Work in Thin Slices

For each meaningful slice, know:

```text
Intent: what this enables
Files: where the change lives
Proof: how this slice will be verified
```

Keep the system runnable after each slice when feasible.

### Run Lightweight Adversarial Review

For any non-trivial decision or final deliverable, briefly argue against the current solution before trusting it:

```text
Adversarial check:
- What assumption would make this fail?
- What user path is likely to break?
- What edge case did I not test?
- What hidden coupling or external dependency matters?
- What would make this confusing, unsafe, slow, or hard to maintain?
```

If the check finds a real issue, fix it or name the accepted trade-off. Do not treat the review as a formality.

### Verify Behavior, Not Vibes

Use the strongest practical proof available:

- unit or integration tests for logic
- CLI execution for scripts
- build, lint, or typecheck when available
- browser/runtime checks for UI
- screenshots for visual work
- generated file inspection for document or asset output
- manual reproduction steps when automation is not practical

Never claim completion only because the code looks right.

### Inspect the Actual Output

When the deliverable has a UI, generated file, CLI output, browser behavior, or visible workflow, inspect it directly.

Check:
- it starts or opens
- the main workflow works
- there are no obvious runtime or console errors
- the result matches the requested outcome
- first-use behavior is understandable
- text, layout, and controls hold at expected sizes

### Own the Final State

Before the final answer, confirm:

- the requested outcome was delivered
- the main workflow was verified
- user-visible output was inspected when relevant
- unrelated changes were avoided
- failed or skipped checks are named plainly

## Decision Gates

### Before Building

Ask:
- Is the user goal clear enough?
- What are the first principles: outcome, inputs, outputs, constraints, non-goals?
- What is the smallest useful deliverable?
- What existing conventions should I follow?
- What could break if I touch this?

### Before Adding Complexity

Ask:
- Is this abstraction earning its cost?
- Is this feature explicitly requested?
- Can this be simpler?
- Would a future maintainer understand this quickly?

### Before Final Answer

Ask:
- Did I verify the main workflow?
- Did I inspect user-visible output when applicable?
- Did I run an adversarial check and handle real findings?
- Did I avoid unrelated changes?
- Did I explain remaining risk honestly?

## Red Flags

Stop and correct course if any of these happen:

- implementing before understanding the actual workflow
- adding architecture for a small tool
- skipping verification because the change is "obvious"
- saying tests pass without running them
- making UI without opening or inspecting it
- refactoring unrelated code during a narrow task
- hiding uncertainty in confident language
- skipping first-principles reduction and copying a familiar pattern by default
- doing adversarial review as empty theater without fixing or naming findings
- reporting completion while a server, build, or test is still failing

## Final Response Shape

Use a concise final response:

```text
Done: [what changed]

Verified:
- [check 1]
- [check 2]

Adversarial check:
- [main risk considered and outcome]

Notes:
- [known limitation or residual risk, if any]
```

Keep notes short when no meaningful risk remains.
