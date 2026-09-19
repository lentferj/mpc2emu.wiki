# §AKAIRATEREAD — the reader takes SSRATE, the writer trusts byte 0x01


Our writer acts on [§AKAIRATEQUANT](AKAIRATEQUANT): byte `0x01` selects the playback rate and
SSRATE at `0x8a` is descriptive. `akai_s3000_parser.py:207` does the opposite —
`rate = _u16(data, 0x8a) or 44100` — so the two halves of this project disagree
about which field is real.

Measured over 19 340 sample headers on 43 factory discs:

* **SSRATE == 0 in exactly 1.** The 0 Hz case ConvertWithMoss fixed (commit
  c5df170d, 2026-08-20, independent work — they hit it on machine-recorded
  material) barely occurs on library CD-ROMs, so our `or 44100` fallback is not
  causing visible damage today.
* **4242 headers (22.0%) carry a nonzero SSRATE that contradicts byte 0x01**:
  1538 have index 1 (44100) with SSRATE 22050, and 1290 declare 48000, which the
  machine cannot play at all.

Under our own reading those 4242 play at the rate the index picks, an octave
from what we read.

### What is actually unknown

**Which field the machine honours for a sample loaded FROM DISK.** s3ked
measured a RESIDENT sample by writing `0x01` over SysEx; that does not settle
the load path, and the machine may well rewrite one field from the other on
load. Note also that **all 5331 `.S1` headers carry index 1**, so the byte may
carry no rate meaning at all in the S1000 generation — in which case the reader
is right for S1000 files and wrong only for S3000 ones.

### The test

Build a volume with two samples whose index and SSRATE deliberately contradict
(index 0 / SSRATE 44100, and index 1 / SSRATE 22050), load it from disc, and
play both. An octave separates the two readings, so one note settles it. Do NOT
write the fields over SysEx for this — the whole question is what the LOAD does.

Until then, do not "fix" the reader to prefer `0x01`: on this corpus that would
change the read rate of 22% of all samples on the strength of a measurement
taken through a different path.

### The generation constrains the fix, whatever the disc says

s3ked flagged the S1000 question after §142; measured here over the **whole**
disc corpus rather than the twelve discs of the first pass:

    .S1   byte 0x01 == 1 in 35 990 of 35 990 headers   (0.00% at 0)
    .S3   byte 0x01 == 1 in 17 332, == 0 in 961        (5.25% at 0)

**The byte does not vary at all in the S1000 generation.** A field constant
across 35 990 specimens carries no information, so on `.S1` files it cannot be
read as a rate selector — and 1503 of those headers declare SSRATE 22050 while
the index says 44100, so preferring the index there would read every one of
them an octave high.

Cost of a naive "prefer 0x01" fix, per generation:

    .S1   3242 of 35 990 samples change read rate   (9.0%)
    .S3   3744 of 18 293                            (20.5%)

**So the fix must be generation-aware whatever the disc returns**, and the disc
can only speak for S3000 — it is an S3000XL, and §139 showed this family shares
a protocol without sharing its hardware.

One consistency check worth keeping: ConvertWithMoss hit the index byte varying
on **machine-recorded** S1000 material (SSRATE 0 for 22050 recordings). Our
corpus is entirely library CD-ROMs, mastered at 44100, which is exactly where a
constant 1 would be expected. The two observations do not conflict; they say the
byte is meaningful on S1000 but exercised only outside our corpus.

### The disc also carries an attack check, and why it belongs here

s3ked raised it and it is the same question wearing different clothes: **every
attack measurement on their side was made by writing the field over SysEx into
a resident program.** So was the filter law, the level scales and the tuning
constants. If a disk load can transform one header field, assuming it leaves
the envelope fields alone is the assumption this section exists to doubt.

`RR5`/`RR6`/`RR7` therefore carry ATTAK1 72/85/96, written by our own converter
from source times of 0.5 / 2.0 / 6.554 s — so the check tests the load path and
the writer's conversion in one note. Predicted t90 is 0.45 / 1.82 / 6.01 s
against `0.000201173 * exp(0.10844 * ATTAK1)`, and reading ATTAK1 back after
the load settles the load-path half directly.

**The failure this defends against is quiet.** A sign error in the conversion
gives every program an instant attack — which is exactly what the old fixed
default gave — so the disc would sound like a clean conversion of a bank that
happened to have no attacks. Nothing about it would look wrong.


### Outcome, 2026-08-20 — the candidate law is dead and ours is confirmed

s3ked ran the test the same afternoon (§141, `e47955c`). Resident sine, SUSTN1
99 so the note holds at full, V_LOUD 0, note-on to 90% of plateau:

    ATTAK1   measured t90   CWM predicts   ratio
        70          0.320          2.797    0.11
        80          1.060          7.316    0.14
        90          3.140         19.021    0.17
        99          8.600         47.553    0.18

**The free falsification named above was the one that landed**: ATTAK1 99
reaches full level in 8.6 s, not 47.6. The linear-accumulator model is roughly
7x too slow for the attack stage throughout. It remains the best available
account of decay and release, where it agrees with our measurements to 1.2% —
so this is a limit on one stage, not a refutation of their firmware reading.

Our own law fits, including outside its fitted range: against
`0.9 * 0.000201173 * exp(0.10844 * ATTAK1)` the ratio is 0.982, sd 0.06, with
ATTAK1 99 at 1.033 despite the fit running only 55..90. Reproduced here
independently before wiring.

**The shape test is the part worth keeping**, because it needs no law:

    t50/t90:   linear ramp 0.5/0.9 = 0.556      exponential ln2/ln10 = 0.301
    measured (ATTAK1 70..99):  0.500  0.547  0.548  0.558

A ratio of two numbers from one capture cancels the level calibration, the
plateau definition and the entire rig, so it identifies the amplitude attack as
a linear ramp independently of whether any constant is right.

Below ATTAK1 70 the times collapse into the 20 ms analysis window and are
floor-limited. Recorded as unmeasurable, **not** as disagreement.

### Why it was broken — corrected, because the first account was wrong too

The writer's justification quoted s3ked **§29**, "attack fits neither a rate
nor a duration". That was true when written, and **their §31 withdrew it the
same day**: four models fitted per curve identified the amplitude attack as a
linear ramp, and a linear-in-amplitude ramp read on a dB axis is a *curve*, so
a slope taken from its middle depends on how far the curve extends. The
span-dependence was the detector. §31 states in as many words that `ATTAK1` is
a genuine duration, and gives a law.

So we cited the **right field** and a **superseded version** of the finding.
Verified against their `docs/RESOLUTION_NOTES.md` here rather than taken on
report.

**The first version of this section said something else** — that the
justification quoted the `ATTAK2` finding against `ATTAK1`, a field mix-up.
That account came from s3ked, who withdrew it within the hour after opening
their own section, having produced it (their words) *"while writing up a
section whose entire subject is correct facts attached to wrong objects"*. The
fields were never confused. It is recorded rather than deleted because the
wrong story was tidier than the true one — two field names differing by one
character is a better story than a nine-day-old citation — and tidier stories
survive review.

While correcting it I found a **second stale citation of the same §29** in the
same comment block, this one attached to `ATTAK2`: it said the filter attack
fits neither a rate nor a duration, when §31 settles its *shape* and leaves
only its **depth-scaling** open (the same value reads 0.38 s at MODVFILT1 25
against 1.14 s at 18). `ATTAK2` stays unwired either way, but for the true
reason now.

### The rule this yields, which is about time and not fields

**A finding quoted across a project boundary must carry when it was true.**

An append-only investigation log is mostly intermediate states, written in the
same voice as the conclusions. §29 does not announce that it is about to be
superseded, because at the time it was not. A reader who does not read *forward*
from a section cannot distinguish a retracted step from a settled one — and a
consumer in another repo, who receives sections quoted rather than the file,
cannot see it at all. **A section number alone is not a citation**; a
superseding section can exist and usually does.

Note also that the constants moved without the section being retracted: §31's
law is `0.000150326 * exp(0.11175 v)` and §141's refit is `0.000201173 *
exp(0.10844 v)`. They agree to 2.5% at ATTAK1 80, so nothing was wrong — but a
citation of §31 alone would now be quoting superseded constants from a section
that still stands.

This remains the fourth instance in two days of a correct fact attached to the
wrong object; only the *object* here is a moment in time rather than a field or
a sample. **Not one of the four was a calculation error.** The countermeasure
has not changed and was not applied by either of us: go and read the source.
Restating the rule is not the same as following it.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
