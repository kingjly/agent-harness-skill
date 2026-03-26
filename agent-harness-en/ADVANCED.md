# Advanced Judgment

Open this file only when:

- there are two or more plausible root-cause hypotheses
- it is unclear whether the issue belongs to task definition, prompt, tool, model, or harness
- it is unclear whether a minimum fix is enough or structural redesign is justified
- a validation plan is needed to separate competing options

## Competing Hypotheses

When multiple root causes are plausible, do not choose by intuition alone.

List at least:

- hypothesis one
- hypothesis two
- hypothesis three, only if it is truly necessary

For each hypothesis, write:

- supporting evidence
- counter-evidence
- validation cost
- correction cost
- cost of being wrong

Default priority:

- stronger evidence
- smaller change
- easier validation
- lower misclassification cost

## How To Separate Problem Layers

### More Like Task Definition

- completion is still unclear
- different people mean different things by “success”
- neither prompt fixes nor structural fixes are grounded yet

### More Like Prompt Structure

- the task is clear
- the model is probably capable enough
- instruction ordering or constraint placement is wrong

### More Like Tooling

- tool output is unstable
- tool side effects are opaque
- the same call behaves too differently

### More Like Harness

- the failure sits in state, stages, control points, recovery, stop conditions, verification, or handoff structure

### More Like Model Capability

- key reasoning still fails even after structure and prompt organization are sane

## How To Avoid Overfitting A Single Failure

- Do not rely on one failure sample alone.
- Check whether the failure is reproducible.
- Separate one-off external incidents from stable structural defects.
- Separate a bad outcome from a bad process.

A single failure is usually enough for a root-cause hypothesis, not enough for a structural conclusion.

## Minimum Fix Or Structural Redesign

### Prefer A Minimum Fix

Prefer it when most of these are true:

- one primary issue is already isolated
- the change point is clear
- task boundaries do not need to be redefined
- the result is easy to validate

### Consider Structural Redesign

Consider it when most of these are true:

- the failure is systemic rather than local
- the current structure cannot represent real task boundaries
- patching one place causes the same problem to reappear elsewhere
- the current control points are fundamentally misplaced

If the issue is local, do not use it as an excuse for a full rebuild.

## Validation Design

The validation goal must be concrete. Do not write “looks better”.

At minimum, define:

- what is being validated
- which samples or situations are used
- what counts as pass
- what counts as fail
- whether rollback is required on failure

### Comparative Validation

When two options compete, compare them by:

- old structure versus new structure
- changing only one variable
- keeping task samples comparable

Do not change many layers at once and then attribute success to one of them.

## Cost, Latency, Success Rate, And Human Burden

There is no universal priority order. It depends on the task.

Common trade-offs:

- high-risk tasks: prioritize correctness and controllability
- high-volume low-value tasks: prioritize cost and latency
- long workflows: prioritize recovery and observability

If one change improves success rate but sharply raises cost and human burden, it is not automatically the better design.

## When To Stop Optimizing

Stop adding structure when these are true:

- the primary issue is already isolated
- the minimum fix already covers the current risk
- additional complexity costs more than it returns
- further changes are mainly chasing formal completeness

A harness is not mature because it is thick. It is mature when it is sufficient.
