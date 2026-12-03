# Eval

Development only. Not part of the installed plugin.

- `/prepare-fixture <repo url> <tag>` builds a ground truth file in `fixtures/` and clones the code to `repos/` (not in git).
- `/triage-eval [fixture] [arm] [runs=N]` runs the skill and two simpler baselines (one Finder, and three Finders with a vote) on a fixture and writes results to `results/` (not in git).

## State

Version 3 of the skill has **no eval result yet**. The numbers in the old README (F1 1.0 for each style) came from the version 1 prompts. They do not apply.

## Lessons from the version 1 eval (2026-03)

These are the reasons for the version 3 design.

- All five style presets found all real bugs. The eval could not tell them apart. Version 3 has no presets.
- The difference between presets was only in borderline items. Version 3 shows those with a level (NOT VERIFIED) and lets the reader decide.
- The "paranoid" prompts used about 2 times the tokens with no gain in recall.
- A hostile checker with a strict judge removed real findings.
- Synthetic files with obvious bugs do not show a difference between methods. Use real code with known, dated bugs.
- Scorer agents returned different JSON shapes. The scorer prompt now fixes the shape, and the orchestrator computes the metrics.
