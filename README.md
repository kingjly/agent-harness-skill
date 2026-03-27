# Universal Agent Harness Skills

**[中文文档](./README_CN.md)**

![Type](https://img.shields.io/badge/Type-Skill%20Bundle-1f6feb)
![Scope](https://img.shields.io/badge/Scope-Any%20Agent-0a7f5a)
![Languages](https://img.shields.io/badge/Languages-English%20%7C%20Chinese-8a2be2)
![Approach](https://img.shields.io/badge/Approach-Usage%20Context%20%2B%20Task%20Logic-f59e0b)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

A bilingual skill bundle for designing, reviewing, and improving agent harnesses by starting from actual usage context and real task logic instead of abstract architecture first.

This repository helps you decide:

- what real usage context the project is serving
- whether a harness layer is needed at all
- how thick that harness should be
- which control points are actually necessary
- whether a failure belongs to task definition, prompt structure, tools, model capability, or the harness layer

## Highlights

- Works for any agent, not just coding agents
- Supports both new-project design and existing-system review
- Starts from usage context before architecture judgment
- Focuses on minimum necessary structure instead of framework maximalism
- Separates operating procedure, output template, diagnostic reference, and advanced judgment
- Ships in English and Chinese

## Included Skills

| Package | Language | Purpose |
|---|---|---|
| `agent-harness-en` | English | Main skill for harness design, diagnosis, and review |
| `agent-harness-zh` | Chinese | Main skill for harness design, diagnosis, and review |

Each package contains four files:

| File | Role |
|---|---|
| `SKILL.md` | Main operating procedure |
| `TEMPLATE.md` | Standard output templates |
| `REFERENCE.md` | Context dimensions, failure modes, signals, anti-patterns, and inspection order |
| `ADVANCED.md` | Trade-offs, competing hypotheses, context mismatch, and redesign thresholds |

## When To Use This

Use this repository when you need to:

- start a new agent project without overbuilding the runtime
- review a long-running or unstable agent system
- judge whether the current architecture actually fits the real usage context
- diagnose whether a problem is really a harness problem
- retrofit recovery, verification, observability, or control points into an existing system
- explain why a structure should be added, removed, or kept thin

Do not use it when the task is only a simple single-turn prompt improvement with no structural decision to make.

## Quick Start

### 1. Choose a language

- English: [`agent-harness-en/SKILL.md`](./agent-harness-en/SKILL.md)
- Chinese: [`agent-harness-zh/SKILL.md`](./agent-harness-zh/SKILL.md)

### 2. Start with `SKILL.md`

Use it to determine:

- the actual usage context
- whether you are in design mode or review mode
- whether the issue really belongs to the harness layer
- whether the harness should be thin, medium, or thick
- what the primary issue or structural decision is

### 3. Use `TEMPLATE.md` for output

The template keeps outputs consistent across:

- actual usage context
- task logic and assumptions
- primary diagnosis or design judgment
- evidence
- minimum necessary change
- validation plan
- current validation status

### 4. Open deeper files only when needed

- `REFERENCE.md`: for context dimensions, failure modes, signals, anti-patterns, and inspection order
- `ADVANCED.md`: for ambiguous root causes, context mismatch, redesign thresholds, and trade-offs

## Design Principles

1. Actual usage context and task logic come before architecture.
2. One pass should focus on one primary issue or one primary structural decision.
3. Evidence comes before confident diagnosis.
4. Minimum useful change comes before broad redesign.
5. No improvement is considered successful before validation.

## Repository Layout

```text
.
├── README.md
├── README_CN.md
├── LICENSE
├── agent-harness-en/
│   ├── SKILL.md
│   ├── TEMPLATE.md
│   ├── REFERENCE.md
│   └── ADVANCED.md
└── agent-harness-zh/
    ├── SKILL.md
    ├── TEMPLATE.md
    ├── REFERENCE.md
    └── ADVANCED.md
```

## Typical Uses

### New project startup

Use the skill to define:

- actual usage context
- task goal and completion condition
- side effects and external dependencies
- minimum necessary harness thickness
- structures that should not be introduced yet

### Existing system review

Use the skill to identify:

- the real usage context
- the primary failure symptom
- the most likely problem layer
- the minimum useful correction
- the validation plan before calling the change successful

## Why This Repository Exists

Many agent projects jump too quickly into structure:

- planning layers without real planning needs
- memory without state boundaries
- checkpoints without resume value
- evaluators without verification requirements
- human handoff paths without actual risk

This repository pushes the opposite discipline: understand the usage context, understand the task, then add only what earns its keep.

## Contributing

Good contributions usually improve one of these areas:

- sharper context-to-structure judgment
- clearer failure mode classification
- better validation guidance
- less overdesign in recommended harness changes

Keep additions focused. This is a skill repository, not a general-purpose agent engineering knowledge base.

## License

This project is licensed under the [MIT License](./LICENSE).
