---
name: triage-three
description: "Use when the user wants claims about some material tested before they trust them: code, a design, a document, a bug report, a dependency. Trigger phrases: 'triage this', 'find bugs in', 'audit this', 'review this design', 'check this doc against the code', 'find the root cause', 'is this claim true'. Three roles: Finders propose claims, a Verifier that does not see their reasoning tries to refute each claim, an Arbiter reports each claim with its evidence level (reproduced, supported, not verified)."
---

Triage with three roles. Argument: $ARGUMENTS

## The idea

A fast finder makes claims. Some are wrong. A second role tries to break each claim. A third role reports what is left and how strong the evidence is.

```
Finders   propose claims, one Finder per angle, each works alone
Verifier  gets the claim only, tries to refute it against the material
Arbiter   merges, checks the Verifier, writes the report
```

Two rules make this work. Do not weaken them.

1. **The Verifier does not see the Finder's reasoning.** It gets the claim, the place and the trigger. It must find the evidence itself. A Verifier that reads the Finder's argument tends to agree with it.
2. **Evidence has levels, and the report shows the level.** An argument is weaker than a test that fails.

| Level | Meaning |
|---|---|
| **REPRODUCED** | The Verifier ran something and saw the failure. The report gives the command and the output. |
| **SUPPORTED** | The Verifier found the evidence in the material itself, tried to refute the claim and could not. The report gives the quote and its place. |
| **NOT VERIFIED** | The Verifier could not confirm the claim and could not refute it. The report says what is missing. |
| **REFUTED** | The Verifier found the disproof. Not in the report. Counted in the totals. |

## Step 1: Goal and plan

Read the goal from `$ARGUMENTS`. If there is no goal, ask the user.

Optional argument `min=reproduced|supported|unverified` sets the lowest level that the report shows. Default: `supported`.

Decide these items and tell the user in one or two sentences. Do not ask for approval. Change the plan if the user objects.

**Material.** What the agents will examine: files, a diff, a document, a pasted report. Find the real paths. Do not start agents on a goal with no material.

**Angles.** One angle for a narrow question. Two to four angles for a broad one. Each angle must be a different way to read the same material, not a different part of it.

| Material | Example angles |
|---|---|
| Code | correctness, security, behaviour under load or failure |
| Design or architecture | failure modes, coupling, hidden assumptions |
| Document | accuracy against the source, completeness, internal consistency |
| Bug report | path to reproduce, other possible causes, what else is affected |
| Dependency or upgrade | breaking changes, security history, maintenance state |

**Can the Verifier run things?** Yes, if the material can be run and the session permits commands. Then REPRODUCED is possible. If not, the highest level is SUPPORTED. Tell the user which case applies.

## Step 2: Finders

Start one Finder for each angle, all at the same time. Use the Finder prompt in `references/prompts.md`. Give each Finder the paths to the material, not a copy of it, unless the material is only text in the conversation.

Each Finder returns a list of claims. Each claim has five fields: `claim`, `where`, `trigger`, `reasoning`, `severity`.

If no Finder returns a claim, stop and say so.

## Step 3: Verifier

Remove duplicates: two claims with the same place and the same fault are one claim. Keep a note of which angles made it.

Start one Verifier for each angle that has claims, all at the same time. Use the Verifier prompt in `references/prompts.md`.

**Give the Verifier only `claim`, `where` and `trigger`.** Do not give it `reasoning` or `severity`.

Each Verifier returns one level for each claim, with its evidence.

## Step 4: Arbiter

Start one Arbiter. Use the Arbiter prompt in `references/prompts.md`. Give it all five fields of each claim, the Verifier results and the paths to the material.

The Arbiter:

- examines each REFUTED result. If the disproof is wrong, it changes the level to NOT VERIFIED and says why.
- does not raise a level. Only evidence from the Verifier can make a claim SUPPORTED or REPRODUCED.
- gives the final severity.
- marks claims that more than one angle made.

## Step 5: Another run

One run is the default. Do a second run only if the user asked for depth or the first run shows that a large part of the material was not examined.

In a new run, give each Finder the list of claims already made, with the instruction not to repeat them. Change an angle if it gave nothing.

**Stop when a run adds no new claim at SUPPORTED or REPRODUCED.** Ask the user before a third run.

## Step 6: Report

1. Claims at or above `min`, most severe first. For each: claim, place, level, evidence, severity, recommended action.
2. One line for the levels below `min`: how many, and how to show them (`min=unverified`).
3. Totals: proposed, reproduced, supported, not verified, refuted. Give the totals for each angle if there was more than one.
4. What was not examined, if anything.

Do not use words such as "verified" or "confirmed" for a claim that is NOT VERIFIED.

## Notes

- Each role is a new subagent. Finders do not see each other. The Verifier does not see Finder reasoning.
- The prompts are in `references/prompts.md`. That file is the only source for prompt text.
- Agents read the material themselves from the paths. Do not paste large files into prompts.
