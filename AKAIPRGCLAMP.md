# §AKAIPRGCLAMP — WITHDRAWN: the clamp is not silent and the fix I proposed was already rejected (2026-08-18)

> **This finding was withdrawn.** It is kept for the trace of how it was reached and why it failed; do not build on it.


> **WITHDRAWN the same evening. This filed a bug against code that was already
> correct, for the second time today.** Both of its claims are wrong:
>
> **1. It is not silent.** `build_akai_volume` already warns:
> *"this volume holds more than 128 programs, and MIDI has 128 program numbers.
> Programs past the 128th all carry number 127 and will stack on one program
> change; they remain selectable from the sampler's own panel."* The final
> clause is a nuance this section missed entirely — the programs are not lost,
> only unreachable by program change.
>
> **2. The fix it proposed was already considered and rejected, with better
> reasoning.** The writer's own note says splitting at 128 is *"NOT"* the
> solution: the machine holds more than 128 happily, they are all selectable
> from the panel, and *"splitting a volume that would have loaded is the
> over-tight clamp this project has recorded twice as the worse failure"*. It
> also explains why clamping beats wrapping — damage lands on the tail, so
> 0..126 stay individually addressable, rather than being spread over the
> low numbers most likely to be reached for.
>
> **Why it looked silent:** the bench generator that hit it calls
> `build_program` directly and never reaches `build_akai_volume`, which is where
> the warning lives. That is the same bypass that defeated the name-uniqueness
> defence in [§AKAINAME12](AKAINAME12) — a second path to the disc that skips the writer's
> judgement, and a second wrong conclusion drawn from it.
>
> **The transferable part:** a bug found through a bench script must be
> reproduced through the production path before it is filed. Twice today a
> working component was blamed because the harness went around it, and both
> times the evidence looked clean.
>
> The observation below about the clamp's mechanics is accurate and is kept;
> only the "silent" framing and the proposed fix are withdrawn.

`writers/akai_s3000_writer.py`, in `build_program`:

```python
p[0x0f] = min(prog_num, 127)
```

**The clamp is correct and the silence is not.** MIDI program numbers are seven
bits; there is no byte value that addresses a 129th program. So the writer cannot
give every program a unique number once a volume passes 128 — but it can stop
pretending it did.

**Why it matters.** Programs sharing a PRGNUM do not merely become hard to
select: they **stack**, and one program change fires all of them together. That
is measured on the S3000XL, not inferred, and it is the mechanism behind the
retracted [§AKAILOOPRATE](AKAILOOPRATE) — an evening of measurement made on three programs
sounding at once. Reproduced directly against the writer:

```
132 programs requested 0..131  ->  128 distinct PRGNUM values
PRGNUM 127 shared by requested 127..131  (5 programs)
```

### How it was found, which is the transferable part

Staging `RATECAL` I asked for PRGNUM 130-133. The generator printed:

```
RATE  44100  PRGNUM 130  ch 8
RATE  22050  PRGNUM 131  ch 9
RATE  11025  PRGNUM 132  ch 10
RATE  32000  PRGNUM 133  ch 11
```

— four distinct numbers, exactly as intended. The image held **127 four times**.
Every line of that log was true about the *request* and false about the *bytes*,
and no amount of re-reading it would have shown the difference. Reading the
finished image back with the ordinary parser took one call and showed it at once.

**So the rule is: a generator is not finished when it has written; it is finished
when it has read back.** `gen_akai_ratecal_disc.py::_verify_written` now does
this and raises rather than warns, because a measurement disc that is quietly
wrong is worse than no disc. Worth porting to the other `gen_*` scripts.

### Two candidate fixes

1. **Warn at write time.** Cheapest, and it converts a silent stack into a
   visible one. `build_akai_volume` knows how many programs it is emitting, so
   the check belongs there rather than in `build_program`, which sees one at a
   time and cannot know it is the 129th.
2. **Split the volume at 128 programs**, the way `bank_splitter.py` already
   splits E4B banks at their limits. Structurally the honest fix — 128 is a real
   hardware addressing limit, exactly like the 1000-sample E4B ceiling — and it
   keeps every program reachable by program change. More work, and it needs a
   naming convention for the overflow volume.

**Recommendation: do both, warn first.** The warning is a few lines and removes
the silence today; the split can follow. Note that a volume can legitimately hold
far more than 128 *files* (an S3000 directory holds 510 entries), so this is not
a rare edge — a large drum library converted into one volume reaches it.

**Not yet checked:** whether the machine's own SAVE renumbers on the way out, and
what a real library disc does with its 129th program. Both are one look at a
corpus volume with more than 128 programs, offline, no hardware needed.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
