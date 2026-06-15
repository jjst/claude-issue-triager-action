# Contributing

This guide focuses on **writing issues that are "ready-to-pull"** — scoped well enough that a
contributor or coding agent can take them straight to a mergeable PR without a round of
clarifying questions.

## What makes an issue "ready-to-pull"

Aim for all five:

1. **Single, bounded deliverable.** One screen, one bug, one rename, one endpoint — not a bundle.
2. **States the problem _and_ the desired outcome.** For bugs, observed-vs-expected. Enough that
   "done" is unambiguous.
3. **A path to the fix.** An explicit approach (steps, named files, invariants) **or** a change
   so self-evident the fix is obvious. Concrete file paths help enormously.
4. **No unresolved _blocking_ design questions.** "Nice-to-figure-out" notes are fine; a decision
   that must be made _before any code_ is not — settle it first.
5. **Unblocked, or explicitly sequenced.** No dependency on unmerged work, or the dependency is
   ordered ("after #NNN").

### Disqualifiers (any one means "not ready yet")

- It's an idea or exploration (the `discussion` template/label, or a title like
  _Explore / Notes / Investigate / Spike / RFC_).
- The body is dominated by open questions or "possible next steps".
- It bundles multiple distinct problems — **split it** into one issue per deliverable.
