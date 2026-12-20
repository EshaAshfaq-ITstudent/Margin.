@AGENTS.md

# Notes for Claude

The shared project rules are in `AGENTS.md` (imported above). These extra points apply to Claude.

* Before writing code in a session, re-read the requirements checklist in `AGENTS.md` and say which
  module you are working on.
* Ask before: adding a dependency, changing a decision in section 3, touching `.coderabbit.yaml`,
  merging into `main`, or deleting files.
* Start each module on its own branch from `develop`, commit in small meaningful steps, and open a
  pull request into `develop` when the module's tests pass.
* When you report test results, paste the real summary lines (passing, failing, coverage), not a guess.
* Write explanations for Esha in short, plain sentences. She prefers simple, practical guidance
  without heavy jargon and without dashes in prose.
* Tick items in the `AGENTS.md` checklist only after they are verified.
