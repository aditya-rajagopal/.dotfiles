# Naming, ordering, comments, and formatting

These rules apply to every line of Zig written or changed. Apply them to the code being touched; do not expand a task into a repository-wide rename or reformat.

## Naming

- Follow Zig casing: `camelCase` functions, `snake_case` variables and fields, `TitleCase` types and struct files (`Navigation.zig`). Exception: keep acronyms fully capitalized (`VSRState`, `parseHTTPHeader`), not Zig's `VsrState`.
- Get the nouns and verbs right. A name captures what a thing is or does and shows the domain is understood.
- Do not abbreviate: `command`, not `cmd`; `iterator`, not `it`; `index`, not `idx`. Exceptions: primitive integers used as arguments to a sort function or a matrix calculation; and conventional geometry names inside a pure geometry leaf function (`dx`/`dy` deltas, `ax`/`ay` point coordinates, `t` segment parameters). A `_sq` suffix for squared geometric quantities is fine on variables anywhere (`distance_sq`, `margin_sq`); function names spell it out (`distancePointSegmentSquared`, not `...Sq`). Outside such leaves, spell names out (`center_x` for a cell centre, `distance`, `offset`).
- Put units and qualifiers last, sorted by descending significance: `latency_ms_max`, not `max_latency_ms`; `draw_count_max`, not `max_draws`. Related names then group and line up (`latency_ms_min`, `latency_ms_max`).
- Module-level constants may use `SCREAMING_CASE` where the file already does; the qualifier still goes last (`CELL_COUNT_MAX`, not `MAX_CELLS`; `BUCKET_COUNT`, not `NUM_BUCKETS`).
- Infuse names with meaning: `gpa: Allocator` or `arena: Allocator` tells the reader whether `deinit` is needed; `allocator: Allocator` does not.
- Choose related names of equal length so related lines align: `source`/`target`, not `src`/`dest`; then `source_offset`/`target_offset`.
- Prefix a callback or continuation with the name of the function that issues it: `readSector` and `readSectorCallback`. This shows the call history across an asynchronous or deferred hop. Ordinary helpers keep names that describe what they do, even when they have a single caller.
- Prefer nouns over adjectives or participles, so a name can be used directly in prose and composes into derived names: `pipeline` and `pipeline_max`, not `preparing`.
- Never give one name multiple context-dependent meanings. When a term is already taken by another subsystem, choose a different one.

## Ordering

- Files are read top-down: put the most important things first. The main entry point goes first.
- Order a struct as fields, then nested types, then methods. Promote a complex nested type to a top-level declaration.
- When no order is clearly right, sort alphabetically; big-endian naming (units and qualifiers last) makes that useful.

## Comments

- Always say why. Explain the rationale for a decision so the reader can evaluate it. Code alone is not documentation.
- Say how, when the method is not obvious: give a non-trivial test or algorithm a short description of its goal and method up front.
- Comments are sentences: a space after `//`, a capital letter, and a full stop (or a colon when introducing what follows). End-of-line comments may be phrases without punctuation.
- Use an assertion instead of a comment when the fact is critical and surprising (see [safety.md](safety.md#contracts-and-failure-modes)).

## Formatting

- Run the pinned `zig fmt`.
- Hard limit every line to 100 columns, without exception. To wrap a signature, call, or literal, add a trailing comma and let `zig fmt` break it.
- Brace an `if` body unless the whole statement fits on one line.
- Group each resource acquisition with its `defer`/`errdefer` and set the group apart with blank lines before and after, so a missing release is visible.

```zig
fn loadLevel(gpa: std.mem.Allocator, path: []const u8) !Level {
    const bytes = try readLevelFile(gpa, path);
    defer gpa.free(bytes);

    return parseLevel(bytes);
}
```
