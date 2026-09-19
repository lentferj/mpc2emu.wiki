# §AKAILOOPSEM — our loop convention is the reverse of the factory one (2026-08-18, ESTABLISHED; NOT the cause of the silence)


Offsets validated against a file where every value is known (`0x1a` SLNGTH,
`0x22` play end, `0x26` LOOPAT1, `0x2c` LLNGTH1) — not another offset error.
Across **16493 factory S3000 samples with a real loop**:

```
LLNGTH <= LOOPAT                    98.6%
LOOPAT + LLNGTH <= SLNGTH           11.2%     <- what OUR writer assumes
```

Under our reading — `LOOPAT` is where the loop begins and `LLNGTH` is how long it
runs — **89% of all factory loops would run off the end of their own sample.**
Under the reading that `LOOPAT` is the point *at which it loops* and `LLNGTH`
measures backwards from there, 98.6% are consistent. The name is suggestive too:
"loop at" reads as a point, not a start.

### RESOLVED, and the first framing above was too crude

**The backwards-semantics hypothesis is REFUTED by a positive control that was on
disk the whole time.** Every loop that demonstrably played its own period on
hardware — `SDZERO`'s and `PARTLOOP`'s, measured at 4.000 / 5.000 / 7.001 s and
corr 0.97+ — carries:

```
LOOPAT 0,  LLNGTH 176400,  SLNGTH 352800
   LLNGTH <= LOOPAT          False
   LOOPAT + LLNGTH <= SLNGTH True     <- our model, and it WORKS
```

s3ked's point that the experiment had **no positive control** was exactly right,
and supplying one needed no hardware at all: a loop known to work was sitting in
an image on this disk.

**What the corpus actually shows is a different convention, not a wrong one:**

```
LOOPAT within 1% of SLNGTH   82.9%
LOOPAT 90-99% of SLNGTH       9.6%
LOOPAT 50-90%                 5.6%
LOOPAT below half             1.9%
```

**In factory material `LOOPAT` sits at the END of the sample and `LLNGTH` runs
back from it** — the loop is the sample's tail, which is what a sustain loop is.
We write `LOOPAT 0` with the length running forward. Both evidently play (ours
do, away from the pool base), but they are opposite conventions, and ours is
shared by roughly 1% of factory samples.

`SLNGTH` at `0x1a` was validated against **18293 factory samples, 100% matching
`(filesize - 192) / 2`**, so none of this rests on an unchecked offset.

### What this does and does not explain

**It does NOT explain the silence.** Our loops work at non-base positions with
this exact convention, so the convention alone is not the fault. Recorded as a
compatibility finding, not a cause — and the temptation to make it the cause is
precisely what eight withdrawn rules today should inoculate against.

**It is still worth acting on eventually**: writing loops the way 92% of factory
material does is more likely to be right in cases we have not tested, and it
costs nothing but arithmetic. Not tonight, and not without a hardware test.

### Deliberately NOT acted on, and the reason matters

Eight claims were stated and withdrawn on 2026-08-18. This one has the same shape
as the last three that died: a clean corpus number, an obvious mechanism, and no
test. It is also **not sufficient on its own** — `SDZERO`'s loops carried
`LOOPAT 0` and played their own periods to three decimals at non-base positions,
which a straightforwardly backwards loop record would not do.

**Two probes would separate it from the pool-base story, neither needing a disc:**
the same `loop_start` sweep on a sample that is *not* at the pool base, and one
probe with `LLNGTH` set smaller than `LOOPAT` so the loop-END reading is actually
satisfiable. Both are SysEx writes on a resident sample.

### A correction to the sweep that produced this

The `loop_start = 132300` capture was read as "SUSTAINS" from its 7.95 s in a 9 s
recording. Measured directly: active region **8.00 s — the whole sample — and no
autocorrelation peak above 0.35 anywhere between 0.2 s and 9 s.**

```
loop_start      0 / 1 / 64 / 512   active 0.05-0.06 s
loop_start   4410                  active 0.15 s
loop_start  22050 (0.500 s)        active 0.56 s   no period
loop_start  44100 (1.000 s)        active 1.03 s   no period
loop_start 132300 (3.000 s)        active 8.00 s   no period
```

**In none of the eight probes did the sample ever loop.** Duration tracks
`loop_start` and then the whole sample plays once, but nothing repeats anywhere.

That is the same failure as reading "it made a noise" for "it played correctly",
one level up: *it played for a long time* is not *it sustained*. Only a period
measurement separates them — and the tooling for that was built this evening and
not pointed at this capture.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
