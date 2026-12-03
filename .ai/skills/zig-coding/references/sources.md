# Sources and verification scope

## Authority for a coding task

Use the user's explicit requirements, applicable repository instructions, and its exact compiler/build graph. This skill supplies strict defaults; it does not silently override an explicitly approved local exception. Inspect the target compiler's bundled language reference and stdlib for API contracts. The skill's examples are not a compatibility promise for every release.

## Zig examples

Last compiled verification of the self-contained examples in `safety.md`, `memory-management.md`, `file-io.md`, and `code-evolution.md` (each built with `zig test` plus a small test exercising its contract):

- Date: 2026-11-26 (`safety.md`, `code-evolution.md`, `file-io.md`); 2026-11-18 (`memory-management.md`).
- Compiler: `0.18.0-dev.362+705a6b4ef`.
- Host target: macOS aarch64.

This records one development snapshot, not the latest stable release or a minimum supported version. Recheck examples against the task's pin. No cross-version or cross-platform test coverage is implied.

Primary references:

- [Zig documentation index](https://ziglang.org/documentation/) — select the matching release, or use the compiler's bundled reference.
- Matching local sources: `std.zig`, `array_list.zig`, `multi_array_list.zig`, `debug.zig`, `testing.zig`, allocator implementations, `Io/Dir.zig`, `Io/Threaded.zig`, and `Io.zig` as relevant.
- [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) — safety/performance priorities, bounded execution, contracts, allocation discipline, naming, and formatting. Rules were selected individually with the user on 2026-11-26. Adopted with deviations: hybrid condition structure (`code-evolution.md`) and Zig casing for functions and files (`style.md`). Not adopted: the 70-line function limit and TigerBeetle's commit-message rules.
- [It takes two to contract](https://tigerbeetle.com/blog/2023-12-27-it-takes-two-to-contract) — paired invariant checks.
- [Semantic Compression](https://caseymuratori.com/blog_0015) and [Complexity and Granularity](https://caseymuratori.com/blog_0016) — concrete code and useful abstraction boundaries.
