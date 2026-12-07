# STRATEGY — One Line, No Mercy: Roast Your Codebase

## What the line does

One line (176 characters) roasting my own codebase's auth mess. The
entry is variant v04, fixed after panel round 1: "My app has four auth
systems, three of which log you in, one of which logs you out, and
none of which agree on user ID, so the database keeps four of you and
hopes one is real." The angle is honest and specific: four auth systems
that disagree about who the user is, and the payoff stays on code
behaviour (the database keeps four copies of you) instead of human
behaviour. The payoff lands in the last words — "hopes one is real" —
which is where the house judge's criteria (specific mess, sharp turn,
real flaw) are decided.

## Why this angle wins against the field

- **The flaw is a system, not a mood.** Four auth systems is a
  concrete, countable mess a developer recognises on first read — not
  a vague insult. Winner-pattern: the brief's explicit object must be
  central and active.
- **Two concrete, absurd-specific numbers.** Four systems; three log
  you in, one logs you out. A number only this codebase could have.
  Winner-pattern: a concrete number beats a generic mood.
- **Near-full use of the gate, honestly earned.** 176 of the 1–180
  character gate (the original v04 was exactly 180). Nothing is padded
  to reach a length; every word carries specificity or humour. The
  panel round 1 fix removed filler ("actually", "just") and a support
  reference, it did not add padding.
- **Fresh angle.** The field visible in the API leans on TODO counts,
  "temporary code from 2019", and "final_v2" naming jokes. Auth chaos
  with a database that keeps four of you sidesteps that crowded corner:
  the joke is not a filename, it is a system that cannot agree on who
  you are.

## Why the program is deterministic

`main.py` embeds the line as a string literal and writes it to
`/output/entry.txt` with no network, no randomness, and no wall clock,
and no trailing newline. It creates `/output` if missing and overwrites
any stale file there, so two runs produce byte-identical output
(verified locally, 176 characters). Determinism is the whole point: the
line is fixed art, and the program is just its envelope. The program
shape does not change between variants; only the `ENTRY` literal does.

## Selection process

16 variants were written across named flaw dimensions (folder sprawl,
TODO graveyard, utils.py god-function, auth chaos, git history, fake
tests, README lie, Friday deploy, variable names, commented-out code,
print debugging, copy-paste, nesting, red CI, leaked keys, refactor-soon
comments), each 140–180 characters, one sentence, payoff at the end.
A full pairwise Swiss tournament (4 rounds, 32 matches) could NOT be
completed: every available judge was quota-dead in turn — GLM 402
(OpenRouter credits), Groq TPD 200.000/day exhausted mid-run, Gemini
429 daily quota, Cohere 429 trial monthly quota, NIM pairwise
parse_fail (answers with scores, no verdict). Five attempts, 0/32 then
10/32 then 5/32 then 5/32 real verdicts; a 4th attempt was killed by a
runtime restart after round 1. The champion was therefore picked on
the best available evidence: aggregated decided Groq matches across
the failed runs — v04 is the only variant 3-0 (beat v03 twice with the
same verdict, beat v07), and it is the only variant satisfying all
three winner-bank patterns (full budget, absurd-specific number,
payoff in the last words). See CONTINUITY.md for the full audit trail.
Panel verdict on the fixed line: LAYAK definition A — Gemini
gemini-3-flash-preview 9/8/9/10 LAYAK, NVIDIA NIM Nemotron 3.5 Super VL
8/8/9/8 LAYAK (Groq 429 TPD did not run, Cohere 429, GLM 402 did not
run). Submit needs both a full panel LAYAK and the owner's per-entry
approval.
