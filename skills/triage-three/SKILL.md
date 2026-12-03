---
name: triage-three
description: "Use when the user wants claims about some material tested before they trust them: code, a design, a document, a bug report, a dependency. Trigger phrases: 'triage this', 'find bugs in', 'audit this', 'review this design', 'check this doc against the code', 'find the root cause', 'is this claim true'. Three separated roles: Finders propose claims, a Verifier that does not see their reasoning tries to refute each claim, an Arbiter reports each claim with its evidence level (reproduced, supported, not verified)."
---

Triage with three roles. Argument: $ARGUMENTS

## The idea

A fast finder makes claims. Some are wrong. A second role tries to break each claim. A third role reports what is left and how strong the evidence is.

The result is only as good as the separation between the roles. A Verifier that reads the Finder's argument tends to agree with it. A judge that did the work tends to accept it. So each role gets only what it needs, and the role that gives the verdict is not the role that did the work.

## Who sees what

You are the orchestrator. You are the only one who holds all outputs. You move data between roles. **You do not judge claims.**

| | Finder | Verifier | Arbiter |
|---|---|---|---|
| Agent type | `triage-three:finder` | `triage-three:verifier` | `triage-three:arbiter` |
| Material | yes | yes | yes |
| Claims of other Finders | no | no | yes |
| Finder's reasoning | its own | **no** | only for refuted claims |
| Finder's severity | its own | **no** | no |
| Which angle, how many agreed | no | **no** | yes |
| Verifier's evidence | no | its own | yes |

Rules for you:

1. **Use the agent types in the table.** Never use a fork for a role: a fork gets this whole conversation, with all the outputs in it.
2. **Send only the fields in the table.** Copy them exactly. Do not add a summary, a hint, or your opinion to a task message.
3. **Do not write role outputs to files.** Keep them in this conversation.
4. **Do not change a level.** Only the Verifier gives a level and only the Arbiter can lower one.

## Evidence levels

| Level | Meaning |
|---|---|
| **REPRODUCED** | The Verifier ran a script and saw the failure. The Arbiter ran the same command and saw the same failure. |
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

**Tests.** If the material is code that can be run here, permit tests. Then REPRODUCED is possible. If not, or if the user asked for read-only work, the highest level is SUPPORTED.

## Step 2: Finders

Start one `triage-three:finder` for each angle, all at the same time.

Task message: the goal, the angle, the material paths (or the text, if the material is only in the conversation). In a later run, add the earlier claims as `claim` and `where` only.

Each Finder returns claims with five fields: `claim`, `where`, `trigger`, `reasoning`, `severity`.

If no Finder returns a claim, stop and say so.

## Step 3: Verifier

Two claims with the same place and the same fault are one claim. Keep the first wording. Note which angles made it.

Start one Verifier for each claim, all at the same time. If there are more than 15 claims, give the 15 with the highest Finder severity a Verifier each, and put the others in groups of at most 5, in mixed order.

Task message: the goal, the material paths, whether tests are permitted, and for each claim **only** `claim`, `where`, `trigger`. Number the claims again from 1 so that the number does not show the Finder or the angle.

## Step 4: Arbiter

Start one `triage-three:arbiter`.

Task message: the goal, `min`, the material paths, and for each claim: `claim`, `where`, `trigger`, the angles that made it, the Verifier's level and evidence. Add the Finder's `reasoning` only for REFUTED claims.

## Step 5: Another run

One run is the default. Do a second run only if the user asked for depth or the first run shows that a large part of the material was not examined.

Change an angle if it gave nothing. **Stop when a run adds no new claim at SUPPORTED or REPRODUCED.** Ask the user before a third run.

## Step 6: Report

Give the Arbiter's result. Do not edit levels or drop claims.

1. Claims at or above `min`, most severe first. For each: claim, place, level, evidence, severity, recommended action.
2. One line for the levels below `min`: how many, and how to show them (`min=unverified`).
3. Totals: proposed, reproduced, supported, not verified, refuted. For each angle if there was more than one.
4. Whether tests were permitted, and what was not examined.

Do not use words such as "verified" or "confirmed" for a claim that is NOT VERIFIED.
