# TigerStyle-critical safety

The strict default applies to ordinary Zig work too. Deviations follow the alignment rule in `SKILL.md`; apparent convenience is not justification. Apply these requirements to the code being changed without expanding the task into a repository-wide rewrite.

## Contracts and failure modes

Make preconditions, postconditions, state transitions, and capacity/lifetime assumptions explicit. A function must not operate blindly on data it has not checked: assert its arguments, return values, preconditions, postconditions, and invariants near the operations that depend on them. Aim for an average of at least two meaningful assertions per function. For high-value properties, check both the producing and consuming boundaries, using independently derived facts where possible. Prefer compile-time checks for relationships between constants and layouts. Repository rules that narrow where a check belongs (for example, finite-float checks only where floats enter) take precedence.

Assertions must be side-effect free. Always split compound assertions: `assert(a); assert(b);`, not `assert(a and b);`. Express an implication as a single-line `if (a) assert(b);`. Assert the positive space you expect and the negative space you do not, including states that must never occur; bugs cluster where data crosses between them. Where a fact is critical and surprising, a blatantly true assertion is stronger documentation than a comment. A tautology or an assertion that simply repeats a type guarantee is not a substitute for a useful contract.

Assertions are a safety net, not a substitute for understanding: build the mental model first, encode it as assertions, then write the code and comments that justify it.

Zig's `std.debug.assert` is not always-on validation: failure is illegal behavior, and checks can disappear in `ReleaseFast`/`ReleaseSmall`. Untrusted lengths, headers, indices, OS results, and exhaustion therefore need runtime validation before internal invariant assertions. If production must always detect an internal corruption condition, choose the repository's explicit always-on failure mechanism and account for its cost.

An internal, already validated header can have a magic-value invariant. Bytes just read from a file or network must first be validated, even if a paired assertion exists on the writer. Handle recoverable errors; do not discard them or convert them into `unreachable` to simplify the type.

## Bounds and arithmetic

- Give each finite loop a termination argument and each input-driven operation a resource limit. Derive limits from a contract or capacity; do not invent a constant as a ritual.
- Keep runtime control flow nonrecursive by default. An explicit traversal stack still needs a capacity/depth policy.
- An intentional service/event loop has an explicit lifecycle, shutdown/cancellation behavior, and bounded work per iteration. A fixed total iteration limit would change its purpose.
- Check queue, retry, parser, and allocation budgets with errors or backpressure. Assertions cannot enforce a limit driven by external load.
- Use explicitly sized types (`u32`, `u64`, `i32`) for everything: fields, parameters, return values, counts, and domain quantities. Avoid architecture-specific `usize`; confine it to the expression where a Zig indexing or allocation API requires it, with a checked conversion (`@intCast`) at that boundary.
- Treat an `index`, a `count`, and a `size` as distinct kinds even when they share an integer type. Index to count adds one (0-based to 1-based); count to size multiplies by the unit. Make each conversion explicit and carry the kind in the name (`slot_index`, `slot_count`, `slot_size_bytes`).
- State invariants positively, in the form a loop condition uses: `if (index < count) { ... } else { ... }`, not `if (index >= count)`.
- Validate arithmetic before it can overflow: for a slice length, establish `start <= buf.len` and `len <= buf.len - start` before computing `start + len`. A check after overflowing multiplication is too late. Use checked arithmetic when a capacity calculation can overflow; use wrapping arithmetic only when the algorithm requires it.
- Show intent with explicit integer division (TigerStyle): every integer division names its rounding with `@divFloor`, `@divTrunc`, `@divExact` (asserts no remainder), or `@divCeil`. This applies to unsigned operands too, where the compiler accepts bare `/`; never write `/` on integers, and never hand-roll `(a + b - 1) / b`. Float `/` is unaffected.
- Treat `@intCast`, `@alignCast`, pointer casts, and unchecked access as proof obligations. A type assertion or debug-only check cannot replace validation of attacker-controlled values.
- Guard against buffer bleeds: a buffer that is not fully written, or padding that is not zeroed, can leak stale data and break determinism. Zero or fully overwrite every byte that is later read, hashed, compared, or written out.
- Pass options to library functions and builtins explicitly at the call site instead of relying on defaults (`@prefetch(ptr, .{ .rw = .read, .locality = 3, .cache = .data })`, not `.{}`). A changed default then cannot silently change behavior.
- Do not act directly in reaction to external events (input, OS callbacks, network). Record them, then process them at the program's own pace in bounded batches. This keeps control flow under the program's control and bounds work per tick.

## Example: bounded parsing without allocation

This example uses subtraction to make the length check safe. The window's `start` and `count` may be untrusted; a struct keeps the two integers from being swapped at the call site. The returned slice borrows `buffer`.

```zig
pub const Window = struct { start: u32, count: u32 };

pub fn checkedWindow(buffer: []const u8, window: Window) error{InvalidRange}![]const u8 {
    if (window.start > buffer.len) return error.InvalidRange;
    if (window.count > buffer.len - window.start) return error.InvalidRange;
    return buffer[window.start..][0..window.count];
}
```

## Verification by failure mode

Where the repository's test policy calls for tests, test exhaustively: valid data, invalid data, and valid data becoming invalid. Test the changed contract: zero, exact capacity, one beyond capacity, truncated/malformed input, overflow, and invalid state transitions as relevant. Exercise cleanup and allocation failures when ownership or fallible initialization changes. Fuzzing or deterministic simulation is valuable for parsers/state machines when the risk warrants it; it is not a substitute for understanding invariants.

Use safety-enabled builds to expose illegal behavior and the deployment build mode to check behavior that must not depend on debug assertions. For critical state transitions, verify the promised state after failure, not just the returned error. During review, trace input validation, arithmetic, lifetime, and mutation order together.
