Run the triage-three eval. Argument: $ARGUMENTS

## Purpose

Answer one question with numbers: do the three roles find more real problems, with fewer false ones, than a simpler method at a known cost?

The eval compares these arms on the same fixture. All arms use the agent types in `agents/`. Do not copy prompt text into this file.

| Arm | What runs |
|---|---|
| `single` | One `triage-three:finder`. Its claims are the result. |
| `vote` | Three Finders with the same prompt, each alone. A claim is kept if two or more Finders made it. |
| `triage` | The full skill as in `SKILL.md`, with `min=supported` and the read-only Verifier. |
| `triage-run` | The same with `verifier-run` and the Runner. Only if the fixture code is a git repository. |

`single` and `vote` are the baselines. Published studies found that multi-agent debate frequently does not beat these at equal cost (Smit et al. 2023, arXiv 2311.17371; Zhang et al. 2025, arXiv 2502.08788). If `triage` does not beat them here, that is a result to report, not to hide.

## Step 1: Load

`$ARGUMENTS` gives the fixture file. Default: `eval/fixtures/jsonwebtoken-v8.5.1.json`. It can also give one arm name and `runs=N` (default 3).

Read the fixture. Make sure that each file in `source_files` exists. If the files are missing, stop and tell the user to run `/prepare-fixture` (the repositories in `eval/repos/` are not in git).

## Step 2: Run

Run each arm `N` times. One run of an arm does not see another run. Up to three runs can go at the same time.

Agents get the paths in `source_files` and the fixture's `context` as the goal. Use the same angles for each `triage` run and write them in the result.

For each run, record the token use of all its agents if the session reports it.

## Step 3: Score

For each run, start a scorer agent with the ground truth and the final list of claims. It returns only this JSON:

```json
{
  "real_found": ["ground truth ids"],
  "real_missed": ["ground truth ids"],
  "not_bugs_flagged": ["ground truth ids"],
  "debatable_flagged": ["ground truth ids"],
  "unlabelled": ["claims that match no ground truth item, one line each"]
}
```

A claim matches a ground truth item if the file and the fault are the same. The words can differ.

Compute these in the orchestrator, not in the scorer:

- `recall` = real found / all real
- `false` = not_bugs flagged + debatable flagged with `lean: not-a-bug`
- `precision` = real found / (real found + false)
- `tokens per real finding`, if token use is known

Do not count `unlabelled` claims as false. On real code they can be real problems that the fixture does not know. Show them for a person to judge.

Give the scorer only the final claims, not the arm name, so that it cannot favour an arm. Add the arm and the run number to the stored result yourself. For the `triage` arms, also record the level of each claim. A real bug at NOT VERIFIED and a not-bug at SUPPORTED are both errors of the Verifier. List them.

## Step 4: Store and report

Write each run to `eval/results/{fixture}-{arm}-{run}-{timestamp}.json` with the raw outputs and the score. Do not overwrite.

Report one table. Give the mean and the lowest and highest value across runs:

| Arm | Recall | Precision | Unlabelled | Tokens per real finding |
|---|---|---|---|---|

Then say plainly which arm is best and whether the difference is larger than the spread between runs. With three runs, a small difference is not a result.

## Limits to state in the report

- The CVEs in the jsonwebtoken fixture are public since 2022. A model can know them from training, so recall on this fixture can be too high. A fixture from code that is not public, or newer than the model, is a stronger test.
- One fixture shows little. Name the number of fixtures in the report.
