---
name: logic-bug-guard
description: "Prevent and detect business-logic bugs, TOCTOU race conditions, idempotency gaps, state-machine bypasses, numeric/rounding errors, and nullable regressions across any codebase."
---

# Logic Bug, Concurrency & State Invariant Guard

Universal engineering procedure to prevent and uncover business-logic flaws, race conditions, state-machine bypasses, numeric bugs, and edge-case regressions across any language or framework.

## 1. Concurrency, Atomicity & Idempotency
- **Check-Then-Act (TOCTOU) Races**: Wrap multi-step reads-and-writes (balances, quotas, seat/license counts, sequential numbering, token consumption, approval flows) inside atomic transactions with row/key locking (`SELECT ... FOR UPDATE`, optimistic version CAS, or atomic SQL/Redis updates).
- **Idempotency & Retry Safety**: Assume every HTTP POST, webhook, queue worker, and RPC call can be delivered more than once. Enforce idempotency keys, unique database constraints, or state preconditions so retries never double-charge, double-issue, or duplicate notifications.

## 2. State Machine & Contract Integrity
- Define legal states and allowed transitions explicitly; reject backward, skipped, or repeated transitions (e.g., paying a cancelled/draft order, activating a revoked license, approving stale data modified after review).
- Keep coupled records consistent within the same transaction boundary (e.g., order status ↔ payment rows ↔ ledger entries; license status ↔ device activations).
- Before changing a function signature, return shape, or making a field nullable, run `lsp` (`references`) across the workspace to verify every caller, serializer, report, and UI template handles the new shape safely.

## 3. Numeric, Time & Boundary Invariants
- Use exact integer minor units (cents) or fixed-precision decimal types for money and quotas — never IEEE-754 floats.
- Test boundary conditions explicitly: `0`, negative inputs, `discount > subtotal`, integer overflow, empty collections, division by zero, and rounding-remainder distribution.
- Check temporal edge cases: UTC vs local timezone boundaries, month-end rollover, leap years, clock skew, and inclusive vs exclusive expiration checks (`<=` vs `<`).

## 4. Verification Protocol
1. Trace callers and implementations with `lsp` (`definition`, `references`, `diagnostics`).
2. Run the project's static typechecker/analyzer (PHPStan/Larastan, `tsc --noEmit`, `pyright`, `cargo check`, `go vet`).
3. Run targeted deterministic tests exercising both valid flows and rejected boundary/race conditions.
