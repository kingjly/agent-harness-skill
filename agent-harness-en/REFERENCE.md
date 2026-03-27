# Diagnostic Reference

## How To Use This File

Use this file to classify the problem and decide what to inspect first.

Do not treat it as an encyclopedia. Read only the entries that are directly relevant to the current task.

## Judge Actual Usage Context First

Before judging architecture, judge how the project is actually used.

At minimum inspect these dimensions:

- who the users are, or which upstream system calls it
- whether execution is synchronous, asynchronous, batch, or event-driven
- frequency, scale, and concurrency pressure
- latency expectations and timeout tolerance
- business cost of incorrect results
- whether actions have real side effects and whether they are reversible
- whether human intervention is allowed and what it costs
- whether evidence retention, auditability, or accountability is required

If these dimensions are unclear, do not jump straight to “too thin” or “too thick” conclusions.

## How Context Changes Architecture Judgment

- high-frequency, low-risk, low-side-effect contexts usually favor thinner structure
- long-running, asynchronous, cross-stage contexts are more likely to need state boundaries and recovery
- high-risk, low-tolerance, high-audit contexts are more likely to need verification, evidence retention, and human handoff
- high-concurrency or latency-sensitive contexts usually do not justify extra layers without a clear payoff
- the same task logic can justify different harness decisions under different contexts

## Separate Problem Types First

### Task Definition Problem

Common signals:

- the goal itself is unclear
- there is no clear completion condition
- unacceptable outcomes are undefined
- the task contains conflicting requirements

Priority action:

- clarify the task and success criteria first

### Model Capability Problem

Common signals:

- the model still fails the key reasoning step after the structure is simplified
- the same input still fails under a clean and well-ordered context
- the dominant failure looks like a capability ceiling rather than workflow loss of control

Priority action:

- evaluate capability limits first

### Prompt Structure Problem

Common signals:

- instructions conflict
- context priority is mixed up
- critical constraints are missing from the decision point
- task decomposition is fine, but the model keeps misreading instructions

Priority action:

- repair prompt structure first

### Tool Contract Problem

Common signals:

- tool input or output is unstable
- side effects are undocumented
- failure types cannot be distinguished
- the agent looks erratic, but the root cause is actually a poor tool contract

Priority action:

- repair the tool interface and contract first

### Harness Problem

Common signals:

- state organization is confused
- stage boundaries are unclear
- stopping conditions are unclear
- recovery strategy is harmful
- critical outputs are unchecked
- observability is too weak to locate failure

Priority action:

- continue with harness diagnosis

## Common Harness Failure Modes

### Completion Condition Is Unclear

Observable signals:

- the system keeps doing more work without a real finish line
- output is large, but completion is ambiguous
- success and failure are judged subjectively

Check first:

- whether completion is defined
- whether unacceptable outcomes are defined
- whether stopping conditions are defined

Do not do first:

- do not add more steps immediately

### Stopping Condition Is Unclear

Observable signals:

- the task stops too early
- the task refuses to stop
- similar actions repeat without progress

Check first:

- whether stopping conditions exist
- whether retry limits exist
- whether “keep trying” and “stop now” are separated

### State Contamination

Observable signals:

- an earlier intermediate error poisons all later steps
- temporary information becomes a durable fact
- previous-turn context interferes with the current task

Check first:

- whether temporary state and must-keep state are separated
- whether evidence is retained instead of only conclusions

### Context Organization Loss

Observable signals:

- the longer the task runs, the more it drifts
- important constraints fade late in the task
- the same conclusion gets recomputed repeatedly

Check first:

- whether all information is pushed into one undifferentiated context
- whether derived state can be discarded or recomputed

### Distorted Planning

Observable signals:

- the system can plan but not execute
- plans and actions drift apart
- a fixed workflow still performs excessive dynamic planning

Check first:

- whether the task really needs a planning layer
- whether planning actually controls anything important

### Tool Usage Organization Problem

Observable signals:

- tool calls happen in a confused order
- the same tool is called repeatedly without purpose
- tool side effects are not controlled

Check first:

- whether actions are idempotent
- whether actions require confirmation or permission control
- whether tool failures are distinguishable

### Verification Is Missing

Observable signals:

- bad outputs enter the next stage unchecked
- success rate fluctuates with no explanation
- the final answer often looks “almost right”

Check first:

- which outputs truly require verification
- whether deterministic validation is available
- whether generated text is being mistaken for established fact

### Retry Is Harmful

Observable signals:

- every failure triggers the same action again
- each retry makes the state worse
- cost rises without a success-rate gain

Check first:

- which failures are safe to retry
- which failures should roll back, degrade, or stop
- whether retry limits exist

### Missing Checkpoints

Observable signals:

- the workflow is long but every failure restarts from zero
- intermediate stages are expensive
- recovery cost is obviously too high

Check first:

- whether there is a real need to resume from the middle
- whether checkpoints are worth the maintenance cost

### Long-Term Memory Pollution

Observable signals:

- a new task inherits an old conclusion incorrectly
- previous bias is preserved too easily
- the system becomes more confident and less accurate over time

Check first:

- whether long-term memory is necessary
- whether write conditions are too loose
- whether evidence and versioning are retained

### Subtask Boundary Confusion

Observable signals:

- subtasks overlap
- responsibility boundaries are unclear
- one failed subtask collapses the whole workflow

Check first:

- whether each subtask can be judged independently
- whether subtasks exchange explicit state

### Human Handoff Design Is Wrong

Observable signals:

- high-risk actions have no human fallback
- low-risk actions escalate too often
- once handed off, the human still cannot understand the current state quickly

Check first:

- which points truly require human handoff
- whether state and evidence are preserved for takeover

## Quick Signals That The Structure Is Too Thin

- no explicit completion condition
- side-effecting actions exist without control points
- critical outputs require verification but none exists
- for long workflows or high redo cost, there is no meaningful recovery path
- multi-stage tasks lack stage-level observability

## Quick Signals That The Structure Is Too Thick

- a simple task is forced into many layers
- a fixed workflow is over-planned
- long-term memory is added without cross-stage state needs
- checkpoints are added without resume value
- directly verifiable outputs still get independent evaluation
- there is no real risk but approvals and human handoff are still complex

## Harness Thickness Guide

### Thin

Good fit for:

- short tasks
- no external side effects
- no cross-stage durable state
- low redo cost

### Medium

Good fit for:

- multi-step tasks
- external tool or system calls
- some state must be retained
- full rerun is no longer the only reasonable recovery

### Thick

Good fit for:

- long workflows
- expensive or irreversible actions
- strict verification needs
- permission, cost, time, or compliance constraints
- human fallback needs

## Recommended Inspection Order

Check in this order:

1. actual usage context and service goal
2. task logic and completion condition
3. stopping condition
4. state boundaries
5. actions and side effects
6. verification needs
7. recovery strategy
8. human handoff
9. observability and metrics

Only after these are examined should you move into deeper structural redesign questions.
