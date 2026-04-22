# Macro Chain Review

## Purpose

Use this skill when a long-running, multi-step engineering task needs deep stability tracking for one critical call chain.

The central assumption is that AI review becomes useful when attention is anchored to one deep call chain. Accurately accumulating evidence for one chain is more valuable than broad, unfocused scanning.

Each round should do one thing: advance the next investigation task for the current chain.

## Runtime Log Structure

Create `review-log/` at the target project root:

```text
review-log/
├── STATE.md
├── QUEUE.md
├── chains/
│   └── <current-chain>.md
├── rounds/
│   └── round-N.md
└── evidence/
    └── <task-id>.md
```

Future agents should read only:

- `review-log/STATE.md`
- `review-log/QUEUE.md`
- the latest file in `review-log/rounds/`

They should not load full `chains/` or `evidence/` history unless needed.

## Workflow

### First Round

1. Scan the project structure and list 3-5 candidate critical chains without reviewing all of them.
2. Select one current chain.
3. Map all nodes with file path, function name, input contract, and output contract.
4. Create `chains/<chain-name>.md`.
5. Update `STATE.md`.
6. Add the first investigation task to `QUEUE.md`.
7. Create `rounds/round-1.md`.

### Later Rounds

1. Read `STATE.md` and `QUEUE.md`.
2. Pick the first active investigation task.
3. Verify contracts, error propagation, type consistency, and async boundaries in node order.
4. Write evidence to `evidence/<task-id>.md`.
5. Update `QUEUE.md`.
6. Update `STATE.md`.
7. Create `rounds/round-N.md`.

## Chain Boundary Rules

Every chain must define:

- Start: the first entry point.
- End: the final output.
- Side-effect boundary: writes, messages, cache updates, or other effects produced by this chain.

A chain includes only the direct runtime call path from start to end. Nodes that do not execute in the current request or event are not part of the chain.

See `docs/en/references/chain-boundary-examples.md` for examples.

## State Machine

Use explicit state transitions. Do not mark a chain `STABLE` just because all obvious tasks are done.

See `docs/en/references/state-machine.md` for the full transition table and hard entry conditions.

## Review Scope

Check:

- Whether each node exists.
- Whether upstream and downstream contracts match.
- Whether errors propagate or are handled correctly.
- Whether async boundaries use the right await/callback behavior.

Do not check:

- Full business logic correctness inside one function.
- Algorithm quality.
- Performance.

