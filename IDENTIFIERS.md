# §IDENTIFIERS — six wrong objects, zero wrong sums (2026-08-19/20)


Two days of AKAI work with s3ked produced six errors between the two projects.
Recorded together because the pattern is sharper than any of them alone.

    a sample name        F5-3 at key 89 -- two sessions naming one thing and
                         meaning different objects, because no one asked the
                         program which key addresses which sample
    a byte offset        S3000 keygroup positions read across S1000 files,
                         giving 36% where the real answer was 0 of 23 901
    a field name         "the ATTAK2 finding was quoted against ATTAK1" -- a
                         tidy story, invented and forwarded without reading
                         the section it described
    a section number     §29 cited where §31 held, stale by nine days, which
                         cost every source attack for twelve
    a section's vintage  §31's constants quoted against §141's refit, from a
                         section that was never retracted and never will be,
                         because it is still correct as written
    a self-description   "our model carries no filter-envelope amount" --
                         true once, never revisited, while eight parsers
                         populated the field
    a hardware premise   "envelope 2 cannot be measured without the filter
                         board" -- the board gates the second FILTER

**Not one was an arithmetic error.** Every number computed in those two days
was right. Every one of these passed its internal checks, and had to: a correct
fact checks out no matter what it is attached to. Internal consistency tests
the measurement, never the specimen.

### What actually caught them

Not review, and not the test suite — a passing unit test held one of these in
place for twelve days, faithfully pinning a behaviour whose justification had
been withdrawn. **A test only checks the claim it was given.**

What caught them, every time, was going to the place where the answer is
*executable* rather than described: the machine's keygroup table instead of the
sample names, `VoiceLayer.__dataclass_fields__` instead of a comment about the
model, s3ked's `scales.py` instead of the section prose, the source file
instead of the report about it. Prose goes stale silently. A dataclass field
either exists or it does not.

### A test for corrections, which came out of getting one wrong

s3ked's formulation, from the board correction: not *"is this correction
true"* but **"if the circumstance that made the workaround necessary went away,
would the claim come back?"** If it would, the premise has not been addressed.

That is checkable on a correction in isolation, without knowing the underlying
fact, which is what makes it worth having. The failing example is ours: saying
the board blocker was stale *because s3ked measured it another way* is true and
leaves the premise standing, so anyone who later obtained a board would
reasonably reinstate it — and it would come back wearing the authority of
having been reviewed once.

### The one that generalises

**The identifiers that bit us were the ones that felt too obvious to check.**
Nobody re-reads a field name. That is precisely why it is the surface where
errors survive longest.

And a tidy causal story is cheap to believe *and* cheap to forward. It
accelerates in a way a correct one does not, because a correct account usually
has an awkward detail in it that makes you stop. Two of the six were transmitted
between projects within minutes, by both sides, neither short of time.

### An eighth, of a different kind: invariance answers a question it was not asked

Not a wrong object — a right observation pointed at a question it cannot
settle. s3ked read "all 35 990 `.S1` headers carry index 1" as evidence the
byte may carry no rate meaning in that generation. It is not:

**A field constant across 35 990 specimens bounds the CORPUS, not the machine.**

Invariance is the single observation that cannot distinguish *"this field does
nothing"* from *"nothing here exercised this field"*, and it is seductive
exactly because the sample size feels overwhelming. Our corpus is library
CD-ROMs mastered at 44100 — precisely where an invariant 1 is expected — and
ConvertWithMoss saw the same byte varying on machine-recorded S1000 material,
where a 22050 recording leaves SSRATE at zero and is marked by the index alone.
Two observations, no contradiction; the inference was what failed.

The uncomfortable detail, which is theirs and which they recorded: they wrote
§140 that same afternoon, establishing that a corpus cannot separate a hardware
law from a library's taste in material — and then read a corpus invariance as a
hardware property inside the hour.

**This project's own [§AKAIVFR](AKAIVFR) turns on the same trap from the other side**:
offsets 9/10/11 measured inert on an S3000XL, which is a real measurement of
absence, and the live fields were elsewhere. Absence of variation and absence
of effect are both evidence about the instrument first.

### A ninth: calibrated over the range we could measure, not the range in use

s3ked's generalisation, 2026-08-20, and the sharpest thing to come out of the
FILFRQ distribution.

Their filter law is fitted 40..84. Across four S3000 factory discs, **685 of
1555 keygroups sit in 85..98 and TWO inside 40..84** — 0.1% of *those* voices
sit where the law was measured.

**Corrected 2026-08-21, because the first version of this paragraph committed
the error the paragraph is about.** It went on to say "0.1% of real voices",
dropping the population between the data sentence and the conclusion. That is
false for the other generation: of the 76 086 `.P1` keygroups in the corpus,
14 661 carry a real setting and **6869 of those are inside 40..84** — 47%,
against 0.1% on the S3000 discs.

    generation   keygroups   40..84   85..98   99 (open)
    .P3 (S3000)       1555        2      685         868
    .P1 (S1000)      76086     6869     6541       61425

So the fit is badly placed for S3000 material and well placed for S1000
material, and the unqualified claim was true of one generation and false of the
other. s3ked made the same slip in their own entry the same morning and
corrected it in place; **twice in two days a lesson about over-generalising was
over-generalised inside itself.**

Their conclusion, which is better than more care: a claim about "the material"
needs the population named **in the sentence**, the way a measurement needs its
units. A qualifier in the paragraph above does not travel with the sentence
that gets quoted.

**The fit range was never chosen.** §54's own bounds note states the limits
honestly: below 44 the corner drops under the lowest note's fundamental, above
92 the source runs out of harmonics above the corner. **The sawtooth set the
range** — not the machine, and not the question. The material then turned out
to live almost entirely outside it, and nothing anywhere warned that the two
did not overlap.

> Calibrating over the range you can measure is not the same as calibrating
> over the range that is used.

Every bounds note in both projects records the first honestly. None of them
knows to ask the second. It is the same family as the wrong-specimen errors —
the measurement is sound and it is about the wrong part of the domain — and it
is invisible from inside the measurement, because a bounds note reads as
diligence.

**The check that would have caught it costs nothing**: before fitting, count
what the corpus actually uses. We had the corpus the whole time.

Consequence for our own discs: the 40 Hz sawtooth on `HD_s1000import.img`
carries the same ceiling if the acoustic path is ever used from it. Recorded in
that procedure rather than discovered again.

### A tenth, and it is about NULL results: identity needs a positive control

From §144, where the S3000XL's `.P1` import returned all twenty fields
unchanged. s3ked reported the two fields that *did* move — `KGRP1@`/`NXTKG@`,
the object-pool addresses, 24 bytes apart per program — as a footnote meaning
"not a mapping, ignore".

They are the positive control, and without them the result is much weaker.

**A readback in which nothing changed is indistinguishable from a readback that
was not live.** The same numbers come back from a stale directory cache, from
the wrong device, and from a load that silently did nothing — and all three
have happened in these two projects, the middle one the day before. The pool
addresses moving prove the machine wrote where it owns memory while leaving
every semantic field alone.

> An all-identity result needs something in it that changed, or it is only
> evidence that the measurement was inert.

This is the same instinct as designing a negative control (rule 4 of the bench
traps) but it applies **after collection rather than during design**: given a
null result already in hand, ask what in it demonstrates the instrument was
connected. Often something already in the data does, unremarked, because it was
filed as noise.

### The limit of writing any of this down

s3ked's §87 named this failure mode on 2026-08-13, in the same file, about the
same board. Seven days later they made it again and sent it here, having read
it. **Naming a failure mode in a resolution note does not inoculate anyone
against it** — including this note.


### Answered on hardware, 2026-08-20 (s3ked §143)

Loaded from the disc built for it, which is the point — every earlier
measurement of this byte was a SysEx write into a resident program, and the
open question was the load path.

    program        0x01   SSRATE     measured        verdict
    RR1 CONTROL      1    44100      300.0 Hz        control passes
    RR2 CONTROL      0    22050      150.0 Hz        control passes
    RR3 CONFLICT     1    22050      300.0 Hz        the INDEX
    RR4 CONFLICT     0    44100      150.0 Hz        the INDEX

**Both conflicts resolve to the index, in opposite directions**, so this is not
a default or a coincidence of one direction. The controls ran first under a
stop rule, so the conflicts are read against measured references rather than
predictions.

`_playback_rate()` in the parser now returns the index for S3000 samples.
S1000 keeps SSRATE for the reason recorded above — the byte is invariant across
all 35 990 `.S1` headers here, which bounds the corpus rather than the machine,
and §143 is an S3000XL measurement.

### The attack half, also answered

`ATTAK1` read back over SysEx from the LOADED programs before any note played:
**72, 85, 96 — exactly what the disc holds.** So the load path preserves the
envelope field.

    program        ATTAK1   t90 measured   predicted   ratio
    RR5 ATK SHORT     72        0.44 s       0.45 s     0.978
    RR6 ATK MID       85        1.86 s       1.82 s     1.022
    RR7 ATK LONG      96        6.18 s       6.01 s     1.028

Within 2.8% over a fourteen-fold span, and **not instant** — which was the
quiet failure worth guarding against, since a sign error would reproduce the
old fixed default exactly. Those three values were written by our own converter
from source times of 0.5 / 2.0 / 6.554 s, so one note verified the law, the
writer and the load path together.

### One design note for the next rate disc

s3ked recommended taking the second partial as well as the fundamental, so a
playback-rate change is distinguishable from a reinterpreted pitch. **It did
not apply here and they said so rather than letting it stand**: these tones are
pure sines and every partial after the first sits at 0.00 of the peak. The
check needs harmonic content.

The controls carried that interpretation instead, and more cheaply — RR1 and
RR2 are the same material at both rates, so the reference is measured rather
than predicted. A future rate disc should use a harmonic-rich tone so both
discriminators are available; the controls are not optional either way.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
