# triage-three

Triage with three roles. Each claim in the report has an evidence level.

## Principle

Progress needs a role that moves fast and makes claims. Speed gives wrong claims too. So a second role tries to break each claim, and a third role reports what is left.

```
Finders   propose claims, one Finder per angle, each works alone
Verifier  gets one claim without its reasoning, tries to refute it
Arbiter   merges, examines the Verifier's work, writes the report
```

The work and the verdict are separate. Each role is its own agent and gets only what it needs, so that one role cannot lead the next.

| | Finder | Verifier | Arbiter |
|---|---|---|---|
| Material | yes | yes | yes |
| Claims of other Finders | no | no | yes |
| Finder's reasoning | its own | **no** | only for refuted claims |
| Finder's severity | its own | **no** | no |
| Which angle, how many agreed | no | **no** | yes |
| Verifier's evidence | no | its own | yes |

The Arbiter gives the verdict but did none of the work. It can lower a level. It cannot raise one.

## Evidence levels

| Level | Meaning |
|---|---|
| **Reproduced** | The Verifier ran a test and saw the failure. The Arbiter ran it again and saw the same. |
| **Supported** | The Verifier found the evidence itself and could not refute the claim. The Arbiter found the quote at the given place. |
| **Not verified** | Not confirmed and not refuted. The report says what is missing. |

Refuted claims are counted but not shown.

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
| Each role gets only what it needs | Blinding in trials and peer review |
| A test as proof, run a second time | Proof-of-concept validation with independent re-execution (AnyPoC, arXiv 2604.11950) |
| Angles | Perspective-Based Reading in software inspection (Basili et al. 1996) |
| Baselines in the eval | Studies of multi-agent debate against self-consistency (arXiv 2311.17371, 2502.08788) |

## State of the evidence

Version 3 has no eval result yet. The eval in `eval/` compares the skill with two simpler methods (one agent, and three agents with a vote). See `eval/README.md`.

## History

- **3.0** Evidence levels. One agent type for each role. Verifier without the Finder's reasoning. Removed: five style presets, point ledgers, the Investor loop, the limit of three angles and three runs.
- **2.x** Point ledgers and the Investor loop.
- **1.0** Pusher, Challenger, Arbiter with five style presets.

## License

MIT
