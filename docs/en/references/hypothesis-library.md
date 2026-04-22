# Hypothesis Library

Select the 5-10 hypotheses most relevant to the current chain.

## 1. Call Contract Problems

- `CONTRACT-01`: parameter types differ at a call boundary, such as string vs number.
- `CONTRACT-02`: return structures differ, such as null vs undefined vs thrown exception.
- `CONTRACT-03`: null semantics differ between caller and callee.
- `CONTRACT-04`: error handling style differs, such as throw vs error object.

## 2. Boundary Input Problems

- `BOUNDARY-01`: empty array or empty collection is not handled.
- `BOUNDARY-02`: empty string or missing field is not handled.
- `BOUNDARY-03`: invalid enum value is not rejected.
- `BOUNDARY-04`: oversized input is not rejected or truncated.
- `BOUNDARY-05`: expired or deleted resource is still used.

## 3. State-Machine Problems

- `STATE-01`: invalid state transition is not blocked.
- `STATE-02`: repeated submission creates duplicate side effects.
- `STATE-03`: calls happen out of order.
- `STATE-04`: completed task is executed again.

## 4. Async Chain Problems

- `ASYNC-01`: async call is not awaited while later logic depends on the result.
- `ASYNC-02`: async error is not caught and fails silently.
- `ASYNC-03`: write continues after timeout, creating dirty data.
- `ASYNC-04`: retry creates duplicate side effects.

## 5. Consistency Problems

- `CONSISTENCY-01`: database write succeeds but cache update fails.
- `CONSISTENCY-02`: queue message is sent but local transaction fails.
- `CONSISTENCY-03`: multi-step operation partially commits without rollback.
- `CONSISTENCY-04`: read and write paths use different data sources.

## 6. Idempotency Problems

- `IDEMPOTENT-01`: retry creates duplicate records.
- `IDEMPOTENT-02`: repeated call creates duplicate billing or notification.
- `IDEMPOTENT-03`: review logs or state records are written repeatedly.

## 7. Error Propagation Problems

- `ERROR-01`: lower-level error is swallowed and upper layer sees success.
- `ERROR-02`: error code is lost or replaced while propagating.
- `ERROR-03`: user receives failure but system has already written data.
- `ERROR-04`: upstream treats operation as successful while downstream failed.

## 8. Lifecycle Problems

- `LIFECYCLE-01`: initialization order is wrong.
- `LIFECYCLE-02`: resource is not released.
- `LIFECYCLE-03`: shutdown flow loses in-flight tasks.

## 9. Configuration Boundary Problems

- `CONFIG-01`: missing required environment variable has no clear failure.
- `CONFIG-02`: default config is dangerous in production.
- `CONFIG-03`: local and production behavior differ.

## 10. Compatibility Problems

- `COMPAT-01`: new code fails on old data.
- `COMPAT-02`: migration misses part of the data.
- `COMPAT-03`: caller still uses old protocol and new version is not backward compatible.

## Selection Principles

Prefer hypotheses that:

- directly relate to the current chain,
- apply to legacy or recently refactored code,
- are naturally high-frequency in the tech stack, such as async error capture in Express 4.x.

Avoid hypotheses that:

- do not match the tech stack,
- are already protected by framework behavior and have no bypass evidence.

