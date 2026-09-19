# §KRZNULLRUN — the double-null does nothing; the rule was removed (CLOSED 2026-09-14)


**Implemented 2026-09-14 as the conservative reading; the measurement that would
narrow it has not been made.**

`_break_null_runs` in `writers/krz_writer.py` forbids two consecutive envelope
stages that both carry level 0 and time byte 3 (zero seconds), because
[§KRZDBLZERO](KRZDBLZERO) found the K2000 reading that as the end of the envelope and looping
back to Att1 while the key is held.

### What is already settled, without hardware

Three broader readings of the same symptom were available. All three are refuted
by output this project has always produced — 500 of 500 envelopes across the
attack × decay × sustain × release space contain **every one** of these:

| candidate trigger | where it already occurs, always |
|---|---|
| two consecutive ZERO-TIME stages, any level | `Att2`/`Att3` are always `(100, 0.00)` |
| a single `(level 0, time 0)` stage | `Rel3` is always `(0, 0.00)` |
| two consecutive NO-OP stages (no time, no level change) | `Att2`/`Att3`, after `Att1` ends at 100 |

If any of those were the trigger, every bank this writer has ever made would
re-cycle under sustain. None is heard to. **Only "both fields zero, twice in a
row" survives**, which is what the rule encodes.

**THAT INFERENCE IS WEAKER THAN IT READS, and k2kremote showed why hours after
it was written (2026-09-14).** Measuring the loop-type field directly, `seg3F`
produced **one onset on a 6 s held note — indistinguishable from `Loop: Off`**.
Not an anomaly: it loops to the start of attack segment 3, which on that
envelope ran 0% to 0%, so the loop was active and traversed a span with no level
change. **A loop can be running and completely silent.**

So "no bank is heard to re-cycle" does not by itself establish "no trigger
fires". The refutation above holds only under the additional premise that **the
trigger's loop target is Att1** — which is what [§KRZDBLZERO](KRZDBLZERO) actually observed
("looping the whole envelope back to Att1"), and from Att1 a re-cycle is audible
on any envelope that rises at all. Stated rather than assumed, because it is
load-bearing: if some trigger loops to a later segment instead, it could be
firing on our output today and nobody would hear it.

The rule is unaffected either way — it is the conservative side — but the
*confidence* in the three exclusions is conditional, and the six-program bank
below should read the panel's `Loop` field on every program rather than only
listening. [§KRZDBLZERO](KRZDBLZERO)'s own subjects read `Loop: Off` on the panel, so whatever
the null pair triggers is probably not that field; recording it per program is
what would turn "probably" into a fact.

### What is open

Whether that is *the* trigger or merely *sufficient* for it. Narrower
possibilities the evidence does not separate:

- only the **second** stage's fields matter, not both;
- it must be the **last** pair of the envelope, not any pair;
- the level must be zero but the time need only be **below some threshold**
  rather than exactly zero.

Each would let the rule be relaxed. None would let it be widened, which is why
shipping ahead of the measurement is safe: **a bench result can only take stages
out of the rule's scope, never add them.**

### CLOSED: measured on our own file, off media, with a control in the bank

`~/temp/NULLRUN_HWTEST.KRZ`, four programs one byte apart, written to the Gotek
and loaded at 200–203. Held 20 s, analysed 0.4–10 Hz at 0.054 Hz bins:

| prog | | sustain | mod peak | × median |
|---|---|---|---|---|
| 203 | `LOOPPOS` double-null **+ seg1F** | −46.8 dB | 2.378 Hz | **6066** |
| 200 | `NULLRUN` double-null | −49.7 dB | 9.946 Hz | 43 |
| 201 | `NULLPAD` Rel3 padded one step | −49.7 dB | — | — |
| 202 | `RELREAL` real 50 ms release | −49.7 dB | — | — |

**The three `Loop: Off` programs agree to 0.00 dB, and the control separates by a
factor of 140.** The double-null does nothing — on the panel path and on the file
path, with a control that fires in both.

**So the rule is removed.** `_break_null_runs`, its constants, its collector and
`KRZ_NULL_STAGE_SPACED` are gone; the catalogue is back to 41 codes. Two tests in
`tests/test_krz_writer.py` now assert the shape **is** emitted, so re-adding the
padding fails loudly rather than passing quietly.

### Three instrument faults on the way, none of them in the machine

**The first pass reported the control as dead.** The onset detector was carried
over from the panel sweep — rising edge after falling below a gap — but these
programs sustain at 87%, so a `seg1F` loop modulates a held level instead of
firing bursts out of silence and the level never falls far enough to re-arm. It
counted one onset on all four, control included. Caught by four identical peak
levels: **identical numbers are a smell.**

**A spurious 20.00 Hz appeared in all three `Loop: Off` programs.** Two
explanations were offered and both were wrong — not the sample's loop (it loops
at 0.51 Hz, not 50 ms) and not a search-band ceiling (the band ran to 60 Hz).
It is **block-RMS framing aliasing the carrier**, proved synthetically on a pure
220 Hz tone with no amplitude modulation at all, where the spurious peak *moves
with frame length*: 40.00 Hz at 5 ms, 59.83 at 4 ms and at 8 ms. A real feature
of the audio does not care what frame length you view it through.

**And the bank's own ship guard caught two build bugs before the bench.** The
padding bypass keyed on call order divided by an assumed two envelopes per preset
— there is one, since the filter envelope skips `_fill_env` at `filter_type` 0 —
so it landed on the wrong programs. And PGM 1 and PGM 4 are byte-identical by
design, so the loop-flag patch could not locate PGM 4 uniquely and the guard
refused rather than risk flipping PGM 1. **Both would have produced a bench
session measuring two identical programs.** The guard asserts the shape it is
supposed to test, not merely that a file was written.

### What the positive control bought, stated plainly

Without PGM 4 the run is three identical readings and no way to separate *nothing
happened* from *nothing could have been seen* — and the first pass **did** report
exactly that, so this is not hypothetical. **Build the comparison whose answer you
already know into the run.**

### Still open, and not ours

`LOOPPOS` re-cycles at 0.4205 s while traversing 0.34 s — an ~80 ms overhead
against the 39.8–41.7 ms measured on the panel subject, both traversing four
non-zero stages. The `period = traversal + 41.7 ms` formula matches to a
millisecond *within* one envelope shape and does not transfer across shapes.
**That is a fact about the K2000's envelope engine, not about a conversion** —
this writer sets byte 0 to zero unconditionally, so no file it produces can
contain an active loop. k2kremote holds it as §68.

### MEASURED 2026-09-14: the double-null alone does NOT re-cycle

k2kremote, ROM program 199 built from the panel, `Loop: Off`, note held 4 s and
the capture running 3.5 s past note-off. Two subjects identical but for `Rel2`'s
time:

| subject | onsets | during hold | after note-off |
|---|---|---|---|
| `Rel1 0s/33%  Rel2 0s/0%  Rel3 0s/0%` | 1 | 1 | 0 |
| `Rel1 0s/33%  Rel2 0.04s/0%  Rel3 0s/0%` | 1 | 1 | 0 |

**The positive control is what makes this a result and not a null.** The same
detector, on the same envelope, on the same rig an hour earlier, counted **61
onsets** when `Loop` was `seg1F`. The apparatus demonstrably produces the
contradicting reading, so a re-cycle would have been seen.

**So the degenerate release shape is not sufficient on its own.** [§KRZDBLZERO](KRZDBLZERO)'s
symptom needs the loop flag — and every [§KRZDBLZERO](KRZDBLZERO) observation was made on
output from the OLD writer, which set byte 0 to `tb(attack)`, floored to 3,
which is `seg3F`. **The double-null and the loop flag were confounded in every
capture the rule was built from.** The fixed writer sets byte 0 to zero
unconditionally, so on current output the shape looks inert.

**What was NOT tested:** the double-null with a loop active, which cannot occur
in our output; and this is a panel-built ROM program rather than a converted
file off a card — the same difference k2kremote flags for §64/§65's
re-articulation, and the original [§KRZDBLZERO](KRZDBLZERO) subject was a converted program.

**The rule is kept anyway, and the reason is a measurement rather than caution.**
The padded stage is always one the envelope has already reached zero level in.
Swept across attack × decay × sustain × release: 615 bumps, 540 of them on
`Rel3`, and **zero preceded by a non-zero level.** The 20 ms extends silence.
A precaution that costs nothing audible is worth keeping while the question is
open on our own file output — but `KRZ_NULL_STAGE_SPACED` was shipped with
`content_lost: true` and that was wrong twice over: the source's 1 ms is lost at
quantisation regardless (the grid's finest step is 20 ms), and nothing audible
changes. Corrected to `false` the same day.

**What would settle it on our own output:** two banks from this writer differing
only in release, 1 ms and 50 ms, loaded from Gotek and held. That tests the
files we actually ship rather than a panel reconstruction of them.

### The bank that would settle it

One purpose-built KRZ, programs differing only in which stages are null, all
else identical, each held well past its own total:

| program | shape | separates |
|---|---|---|
| 1 | `Rel2`/`Rel3` both null | the baseline — must re-cycle |
| 2 | `Rel2` null, `Rel3` given 20 ms | is it the pair, or the last stage? |
| 3 | `Rel2` given 20 ms, `Rel3` null | which stage of the pair matters |
| 4 | `Dec1`/`Rel1` null, tail non-null | is it any pair, or only the tail? |
| 5 | `Rel2` level 1, time 0, `Rel3` null | does LEVEL alone break it? |
| 6 | `Rel2` level 0, time 20 ms, `Rel3` null | does TIME alone break it? |

5 and 6 also settle the currency question — the fix spends time (Jan, 2026-09-14)
because the level route rests on a guess about which field the firmware tests.
If 5 does not re-cycle, level is free and the 20 ms can be given back.

**These files deliberately produce the defect**, so they must never sit in a
conversion path; name them so nobody mistakes them for output. No card crossing
— the K2000R loads them like any bank, and it has been silent since 2026-09-11,
so this waits on the instrument rather than on anyone's time.

**Related and NOT the same thing:** k2kremote's post-note-off re-articulation
(complete, full-length, ~1.15 s after note-off, from the fixed writer) cannot be
an amp-envelope loop at all — the Musician's Guide is explicit that a note enters
its release section as soon as Note State goes off, regardless of loop type and
count. [§KRZDBLZERO](KRZDBLZERO) happens *under sustain*, where looping is exactly what the
engine is allowed to do. Keep them apart until something joins them.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
