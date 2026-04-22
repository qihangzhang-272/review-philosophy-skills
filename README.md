# Review Philosophy Skills

[中文说明](README.zh-CN.md)

Two agent skills for long-running code review work:

- `macro-chain-review`: track one critical call chain over time with a state machine and task queue.
- `adversarial-review`: generate and investigate system-stability failure hypotheses for the current call chain.

The core idea is simple: broad, unfocused AI review is cheap but often shallow. For long-running engineering tasks, the useful unit of review is one deep call chain that can be mapped, investigated, resumed, and verified across multiple agent sessions.

## Skills

### `macro-chain-review`

Use this when a project needs long-term review continuity around a single important call chain.

It creates a `review-log/` workspace in the target project:

```text
review-log/
├── STATE.md
├── QUEUE.md
├── chains/
├── rounds/
└── evidence/
```

The intended behavior is:

1. Identify candidate critical chains, but select only one current chain.
2. Map that chain's nodes, edges, contracts, async boundaries, and error paths.
3. Maintain `STATE.md` as the single source of truth.
4. Maintain `QUEUE.md` as the task dispatch list.
5. Let future agents resume from state and queue instead of rereading all history.

### `adversarial-review`

Use this after a current chain has been selected, or when investigating a stability risk in an existing code path.

This is not primarily a security-audit skill. It focuses on system stability and boundary failures:

- call contract mismatches
- null and empty-value semantics
- invalid state transitions
- async errors and missing awaits
- partial writes and consistency failures
- idempotency problems
- error propagation gaps
- lifecycle and configuration edge cases
- schema drift and compatibility problems

It separates speculation from evidence with explicit conclusion levels:

```text
HYPOTHESIS
INVESTIGATING
SUSPICIOUS
CONFIRMED
DISPROVED
BLOCKED
```

A finding should only become `CONFIRMED` when there is a real code path, trigger condition, and failure consequence.

## Recommended Workflow

1. Run `macro-chain-review` to select and map one current critical chain.
2. Let it create or update `review-log/STATE.md` and `review-log/QUEUE.md`.
3. Dispatch one queue item to `adversarial-review`.
4. Investigate one or a few targeted stability hypotheses.
5. Write evidence back to `review-log/evidence/<task-id>.md`.
6. Update `QUEUE.md` and `STATE.md`.
7. Repeat in the next agent session from the state files, not from scratch.

## Examples

The installable skill folders use progressive disclosure: each skill has a concise `SKILL.md`, with detailed reference material in `references/` loaded only when needed.

Generated review logs are not part of the installed skill itself; they are runtime output created inside the target project. This repository includes curated examples so readers can inspect the expected output shape:

```text
examples/
├── macro-chain-review/
│   └── review-log/
│       ├── STATE.md
│       ├── QUEUE.md
│       ├── chains/
│       ├── evidence/
│       └── rounds/
└── adversarial-review/
    └── evidence-based-stability-report.md
```

The macro example shows a multi-round state-machine flow. The adversarial example shows how a stability hypothesis becomes a confirmed issue only after concrete code evidence is recorded.

## Installation

Clone or download this repository, then copy the skill folders into your agent skills directory.

For Claude-style skills:

```powershell
Copy-Item -Recurse .\skills\macro-chain-review "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse .\skills\adversarial-review "$env:USERPROFILE\.claude\skills\"
```

For Codex-style skills, copy them into your Codex skills directory if your environment supports local skills:

```powershell
Copy-Item -Recurse .\skills\macro-chain-review "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse .\skills\adversarial-review "$env:USERPROFILE\.codex\skills\"
```

## Repository Layout

```text
skills/
├── macro-chain-review/
│   ├── SKILL.md
│   └── references/
│       ├── chain-boundary-examples.md
│       └── state-machine.md
└── adversarial-review/
    ├── SKILL.md
    └── references/
        └── hypothesis-library.md

examples/
├── macro-chain-review/
└── adversarial-review/

docs/
└── en/
    ├── macro-chain-review.md
    ├── adversarial-review.md
    └── references/
```

## Language Versions

- `README.md`: English overview.
- `README.zh-CN.md`: Chinese overview.
- `skills/`: canonical installable Chinese skill files.
- `docs/en/`: English documentation translations for the skill instructions and reference material.

The installable skill folders are kept in one canonical language to avoid duplicate skill names and triggering ambiguity. If you want installable English skill variants, copy the translated docs into new skill folders with distinct names, such as `macro-chain-review-en`.

## Design Notes

These skills are designed to reduce three common failure modes in agentic code review:

1. Repeated broad scans that do not accumulate useful evidence.
2. Later agents losing the thread of what earlier agents investigated.
3. Risk reports that blur the line between plausible hypotheses and confirmed code defects.

The intended review discipline is narrow, resumable, and evidence-aware.

## License

MIT
