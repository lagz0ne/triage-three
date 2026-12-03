# triage-three

Triage with three roles. Each claim in the report has an evidence level.

## Principle

Progress needs a role that moves fast and makes claims. Speed gives wrong claims too. So a second role tries to break each claim, and a third role reports what is left.

```
Finders   propose claims, one Finder per angle, each works alone
Verifier  gets one claim without its reasoning, tries to refute it
Arbiter   merges, examines the Verifier's work, writes the report
```

The result is only as good as the separation between the roles. Each role is a separate agent type with a fixed tool list, and each role gets only what it needs.

| | Finder | Verifier | Runner | Arbiter |
|---|---|---|---|---|
| Tools | read | read, or run in its own worktree | run in its own worktree | read |
| Material | yes | yes | script only | yes |
| Claims of other Finders | no | no | no | yes |
| Finder's reasoning | its own | **no** | no | only for refuted claims |
| Finder's severity | its own | **no** | no | no |
| Which angle, how many agreed | no | **no** | no | yes |
| Verifier's evidence | no | its own | script and command | yes |

The Runner is not a fourth role. It runs a Verifier's test script a second time in a clean copy, so that a claimed test failure is one that occurred two times.

## Evidence levels

| Level | Meaning |
|---|---|
| **Reproduced** | The Verifier ran a test and saw the failure. The Runner saw it again. |
| **Supported** | The Verifier found the evidence itself and could not refute the claim. The Arbiter found the quote at the given place. |
| **Not verified** | Not confirmed and not refuted. The report says what is missing. |

Refuted claims are counted but not shown.

## How strong is the separation

- **Fixed by the agent types:** each role starts with an empty context. Finders, the read-only Verifier and the Arbiter have no tool that runs or writes. The run Verifier and the Runner work in their own git worktree, not in your files.
- **Asked for in the prompt only:** a role is told to read only the material, but its read tool can open other files. A role with a shell is told not to use the network.
- **To make the second group strict,** turn on the Claude Code sandbox with `/sandbox` before you start. It limits shell writes to the working directory and stops network use, for subagents too (macOS, Linux, WSL2).

Tests run only on committed code in a git repository, because a worktree does not contain changes that are not committed. In other cases the highest level is Supported.

## Install

```bash
claude plugin marketplace add lagz0ne/triage-three
claude plugin install triage-three
```

## Use

It is a skill. Ask for it in plain words, or call it:

```
/triage-three find security bugs in src/auth/
/triage-three review the design in docs/architecture.md
/triage-three check the API docs against the implementation
/triage-three find why payments fail now and then
/triage-three assess the risk of the upgrade to express 5
```

One option: `min=reproduced|supported|unverified` sets the lowest level in the report. The default is `supported`.

```
/triage-three audit lib/ min=unverified     show the borderline claims too
/triage-three audit lib/ min=reproduced     only claims with a failed test
```

The skill selects the angles (one for a narrow question, two to four for a broad one) and tells you. It does one run. It does a second run only when you ask for depth, and it stops when a run adds nothing new.

## Where the ideas come from

Nothing here is new. The skill connects known techniques.

| Part | Source |
|---|---|
| Propose, attack, decide | Devil's advocacy in decision research (Mason 1969; Schwenk 1990) |
| Verifier without the reasoning | Factored verification in Chain-of-Verification (Dhuliawala et al. 2023, arXiv 2309.11495) |
| Each role gets only what it needs | Blinding in trials and peer review; need-to-know and separation of duties in security |
| A test as proof, run a second time | Proof-of-concept validation with independent re-execution (AnyPoC, arXiv 2604.11950) |
| Angles | Perspective-Based Reading in software inspection (Basili et al. 1996) |
| Baselines in the eval | Studies of multi-agent debate against self-consistency (arXiv 2311.17371, 2502.08788) |

## State of the evidence

Version 3 has no eval result yet. The eval in `eval/` compares the skill with two simpler methods (one agent, and three agents with a vote). See `eval/README.md`.

## History

- **3.0** Evidence levels. Separated roles as agent types with fixed tools. Verifier without the Finder's reasoning. Removed: five style presets, point ledgers, the Investor loop, the limit of three angles and three runs.
- **2.x** Point ledgers and the Investor loop.
- **1.0** Pusher, Challenger, Arbiter with five style presets.

## License

MIT
