# §AKAIFIL2MODES — every mode has a ladder, and there are two exponents (2026-09-09)


BP and both EQ arms measured (s3ked §202), completing the set. **Every mode now
decodes on its own measured points; no single-byte factor is applied anywhere.**

### Two exponents, not five — and the separation took three attempts to state

s3ked's ratios divide by a four-point exponential fit of mode 0, which is **not
the curve this project ships** (mode 0 has three regions and flattens below
byte 45). Refitting on a common range was right; **doing it on a range that was
not actually common was not**, and this section records the correction rather
than the first answer.

**All five modes, fitted over 45–80 at n = 4:**

```
   mode 0    0.06988   |  group B, spread 1.1 %
   EQboost   0.07068   |
   ------------------------------------------  gap 5.6 %
   EQcut     0.07371   |
   BP        0.07421   |  group A, spread 1.3 %
   HP        0.07469   |
```

**The two-group structure holds.** Between-group separation is several times
the within-group spread, and EQ **boost** sits with the **lowpass** while HP,
BP and EQ-cut sit together — which is why EQ-boost's factor against mode 0
looked constant (+4 %) while the others drifted 17–42 %. That is the same
grouping seen from another angle, not a separate fact.

**Three fits of the same five modes gave 5 : 1, 1.2 : 1 and 3.2 : 1, and the
data never changed once.** Only the ranges did:

| fit | what was compared | separation |
|---|---|---|
| s3ked's first | HP over 37–72 against BP/EQ over 30–80 | claimed as four separate laws |
| ours | HP over 45–**72** (n=3) against BP/EQ over 45–**80** (n=4) | 5 : 1 |
| genuinely common range | all five over 45–72 | 1.2 : 1 — establishes nothing |
| after measuring HP at byte 80 | all five over 45–80, n=4 | ~3–4 : 1 |

**We criticised the unequal-range comparison and then made it one turn later.**
HP had no byte-80 point, and byte 80 is exactly where BP and EQ-cut carry their
largest positive residuals — so including it for them and not for HP pushed the
groups apart. **The rule: a comparison between fitted parameters is a claim
about the fitting ranges until those are shown identical.**

s3ked settled it by capturing the missing point rather than arguing about it —
**60 seconds, against an exchange that had already cost more than that.** When a
range is one point short, measuring the point is usually cheaper than the
argument.

**And the separation "ratio" is itself definition-dependent**: gap over the
larger spread gives 4.2, other reasonable definitions give ~3.2. Neither is
wrong and neither is a measurement. **The underlying numbers — a 5.6 % gap
against 1.1 % and 1.3 % spreads — are what should be quoted**, which is the same
lesson as naming the quantity before comparing two figures, one level up.

### Mode 0 is the special case, and it is the denominator

**Its byte-37 corner sits +14.5 % above its own exponential. Every other mode is
within 2.5 % of its own** — BP +2.5, EQcut −0.6, EQbst +0.9, HP −0.5. Four modes
clean at the bottom, mode 0 alone bent.

So the flattening is **a lowpass property, not a property of the `FIL2FR`
control** — and expressing every other mode as a ratio to *measured* mode 0 puts
a bend in the denominator. That is most of why those ratios appeared to drift so
hard at the bottom, and it is why the factor framing had to go rather than be
refined.

### The EQ arms separate with the byte

Under resolution below byte 45, then **4.1 % at 64, 8.3 % at 72, 15.4 % at 80.**
One centre serves both arms low down and is wrong high up, so the arms get
separate tables. The 8 % measured at byte 74 sits on that rise — a single point
on a slope, read at the time as a constant.

### Two instrument errors, both at the bottom, both in the direction of the conclusion

Recorded because this project runs the same shapes:

- **A ~70 dB null in the reference at 11 kHz** captured the bandpass fit, which
  returned **11 kHz for every byte**. What caught it was not suspecting the rig
  but noticing that *a feature which does not move when the parameter moves is
  not the filter*. One such result reads plausible; six identical ones cannot.
- **Bin collapse at the low rungs.** 5.86 Hz bins make 55.7 Hz a ±11 % quantity,
  and all three modes reported *identical* ratios at bytes 30 and 37 — read as
  three modes agreeing, and it was one bin. Re-fitting at 1.46 Hz separated
  them and **cut BP's apparent drift from +29 % to +20 %.**

**Both ladders read their trend from the bottom rung, and both times the bottom
rung was where the instrument was weakest** — the §201 smoother at one end and
bin collapse at the other. And the coarse instrument exaggerated the drift *in
the direction of the conclusion being drawn*, which is the dangerous direction.

Our own tree was checked against both: `hw_measure.py` already smooths at 1/6
octave in log frequency, and its corner search takes a reference band rather
than an unconstrained extremum, so neither shape applies. **Checked rather than
assumed** — the point of recording a peer's instrument failure is to test your
own against it, not to sympathise.

### Not measured

Rungs 88 and 94 for BP and EQ need `FLATCOMB`, so a volume load. The four laws
are well determined over 30–80 and the top two rungs are not expected to change
them — but *expected* is doing work in that sentence, and mode 0's own top
turned out to steepen between 88 and 94.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
