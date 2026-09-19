# §AKAIRELTEST — the release test, and the artefact that was my own disc (2026-08-18, PASSED)


A bank converted by `convert.py` from an SFZ source — deliberately not a bench
generator — written to a volume, bulk-loaded from the front panel the way a user
would, and played.

```
key 60  RELLOOPA  8 s sample, loop [1.00, 3.00]  period 2.000 s   at the POOL BASE
key 61  RELLOOPB  8 s sample, loop [1.00, 6.00]  period 5.000 s
key 62  RELLOOPC  9 s sample, loop [1.00, 8.00]  period 7.000 s
```

**All three loop correctly, including key 60 at the pool base — the case that was
silent before the `LOOPAT` correction.** No clicks, no silence, no drift over
15 s. That is the release gate.

### The one artefact, and it was the test disc

Jan heard a level change on key 60 only. Measured from the captures:

```
rel_60   -16.5 dB for 2.0 s, then -19.55 dB flat for 13 s   (step -3.1 dB)
rel_61   -19.5 dB flat throughout
```

Cause:

```
keygroup 0  keys 60-60
    zone1: RELLOOPA   vel 0-127
    zone2: RELSHOT    vel 0-127      <- both fire on key 60
```

The SFZ gave `RELSHOT` `key=60`, colliding with `RELLOOPA`. The converter
faithfully produced two full-velocity zones and the machine correctly **layers**
them. Two equal incoherent noise sources sum to **+3.01 dB**, and `RELSHOT` is
**2.00 s** long — so the step's magnitude and its timing are both predicted
exactly. Neither the converter nor the sampler did anything wrong.

### Two wrong hypotheses, and where the answer actually was

* s3ked's: the source's first 1.25 s is louder. Refuted — regenerating
  `RELLOOPA` gives **+0.01 dB** across that boundary.
* mine: a loop-seam artefact, since `RELLOOPA` wraps most often. Refuted by the
  envelope: the step happens **once** and never recurs at 2 s multiples.

**The answer was in the disc's own keygroup table, checkable offline in one
command** — the fourth time in a day that the evidence was already held. And it
was missed once more for the same reason as the afternoon's PARTLOOP confusion: I
read **zone 1** of each keygroup and stopped. Zones 2–4 existed, and zone 2 was
the answer. A partial read of a structure is not a read of it.

### CONFIRMED BY REMOVAL, not by fit

Zone 2 was silenced on the **resident** program (velocity 0-127 -> 1-0, the
machine's own idiom for an unused zone, read back before playing):

```
key 60 held 10 s:  first 1.5 s -19.40 dBFS,  after 2.5 s -19.48 dBFS
                   step +0.08 dB   (was -3.1 dB with zone 2 live)
                   sd 0.089 dB, and Jan confirms by ear: "it's gone"
```

Prediction was "flat at about −19.55, no step at 2.0 s, matching key 61". All
three held, and the step is not merely smaller but **at the noise floor of the
measurement**.

**Three explanations were offered for one 3 dB step and two of them fitted the
data when proposed.** The seam theory and the source-is-louder theory were both
consistent with everything known at the time; the layering theory won because it
predicted that *removing a specific zone would remove the step*, and because
somebody insisted on performing that removal instead of admiring the fit. Jan
asked for it to be confirmed rather than explained — the second time that day the
step from "this accounts for it" to "this predicts something I can switch off"
came from outside the two sessions doing the work.

### And the conventions checked against the corpus, which corrected this row

```
lowest PRGNUM per factory volume:  0 in 2366 of 2408 volumes   (98.3%)
PMCHAN 255 (OMNI):                 3 of 11410 programs         ( 0.03%)
```

**PRGNUM 0 is normal**, so the boot-program stack noted below is ordinary AKAI
behaviour rather than our deviation — that half of the concern is withdrawn.
**OMNI is not normal**: we wrote it on 100% of programs and factory material
essentially never does.

**Tested before changing, and it is not broken.** A 21-program converted volume
(`VF NEW`) was bulk-loaded and program change still selected correctly —
unrelated programs correlating at 0.002, PRGNUM 3 sitting 4 dB below 0 and 1,
and "as loaded" measuring the same level as a single selection rather than the
~+13 dB that 21 simultaneous programs would give. So nothing stacks and
selection works.

**Changed anyway, for a reason the single-channel test cannot show:** omni means
every program answers every part, so a converted volume in a MULTI puts every
program on every part, and nothing in a program list looks wrong. The default is
now `PMCHAN 0`:

```
factory volumes with 2+ programs, all on channel 0   1545
the same using 2 or more different channels           ~35
factory programs using OMNI            3 of 11410   0.03%
```

And the machine agrees with the corpus: `test_only_two_bytes_differ_from_the_real_machine`
had recorded for months that *"we write 0xff (MIDI omni); the machine holds 0"* —
the disagreement was written down and nobody asked which side was right. It is
now one byte, not two.

### Carried forward as the top open AKAI item

`TEST PROGRAM` survives every CLR and sits on **PRGNUM 0**; our converter also
writes **PRGNUM 0 with PMCHAN 255 (OMNI)**. They stack. s3ked moved the boot
program to 100 before capturing — and said so, which is the only reason this
capture is interpretable — but **a user loading a converted volume gets that
stack with whatever their boot program is.** That is ours, not the machine's.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
