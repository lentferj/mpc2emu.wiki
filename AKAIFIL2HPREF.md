# §AKAIFIL2HPREF — the whole highpass column moved, and the grouping is now unresolved (2026-09-09)


**Every HP figure in [§AKAIFIL2MODES](AKAIFIL2MODES) is superseded.** The column read
34.2 / 63.0 / 250.6 / 467.4; it is now **36.1 / 64.9 / 247.8 / 448.4 / 794.8.**

### The reference slid with the thing being measured

The first HP ladder normalised each rung against **its own passband plateau**.
Measured afterwards, the highpass has a **+1.1 dB passband bump sitting at
~3.8× its corner, which scales with the corner** at every rung:

```
  byte 37  corner  36.1 Hz   bump at   145 Hz  = 4.0x
  byte 45  corner  64.9       bump at   227     = 3.5x
  byte 64  corner 247.8       bump at   921     = 3.7x
  byte 72  corner 448.4       bump at  1720     = 3.8x
  byte 80  corner 794.8       bump at  3303     = 4.2x
```

So at low rungs the plateau band sat **above** the bump and read the settled
−6.02 dB insertion loss; at byte 80 it sat **on** the bump and read −5.34. **The
reference moved with the curve** — which is the failure this project's own ENV2
procedure names in bold, reached from the opposite side.

Refitted against one fixed reference (−6.02 dB, independently confirmed at the
settled low rungs), HP's exponent goes **0.07469 → 0.07161**.

### That dissolves the two-group structure rather than adjusting it

```
   mode 0    0.06988
   EQboost   0.07068
   HP        0.07161     <- was 0.07469
   EQcut     0.07371
   BP        0.07421
```

**HP now sits between the groups** — 1.3 % above EQ-boost, 2.8 % below EQ-cut,
both comparable to the within-group spreads. **A two-group split is no longer
supported by these five numbers and is recorded as unresolved.**

s3ked's original pairing (BP with EQ-cut, HP separate) is closer to this than
ours was — and they declined to claim it back, on the grounds that it had been
right off a range mismatch and **being accidentally right is not a result.**

**Four statements of the same structure in one evening — 5:1, 1.2:1, 3.2:1,
then none — and the underlying captures changed once.** Everything else was
fitting range and reference choice.

### The question it raised about mode 0, answered

s3ked asked the right follow-up: **if the lowpass has an analogous bump and its
law was fitted against a per-curve reference, then mode 0's bottom-end bend is
partly the same artefact — and mode 0 is the denominator under every ratio.**

**Checked: it is not exposed.** The mode-0 ladder was referenced against **the
same program bypassed** — a separate capture with the filter out of circuit —
not against a band inside its own response. A feature within the filter's own
curve cannot move an external reference, and the bend is a per-rung deviation
that a constant reference offset could not produce.

So mode 0's +14.5 % bottom-end flattening survives the challenge. A test now
pins that provenance, because **the argument depends entirely on it**: if the
"bypassed" note were ever lost from the table, the evidence that its bend is
real would go with it while the number stayed.

BP and both EQ arms are unaffected — their features are extrema of the ratio
curve, so no passband normalisation enters them. **Only the mode that used a
plateau moved.**


### The working rule this produced

s3ked's formulation, adopted here: **whoever holds the raw captures owes the
other a re-derivation whenever a number crosses, not just the number.**

The reason is stronger than "be thorough". **Five clean numbers in a table are
not merely silent about their reference — they look *more* trustworthy for being
clean.** Nothing in 36.1 / 64.9 / 247.8 / 448.4 / 794.8 hints that 895.5 was
ever in the running for the last one. A sliding reference is visible only where
the captures are, and only if somebody deliberately re-derives a figure they
already have.

**This one was caught for an incidental reason:** a measured value was asked
for instead of a fitted one, which sent the holder back to the raw data. That is
not a process, it is luck, and the rule above is what luck should be replaced
with.

**And it is the same shape as a fitted number sitting in a measurements table.**
The value and the evidence that the value means anything live in different
places, and only one of them travels. Lose the docstring and the figure remains,
quietly no longer supported — which is why `AKAI_FIL2FR_MEASURED`'s "bypassed"
provenance now has a test on it rather than a comment.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
