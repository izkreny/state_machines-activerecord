> 🤖 Written by AI --- read/modified by izkreny! 🤓

# Plan: move the enum options into the enum section (#6)

The work already exists on the `enum-readme` branch as `25cee76`, which moves "Requirements for Enum Integration" and "Configuration Options" to close the "Rails Enum Integration" section and adds the line on declaring states by name. This branch reuses it, stacked on `feat/GHI-5_enum-options` (#5), whose squashed commit edits the same "Configuration Options" text; `git merge-tree` shows `25cee76` applies there without conflict.

The new requirement line claims that a state with an explicit `value:` beside an enum makes `create!` fail with "Status is invalid". The implementation reproduces that against this branch's code before the line ships, and reports the run in its handoff.

## Steps

- ::S1:: Cherry-pick `25cee76` onto this branch, with its message's subject given `(#6)` and its body's disclaimer line dropped, per the repository's commit rule.
- ::S2:: Reproduce the README's claim: a model with an enum and a state declared with `value:` fails `create!` with "Status is invalid", and the same model with its states declared by name creates and transitions.

## Verification

- ::V1:: `python3 <skill-dir>/scripts/plan-check.py docs/plans/2026-12-12_GHI-6_enum-readme.md`
- ::V2:: `python3 <skill-dir>/scripts/docs-check.py README.md`
- ::V3:: `bundle exec rake` passes.

No test can hold the README's wording or layout: AC1 to AC3 on #6 are the owner's to judge by reading the diff.

## Open questions

None.
