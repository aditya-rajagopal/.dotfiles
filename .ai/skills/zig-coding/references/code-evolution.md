# Concrete APIs and justified abstraction

Write for the current domain and preserve the host repository's public contracts. Factor code when shared behavior or an invariant is established and centralizing it reduces mistakes. Repeated shape is evidence, not a required count of three; duplication that causes inconsistent fixes is also evidence.

Prefer concrete parameter types so ownership, representation, and accepted inputs are visible. Use `anytype` or a comptime type parameter for real type variation, such as an established writer interface or numeric implementation. State the required operations and verify the types actually supported. Do not turn one concrete use into a generic framework in anticipation of hypothetical callers.

Prefer direct struct fields for plain data. A trivial getter/setter that adds no semantics is usually unnecessary. An accessor can be justified by invariant enforcement, a computed value, synchronization, or a meaningful abstraction boundary. Existing public accessors need not be removed to enforce this preference; removal is a compatibility decision within the user's task.

Use names that describe the domain operation; naming, ordering, and comment rules are in [style.md](style.md). Keep functions and scopes small enough to audit without fragmenting one invariant across many helpers.

Higher-level helpers should retain the lower-level control their actual callers need. Do not preserve every unused internal escape hatch forever, or break a supported lower-level API incidentally. Distinguish public compatibility from internal implementation cleanup.

During refactoring, preserve error behavior, ownership, aliasing, resource bounds, and measurable performance characteristics. A shorter diff or fewer lines does not prove a better abstraction. Tests should protect observable contracts and relevant failure states, not mirror the new helper structure.

## Function shape

- Push `if`s up and `for`s down. Keep the branching in the parent function and move non-branching work into helpers; one function owns the control flow, and the rest do not care about it.
- Centralize state changes the same way. The parent keeps the relevant state in locals and applies changes; helpers compute what should change and return it. Keep leaf functions pure.
- Declare each variable in the smallest possible scope, immediately before it is needed, and keep few variables in scope at once. A gap between where a value is checked and where it is used (place-of-check to place-of-use) is where bugs live.
- Do not duplicate state or take aliases to it; a second copy can drift out of sync with the first.
- Prefer the simplest return type that expresses the result. Each step adds branches at every call site and spreads up the call chain: `void` over `bool`, `bool` over `u64`, `u64` over `?u64`, `?u64` over `!u64`.
- Use an options struct when arguments can be mixed up; a function taking two arguments of the same integer type must take a struct (for example, a `{ x, y }` coordinate or a min/max rectangle). Float coordinate pairs in pure geometry leaf functions may stay positional. Name a nullable parameter so a `null` literal at the call site reads clearly.
- Pass singleton dependencies (allocator, tracer, `io`) positionally, from most general to most specific. Callbacks go last, mirroring when they run.

## Conditions and control flow

- Join simple peer checks with `and`/`or`. Nest a prerequisite check (non-null, in bounds, initialized) around the checks it enables instead of relying on short-circuit order inside one long condition. When the negative space needs its own handling or assertion, split the condition into nested `if`/`else` branches so each case is visible, and give the `if` an explicit `else`.
- Keep simple conditions on one line when practical. A multiline condition is fine when long names alone cause the wrap.
- Split a condition when parentheses make the boolean grouping hard to read. Function-call parentheses alone are not a reason to split.
- Add a named `const` above an `if` only when it names a meaningful intermediate result or breaks the work into clear local steps, not just to shorten the condition. A `const` evaluates eagerly: never hoist an operation that the condition was guarding (unwrap, index, division, call with side effects).
- Write complex `else if` chains as explicit trees. Keep state queries, decisions, mutations, and failure checks in separate steps.

Hoisting the guarded comparison into a `const` would unwrap `owner` before the null check. Instead, nest the prerequisite and join the peer checks:

```zig
const Owner = struct { id: u32, generation: u32 };
const Node = struct { owner: ?Owner };

pub fn ownedBy(node: Node, owner_expected: Owner) bool {
    if (node.owner) |owner| {
        return owner.id == owner_expected.id and owner.generation == owner_expected.generation;
    }
    return false;
}
```
