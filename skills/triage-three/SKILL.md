---
name: triage-three
description: "Use when the user wants claims about some material tested before they trust them: code, a design, a document, a bug report, a dependency. Trigger phrases: 'triage this', 'find bugs in', 'audit this', 'review this design', 'check this doc against the code', 'find the root cause', 'is this claim true'. Three separated roles: Finders propose claims, a Verifier that does not see their reasoning tries to refute each claim, an Arbiter reports each claim with its evidence level (reproduced, supported, not verified)."
---

Triage with three roles. Argument: $ARGUMENTS

## The idea

A fast finder makes claims. Some are wrong. A second role tries to break each claim. A third role reports what is left and how strong the evidence is.

The result is only as good as the separation between the roles. A Verifier that reads the Finder's argument tends to agree with it. So each role gets only what it needs, and each role is a separate agent type with a fixed tool list.

## Who sees what

You are the orchestrator. You are the only one who holds all outputs. You move data between roles. **You do not judge claims.**

| | Finder | Verifier | Runner | Arbiter |
|---|---|---|---|---|
| Agent type | `triage-three:finder` | `triage-three:verifier` or `triage-three:verifier-run` | `triage-three:runner` | `triage-three:arbiter` |
| Tools | read | read, or run in its own worktree | run in its own worktree | read |
| Material | yes | yes | script only | yes |
| Claims of other Finders | no | no | no | yes |
| Finder's reasoning | its own | **no** | no | only for refuted claims |
| Finder's severity | its own | **no** | no | no |
| Which angle, how many agreed | no | **no** | no | yes |
| Verifier's evidence | no | its own | script and command | yes |

Rules for you:

1. **Use the agent types in the table.** Never use a fork or a general agent for a role: a fork gets this whole conversation, with all the outputs in it.
2. **Send only the fields in the table.** Copy them exactly. Do not add a summary, a hint, or your opinion to a task message.
3. **Do not write role outputs to files.** Keep them in this conversation. A file on disk can be read by the next role.
4. **Do not change a level.** Only the Verifier gives a level and only the Arbiter can lower one.

## Evidence levels

| Level | Meaning |
|---|---|
| **REPRODUCED** | The Verifier ran a script and saw the failure. A Runner ran the same script again in a clean copy and saw the same failure. |
| **SUPPORTED** | The Verifier found the evidence in the material itself and could not refute the claim. The Arbiter found the quote at the given place. |
| **NOT VERIFIED** | Not confirmed and not refuted. The report says what is missing. |
| **REFUTED** | The Verifier found the disproof and the Arbiter agrees. Not in the report. Counted in the totals. |

## Step 1: Goal and plan

Read the goal from `$ARGUMENTS`. If there is no goal, ask the user.

Optional argument `min=reproduced|supported|unverified` sets the lowest level that the report shows. Default: `supported`.

Decide these items and tell the user in two or three sentences. Do not ask for approval. Change the plan if the user objects.

**Material.** What the agents will examine: files, a diff, a document, a pasted report. Find the real paths. Do not start agents on a goal with no material.

**Angles.** One angle for a narrow question. Two to four angles for a broad one. Each angle must be a different way to read the same material, not a different part of it.

| Material | Example angles |
|---|---|
| Code | correctness, security, behaviour under load or failure |
| Design or architecture | failure modes, coupling, hidden assumptions |
| Document | accuracy against the source, completeness, internal consistency |
| Bug report | path to reproduce, other possible causes, what else is affected |
| Dependency or upgrade | breaking changes, security history, maintenance state |

**Run mode.** Use `verifier-run` only if all of these are true. If not, use `verifier`, and the highest level is SUPPORTED.

- The material is code in a git repository.
- The material is committed. A worktree does not contain changes that are not committed. Record the commit with `git rev-parse HEAD`.
- The user did not ask for read-only work.

If there are changes that are not committed in the material, tell the user: tests run on the last commit, or they can commit first.

## Step 2: Finders

Start one `triage-three:finder` for each angle, all at the same time.

Task message: the goal, the angle, the material paths (or the text, if the material is only in the conversation). In a later run, add the earlier claims as `claim` and `where` only.

Each Finder returns claims with five fields: `claim`, `where`, `trigger`, `reasoning`, `severity`.

If no Finder returns a claim, stop and say so.

## Step 3: Verifier

Two claims with the same place and the same fault are one claim. Keep the first wording. Note which angles made it.

Start one Verifier for each claim, all at the same time. If there are more than 15 claims, give the 15 with the highest Finder severity a Verifier each, and put the others in groups of at most 5, in mixed order.

Task message: the goal, the material paths, the commit (run mode only), and for each claim **only** `claim`, `where`, `trigger`. Number the claims again from 1 so that the number does not show the Finder or the angle.

## Step 4: Runner

Only for claims that came back REPRODUCED.

Start one `triage-three:runner` for each. Task message: the commit, `script_path`, `script`, `command`. Nothing else, not the claim and not the Verifier's output.

## Step 5: Arbiter

Start one `triage-three:arbiter`.

Task message: the goal, `min`, the material paths, and for each claim: `claim`, `where`, `trigger`, the angles that made it, the Verifier's level and evidence. Add the Finder's `reasoning` only for REFUTED claims. Add the Runner's exit code and output for REPRODUCED claims.

## Step 6: Another run

One run is the default. Do a second run only if the user asked for depth or the first run shows that a large part of the material was not examined.

Change an angle if it gave nothing. **Stop when a run adds no new claim at SUPPORTED or REPRODUCED.** Ask the user before a third run.

## Step 7: Report

Give the Arbiter's result. Do not edit levels or drop claims.

1. Claims at or above `min`, most severe first. For each: claim, place, level, evidence, severity, recommended action.
2. One line for the levels below `min`: how many, and how to show them (`min=unverified`).
3. Totals: proposed, reproduced, supported, not verified, refuted. For each angle if there was more than one.
4. Run mode used, and what was not examined.

Do not use words such as "verified" or "confirmed" for a claim that is NOT VERIFIED.

## Limits of the separation

Say these to the user if they ask how strong the separation is.

- **Fixed by the agent types:** each role starts with an empty context. Finders, the read-only Verifier and the Arbiter have no tool that runs or writes. The run Verifier and the Runner work in their own git worktree.
- **Asked for in the prompt only:** a role is told to read only the material. Its read tool can open other files on the machine. A role with a shell is told not to use the network.
- **To make the second group strict,** the user can turn on the Claude Code sandbox (`/sandbox`). It limits shell writes to the working directory and stops network use, for subagents too.
