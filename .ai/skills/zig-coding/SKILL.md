---
name: zig-coding
description: Use when implementing, debugging, reviewing, or optimizing Zig code and build.zig integration, with strict TigerStyle safety and performance standards.
---

# Zig Coding

Write robust, high-performance Zig. Prioritize **safety, performance, then developer experience**. The default is **TigerStyle-critical**; a small task does not silently select a weaker profile. Scale investigation to the change, while preserving the engineering standard.

## Establish the target

Use the repository's pinned compiler and build conventions. Compare that pin with `zig version`/`zig env` when compilation or API compatibility matters. A different compiler on `PATH` is not the target. Resolve unfamiliar or changing APIs from the matching stdlib source; do not migrate the project to make a remembered snippet work.

## Engineering contract

- **Design for performance early.** Account for workload, algorithmic complexity, bytes moved, allocation frequency, and I/O. Prefer bounded storage, contiguous access, and batching where they fit the workload. Measure changes to established hot paths and support optimization claims with before/after evidence.
- **Plan memory before steady state.** Default to preallocated capacity and no allocation, freeing, or growth after initialization. Make allocation phases, ownership, lifetimes, and capacity exhaustion visible. An allocator parameter alone does not justify runtime allocation.
- **Stream sequential transformations.** Prefer bounded streaming over full-file intermediates; make buffer lifetimes and memory budgets explicit.
- **Bound work and validate boundaries.** Use nonrecursive runtime control flow and explicit limits on externally driven work, queues, retries, and input sizes. Handle malformed input and resource exhaustion with runtime checks and errors. Assert arguments, return values, preconditions, postconditions, and cross-field invariants (at least two meaningful assertions per function on average, split rather than compound); pair critical checks across producer/consumer boundaries.
- **Protect state transitions.** State the failure guarantee. Complete fallible preparation before committing mutations that must be atomic; account for aliasing and pointer invalidation during growth. Clean up owned resources on every exit.
- **Keep mechanisms concrete.** Prefer direct fields and concrete parameter types. Accessors that enforce invariants or meaningful semantics, and generics with real type variation, are justified uses. Preserve existing public APIs within the requested scope.
- **Make control flow explicit.** Push `if`s up and `for`s down; the parent owns branching and state, and leaf helpers stay pure. Join simple peer checks with `and`/`or`; nest prerequisite checks (existence, bounds) around the checks they enable, and use nested `if`/`else` when the negative space needs handling. Extract named `const`s only to clarify steps, never in a way that evaluates a guarded operation early. Details and an example: [code-evolution.md](references/code-evolution.md#function-shape).
- **Keep state narrow and signatures simple.** Smallest scope, declared at first use; no duplicated or aliased state; simplest return type; options structs for mixable arguments. See [code-evolution.md](references/code-evolution.md#function-shape).
- **Make arithmetic intent explicit.** Use explicitly sized integer types rather than `usize`. Integer division always uses `@divFloor`/`@divTrunc`/`@divExact`/`@divCeil`, never bare `/`, even on unsigned types. Keep index, count, and size distinct. See [safety.md](references/safety.md#bounds-and-arithmetic).
- **Write for the reader.** Naming, ordering, comments, and formatting in [style.md](references/style.md) apply to every line written or changed: no abbreviations, units and qualifiers last, comments that say why, at most 100 columns.
- **Add no dependencies** beyond the Zig toolchain without explicit approval; write tooling scripts in Zig.

## Exceptions require alignment

A necessary OS/API constraint or a demonstrated subsystem requirement may justify a deviation. First describe the exact rule, necessity, alternatives, and safety/performance cost; isolate the deviation behind a narrow boundary where possible. Existing **explicit user or applicable repository approval** counts. Mere existing usage does not. If approval is absent, prepare the concrete proposal and obtain user agreement before adopting the exception; continue unaffected work. Keep the approved rationale near the boundary. Do not ask again for the same approved scope.

The allocation-phase and approval rules govern shipped runtime paths. `build.zig`, tests, comptime code, and one-off tools still follow the safety, bounds, and ownership rules, but may allocate as needed without an approval round.

## Read only what the task needs

| Decision | Reference |
|---|---|
| Compiler mismatch, stdlib API, build imports, test commands | [toolchain.md](references/toolchain.md) |
| Contracts, arithmetic, parser bounds, critical review | [safety.md](references/safety.md) |
| Allocation phases, ownership, OOM, growable containers | [memory-management.md](references/memory-management.md) |
| File/directory I/O, streaming buffers, atomic replacement | [file-io.md](references/file-io.md) |
| MultiArrayList, handles, ABI/layout | [data-layout.md](references/data-layout.md) |
| Hot paths, concurrency, benchmarks, SIMD, comptime | [performance.md](references/performance.md) |
| Refactoring, abstraction, accessors, generics, function shape, signatures, condition structure | [code-evolution.md](references/code-evolution.md) |
| Naming, ordering, comments, formatting: read before writing or reviewing any code | [style.md](references/style.md) |
| Provenance and example verification scope | [sources.md](references/sources.md) |

Use the relevant row directly; there is no mandatory reference-reading sequence. Resolve paths relative to this skill directory. Run experiments in the task workspace.

## Completion evidence

Use the project's actual build/test graph. Exercise changed boundary behavior and relevant failure paths, then run required repository checks. Report the compiler used, checks and outcomes, approved deviations, and performance evidence when applicable. If the target toolchain or benchmark is unavailable, identify the unverified claim instead of implying success.
