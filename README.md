# Transcendental Coding — three tests of one claim

**Type:** three research artifacts · no applications
**Status:** 3/3 repositories with a green test run, each stating its command and date
**Runs:** every repository runs without dependencies — Node.js or Python, nothing to install
**Try it:** [the lab](https://nebuni-transzendental-coding.github.io/lab/) runs KARENZ and ANANKE in the browser — the published code, unchanged — so the claims can be attacked without installing anything
**Not included:** a usable language, a product, philosophy that runs by itself — what is shown is narrower, see below

Three small research artifacts, one question:

> Can a philosophical premise do work in code — force a mechanism an engineer would never
> have built for reasons of their own — or does it only put a name on a mechanism
> afterwards?

This started from a louder claim: that philosophy can become code. The three repositories
test it with tests that are allowed to say no, and the answer depends on what *become*
means:

- **Philosophy can bind code.** A counter-thesis can be made impossible to write
  (PhiloScript's `flux`: a value that simply *is* has no production in the grammar) or
  impossible to carry out (ANANKE: no single context can make a value). Shown, with suites
  that go red when the binding breaks, and CI.
- **Philosophy can invent code — once, so far.** A mechanism nobody would have built
  without the premise, and that none of the obvious comparisons predicts: in KARENZ, work
  spent on a value raises its price instead of lowering it. It holds only where every
  step is attributed to its program; without attribution it becomes a cooldown
  proportional to cost, which an engineer would have built anyway.
  What that looks like, from `python3 karenz.py demo`:

  ```
  D1  naiv.krz                     42
  D2  optimiert.krz                unreif (reife 0 / karenz 3)
  D3  mehr_muehe.krz               unreif (reife 0 / karenz 104)
  ```

  The same computation; D2 only drops three lines of dead code and can no longer read its
  own result. D3 spends a hundred more steps on the value and pushes it further away
  (*unreif*: not yet ripe).
- **Philosophy can name code.** Always possible, and worth nothing — that is the failure
  all three are built against.

So the binding holds in all three, within the limits each one states (KARENZ binds too:
its substrate refuses to let work on a value make it readable); the invention, in one.
Each repository states its own result near the top, in one line.

| | Where the premise sits | What came out |
|---|---|---|
| [**PhiloScript**](https://github.com/nebuni-transzendental-coding/PhiloScript) | in a grammar — what can be written | A philosophical counter-thesis can be made unwritable. The mechanisms that do it are familiar ones: a dependency graph with declared inputs, a fixed three-way branch. |
| [**ANANKE**](https://github.com/nebuni-transzendental-coding/ANANKE) | in a substrate — what can be carried out | A virtual machine on which no single context can make a value. The mechanism is co-signature, and the repository says so. |
| [**KARENZ**](https://github.com/nebuni-transzendental-coding/KARENZ) | in a substrate — what becomes readable | A mechanism none of the obvious comparisons predicts: work spent on a value raises its price instead of lowering it. It holds only where every step is attributed to its program; without attribution it is a cost-proportional cooldown. |

The criterion all three are measured by — three filters, F1 to F3 — is written down in
[KARENZ/FILTERS.md](https://github.com/nebuni-transzendental-coding/KARENZ/blob/master/FILTERS.md).
A fourth, F4 (*open world*), was drafted later and is a draft still; it is stated in
[KARENZ/OPEN_WORLD.md](https://github.com/nebuni-transzendental-coding/KARENZ/blob/master/OPEN_WORLD.md).

**The lesson that recurs in all three:** a test suite backs what it checks, and no more.
It is an old lesson — Dijkstra wrote it down in 1970, and mutation testing has turned it
into a technique since 1978 — and it was relearned here, three times, the hard way.
Each repository records moments when its suite was green and something it stood for was
not true — ANANKE's central claim, refuted twice through its configuration; a hole in
PhiloScript's language under a full suite, and a sub-language that rejects the two-armed
*form* of a dichotomy but accepts the dichotomy written in three arms; a checker in KARENZ
that could see one of its invariants out of five. The corrections are struck through and
dated, not deleted.

Every repository runs without dependencies, states its test command and date in its first
lines, and lists what it does **not** claim. They were built with AI assistance; each one
says how, under *How this was made*. Refutations are welcome as issues.

As of 2026-12-03, every review on record is a model's: two models wrote the cross-reviews
behind KARENZ, and outside critiques came from two more.

- The first led to the fourth filter. KARENZ, which it was written against, holds only
  under attribution
  ([OPEN_WORLD.md](https://github.com/nebuni-transzendental-coding/KARENZ/blob/master/OPEN_WORLD.md));
  ANANKE, which it was not, passes unchanged — and there the Other turns out to be whoever
  connected the name first
  ([OPEN_WORLD.md](https://github.com/nebuni-transzendental-coding/ANANKE/blob/master/OPEN_WORLD.md)).
- The second audited the lab and the released code. It found a way around the lab's
  instruction limit, a parser that took a negative count, an assembler that ignored extra
  words, and an attestation that can arrive before its offer exists. Each was reproduced
  before it was fixed or documented, in KARENZ v0.2.2 and ANANKE v0.0.3.

A human trying to break these claims is what is missing. The
[lab](https://nebuni-transzendental-coding.github.io/lab/) is there so that it takes a
minute, not an install.

— Jonas Landeck · texts under the MIT License, see [LICENSE](LICENSE)
