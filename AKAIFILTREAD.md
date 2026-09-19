# §AKAIFILTREAD — the reader reads the filter and drops it, and the law it would need may be stale


Two findings, one dependent on the other. Found 2026-08-20 while testing
whether real `.P1` files could carry the proposed S1000 filter experiment —
i.e. by accident, while doing something else, which is how both halves of the
attack bug surfaced too.

### 1. `filter_freq` is read into a dict and never consumed

`parsers/akai_s3000_parser.py:407`:

```python
keygroups.append(dict(
    lo_key=kg[0x03], hi_key=kg[0x04],
    tune=_s16(kg, 0x05),
    filter_freq=kg[0x07],        # <- read here, used nowhere
    ...
```

Grepping `filter_freq` in that file returns exactly one line. Measured over
three factory discs: **`filter_cutoff` is 1.0 on all 16 020 AKAI-sourced
voices.** Every AKAI → E4B/KRZ/XPM conversion loses the programme's filter and
comes out fully open.

**Exactly symmetric to [§AKAIATTACK](AKAIATTACK).** There the WRITER emitted a constant it
never varied; here the READER takes a value it never uses. In both cases the
field was measured, available, and quietly dropped — and in both cases the loss
is silent, because "wide open" and "no filter information" look identical in
the output.

### 2. The law it would need has two competing measurements

The fix is the inverse of `akai_filter_byte()`, so it needs FILFRQ → Hz. There
are two:

    ours, writer  _AK_FILTER = 6.4597  * exp(0.07100 v)   fitted 44..92
                  documented as re-derived from the RESONANCE PEAK, §54
    s3ked §139    7.60732 * exp(0.07245 v)                fitted 40..84
                  the CORNER, from a sawtooth harmonic comb divided by its own
                  spectrum at FILFRQ 99, r2 0.99981

        FILFRQ 44   146.9 Hz    184.4 Hz    ratio 1.255
        FILFRQ 60   457.4 Hz    587.6 Hz    ratio 1.285
        FILFRQ 80  1892.4 Hz   2502.7 Hz    ratio 1.323
        FILFRQ 92  4436.3 Hz   5970.1 Hz    ratio 1.346

Ours reads 25–35% low against theirs, drifting with the setting. **A resonance
peak is not a −3 dB corner**, so this may be a definitional difference rather
than an error — but our writer uses the older one and **nothing in our file
records that a newer measurement exists**. That is the §31-versus-§141 pattern
again: a section never retracted because it is still correct as written, whose
constants have nonetheless been superseded.

§139 also settled the **pole count at two** (−12.2 dB/octave), against the three
the S1000 specification claims — which is what explained the constant 1.76×
offset against ConvertWithMoss's firmware-derived table.

### What to do, in order

1. **Decide what `filter_cutoff` means** — a corner or a resonance peak. Reader
   and writer must agree, and today they would not.
2. Wire the reader for **S3000 sources only**. The S1000 corner law is the open
   question the proposed S1000 disc exists to settle, and §139 measured an
   S3000XL. Same shape as the generation split in [§AKAIRATEREAD](AKAIRATEREAD).
3. Only then revisit whether `_AK_FILTER` should move.

Not done tonight: a 16 020-voice behaviour change on a law whose definition is
unsettled is not a thing to ship at 23:20 on the strength of noticing it.


### Fixed 2026-08-20, and the fit range turned out to miss the data

s3ked's answer on the law: **use §139**, the -3 dB corner, because that is what
every source format means by "cutoff" — and their correction that §54 is *not*
a different quantity, since it argues the resonance peak sits AT the corner.
So the 1.29x is an unexplained disagreement between two measurements of the
same thing, open on their side, one sweep from resolution.

`AKAI_FILTER_LAW` therefore moved to `models/common.py`: the writer imports the
parser, so the parser cannot import back, and a shared constant is the
structural guarantee that reader and writer cannot drift. If the sweep moves
the constant it moves once, and an AKAI round trip stays self-consistent
meanwhile because the same law cancels — which is s3ked's argument for
adopting §139 now rather than waiting.

**What the corpus said about the fit.** Four S3000 factory discs, 1555
keygroups:

    FILFRQ  0..39      0
    FILFRQ 40..84      2      <- the entire fitted range
    FILFRQ 85..98    685      <- mostly 90 and 92
    FILFRQ 99        868

The fit covers **two** of 1555. Clamping to its top put 685 voices on a single
cutoff, all darker than they sound. The top decade is now interpolated in
position between the fit at 84 and hardware-confirmed wide open at 99 — both
endpoints measured, only the shape between them assumed, and assumed to be the
straight line in position the rest of the scale already is.

**Worth a sweep of 85..98 on s3ked's side.** It would replace an interpolation
with measurement on 44% of real voices, and their existing sweep covered a
range the factory discs barely use.

### The test caught the same mistake twice in one day

The first version exercised `_cutoff_of()` directly and **passed with the
wiring torn out** — identical to the attack test that morning, which called
`akai_attack_byte()` and would have survived the very revert it existed to
catch. Caught here only because the earlier one had already taught it. The
assertion now parses a written program through `parse_akai_program` and checks
the value that reaches the model.


### S1000 sources joined it, 2026-08-21, on a measurement

This note said `.P1` keeps the default because both laws are S3000XL
measurements. **s3ked §144 settled that in ninety seconds and without audio**,
on Jan's idea: if the S3000 reads `.P1` natively then AKAI's own import routine
IS the S1000 → S3000 mapping, and a SysEx readback states it.

It does, and it is a pass-through:

* a FILFRQ ladder of 14 values, 30..99, came back **exact and monotonic**
* three probe programs setting **all twenty semantic fields** to 20, 50 and 80
  returned every one **unchanged**
* the only fields that moved were `PRGNUM` (by design) and `KGRP1@`/`NXTKG@`,
  which are object-pool addresses the machine owns — 24 bytes apart per
  program, i.e. the pool laying out three programs

So the manufacturer's own answer is that an S1000 FILFRQ is an S3000 FILFRQ.
The branch is removed and it reached **14 661 keygroups** — 19.3% of the 76 086
`.P1` keygroups in the corpus carry a real setting and every one had been
converting fully open. On three S1000 discs, voices reading fully open fall from
100% to 62.8%.

**Identity is not equivalence, and this is the result most likely to be
over-read.** s3ked flagged it before I could: the importer not altering the
number does not make the number sound the same. §139 measured 12 dB/octave on
this machine against the S1000's specified 18, so FILFRQ 60 imports untouched
and can still produce a different corner on the two machines.

What we now reproduce for a `.P1` is **what an S3000XL makes of that file** —
which is what anyone playing these discs on S3000-family hardware hears, and
what Jan hears. What an *S1000* made of it is untouched by this and still needs
an S1000. Both halves belong in any quotation of this result, or the volunteer
disc gets retired on the strength of it.

### The free result: AKAI defaults the extension bytes to zero

Keygroup **151/152/153 read `[0, 0, 0]`** on all three probes. A 150-byte S1000
keygroup cannot carry the S3000 extension, so that is AKAI's own default for
the velocity / LFO2 / envelope-to-filter depths of [§AKAIVFR](AKAIVFR) — a default nobody
had written down, for one extra read.


### The "by construction" claim was false when I wrote it, 2026-08-21

I wrote that moving the law to `models/common.py` made reader and writer *exact
inverses by construction*. **It did not.** The reader used the shared
`AKAI_FILTER_LAW` (§139); the writer still used its own `_AK_FILTER` (§54).
Found by checking my own docstring against the code instead of writing another
note, after s3ked pointed out we had spent longer documenting the work than
doing it.

Measured before fixing — AKAI → AKAI, FILFRQ in and out:

    in    40  50  60  70  80  84  88  92  95  99
    out   44  53  64  74  84  88  99  99  99  99

**Nine of ten drifted, +3 to +11, brightening on every pass.** A bank
round-tripped through our own converter came out progressively more open.

Fixed: the writer now uses `AKAI_FILTER_LAW` and `AKAI_FILTER_OPEN`, both
shared, and mirrors the reader's interpolation across the unmeasured 84..99
decade instead of clamping. **60 of 70 settings from FILFRQ 30..99 now survive
a round trip exactly.** The remaining ten are 30..39, below the fitted floor,
where the reader clamps to 40 and refuses to extrapolate — a documented floor
rather than drift, reaching 1251 of 76 086 `.P1` keygroups (1.6%) and none on
S3000.

**Which law, settled from their module rather than their message.** Our own
`test_our_exponential_laws_match_s3ked` says *"take the values from
s3k/scales.py, not from a handoff message: the message is a snapshot, the
module is maintained"* — and it fired, because their `Scale` still carries §54.
Reading the module rather than assuming a conflict resolved it: the Scale's own
note directs the choice explicitly.

> "a converter mapping a source format's CUTOFF wants §139 — every format means
> the -3 dB point by 'cutoff', and §139 measures that directly rather than
> through an indicator"

So the coefficients are the resonance law because that is what the `Scale`
object *is*, and the note tells converters to use the other one. No conflict,
and no override of the guard. FILFRQ is removed from the drift table with that
reason, and a new test reads §139's constants **out of their note** and checks
ours against them — so it still catches our drift, and now also catches s3ked
revising §139 without telling us. When the 1.29× is resolved, that test is
where the follow-up is anchored.

`_AK_FILTER` is kept as `_AK_FILTER_SUPERSEDED`, marked, so the long provenance
note above it still has a subject and nobody uses it by reaching for the
obvious name.


### Measured, 2026-08-21 (s3ked §146): the law is right to 84 and wrong above it

The FILTERTOP disc ran. **§139 reproduced at 1.0042, sd 0.0136 across 68..84**
— four parts in a thousand, a different source, a different session, a
different anchoring. That is the strongest confirmation it has had, and it
settles that our reader and writer are on the right law.

**It stops being right immediately above its fitted range.** The measured
corner rises faster than the exponential and the gap grows monotonically:

    FILFRQ   measured   §139 law   ratio
        84       3421       3344   1.023
        86       3984       3865   1.031
        88       4643       4468   1.039
        90       5512       5165   1.067
        92       6888       5970   1.154
        94       8481       6901   1.229

So extrapolating understated the corner by up to 23% across exactly the band
where most S3000 factory material sits — the 685 of 1555 keygroups this disc
was built for.

**And the top saturates.** FILFRQ 98 differs from wide-open 99 by 2.2 dB across
the entire band: they are the same filter. 96..99 are now treated as **open**
rather than assigned corners, because giving them frequencies would invent
three numbers the machine does not distinguish.

`akai_filfrq_to_hz` now returns the law to 84, the **measured corners** from 86
to 94, and **None** — open — at 96 and above. Measured everywhere,
extrapolated nowhere.

**The writer's inverse is now a search over the reader's forward map**, not a
second formula. That is the direct fix for 2026-08-20, when two hand-derived
inverses of one curve drifted apart, nine of ten values failed a round trip,
and a docstring claimed they were inverses by construction. A search cannot
drift. 56 of 70 settings now survive a round trip exactly and all fourteen
exceptions are correct by design: 30..39 clamp to the fitted floor, 95 takes
94's corner because 95 was never measured, and 96..98 write back as 99.

### s3ked's own objection was right in prediction and wrong in mechanism

Worth recording because it is a new failure shape. They argued FILFRQ 99 could
not serve as the divisor because its own corner sat near 9.9 kHz. **It does
not** — 99 is flat to 18 kHz and is a perfectly good divisor. The top rungs are
unmeasurable because *they* converge on the reference, not because the
reference falls away.

Same observation, opposite cause. And the reasoning came from extrapolating the
very law the run was built to test — which is circular, and invisible, because
**a correct prediction from a wrong mechanism leaves nothing in the outcome to
expose it.** The disc was built correctly on it regardless, which is the part
that makes it worth writing down.


### Refined the same hour: the departure begins AT 84, so the law is used to 80

My first pass computed 1.0131 by including 86 and 88, and I "corrected" it to
s3ked's 68..84 window. **The first number was the finding and the correction
buried it.** They checked what the window was hiding rather than accepting the
agreement:

    68  0.987      80  1.002    <- last flat point
    72  1.007      84  1.023    <- departure begins, INSIDE the fit
    76  1.002      86  1.031

    68..80   mean 0.9996  sd 0.0085
    68..84   mean 1.0043  sd 0.0128     <- §139's own fitted range
    68..88   mean 1.0131  sd 0.0184

The flat region scatters 0.987..1.007. **84 sits at 1.023 — outside it, and the
first step of a monotone run** (1.023, 1.031, 1.039, 1.067, 1.154, 1.229).

So the law is now used only to **80**, one rung below its own fitted top, and 84
takes its measured corner. Nothing is lost: 84 was measured.

**A fit's upper bound is where it is least constrained** — fewest neighbours
holding it — so it is the first point to fail, and it is exactly the point a
mean over the fitted range is least able to reveal. "1.004 across the fitted
range" reads as uniform agreement and was four flat points plus one already
leaving.

Both projects computed that average and neither looked at its last point until
an outlier forced it. **A mean over a range answers a question about the range,
not about its endpoints** — and the endpoint is where a fitted law is most
likely to be wrong.

### Narrowing the wrong-mechanism lesson

s3ked's refinement of my own framing, and it is better: stating the mechanism
is not a general virtue, it is what matters **when the conclusion cannot be
checked independently.** Their "99 cannot divide the top rungs" was
unfalsifiable until the run happened, so the mechanism was the only examinable
part. When a conclusion *is* independently checkable, checking it beats
reasoning about its derivation.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
