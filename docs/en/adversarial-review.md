# Adversarial Review

## Purpose

Use this skill to generate and investigate system-stability failure hypotheses for the current critical call chain.

This is not primarily a security-audit workflow. It targets stability failures, boundary cases, call contract mismatches, state-machine problems, async errors, consistency gaps, and idempotency failures.

Each round should investigate one or a few targeted hypotheses, not perform a full scan.

## Hypothesis Library

Select 5-10 relevant hypotheses from these categories:

- call contract problems
- boundary input problems
- state-machine problems
- async chain problems
- consistency problems
- idempotency problems
- error propagation problems
- lifecycle problems
- configuration boundary problems
- compatibility problems

See `docs/en/references/hypothesis-library.md` for the complete list.

## Conclusion Levels

Use explicit conclusion levels:

```text
HYPOTHESIS
INVESTIGATING
SUSPICIOUS
CONFIRMED
DISPROVED
BLOCKED
```

## Evidence Bar for `CONFIRMED`

A finding can be `CONFIRMED` only when all of these are true:

1. Real code files have been read.
2. The report points to a concrete file path and line number or function name.
3. The report describes the trigger condition.
4. The report describes the failure consequence.

If any condition is missing, mark the finding as `SUSPICIOUS`, not `CONFIRMED`.

"This is common in legacy code" is not evidence. "High probability" is not evidence. Only a concrete code path is evidence.

## Workflow

1. Understand the call-chain context.
2. Generate a short hypothesis list.
3. Investigate each hypothesis in targeted code locations.
4. Update each conclusion level.
5. Write a report.
6. If paired with `macro-chain-review`, write confirmed evidence back to `review-log/evidence/<task-id>.md` and update `QUEUE.md`.

## Report Shape

```markdown
# Adversarial Review Report

## Project
## Review Scope
## Hypotheses and Conclusions
## Confirmed Issues
## Suspicious Issues
## Disproved Hypotheses
## Summary
```

Keep confirmed findings concrete and evidence-backed. Keep speculative findings clearly marked.

