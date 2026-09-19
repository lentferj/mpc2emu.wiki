# §ENV2RESULT — the filter envelope works, and is not enough (2026-08-22, MEASURED)


**Measured on hardware, against the build Jan actually heard.** TC1 (current
code) and TC8 (the previous build, copied verbatim off the card) captured in one
session on one rig, note 69, three takes each — so the comparison is free of the
cross-session confound that Q2 below still carries.

### The control passes, and it needed a better yardstick

Programs 3–9 are byte-identical to 23–29. Program 3 measured **+0.0 dB in every
band** against program 23, so identical bytes really do produce identical
measurements and the rig, the load and the pairing are all sound.

The first run reported the control as FAILED on a spectral `r` of 0.9871 against
a hard-coded 0.99 bar. **The bar was wrong, not the control.** These programs
vary far more between takes than a clean tone does — p0 and p1 sit at r
0.78–0.80 *take to take* — so the yardstick has to be each program's own
take-to-take spread. Judged that way every pair, including 0/1/2, sits inside
its own noise on `r`; the real evidence is the band table, not the correlation.

### The envelope moved the sound, in the right direction, in the right bands

New minus old, per band (dB):

    prg   0-200  200-1k   1k-4k   4k-8k  8k-20k
      0    -0.0    +3.1    +1.8    -0.4    -0.4
      1    -0.1    +5.9    +4.3    -1.1    -0.8
      2    +0.0    -0.0    +2.4    +2.3    +0.3
      3    -0.0    -0.0    +0.0    +0.0    +0.0   <- control

**The campaign's own `HF > 4 kHz` metric shows almost none of this** (−1.1,
−2.6, +1.6 dB). These are bass programs whose filter action lives between 200 Hz
and 4 kHz, so a metric that only looks above 4 kHz measures the wrong band. Any
future filter work here should report bands, not a single HF figure.

### But the gap to the E4XT is barely dented

Total absolute gap summed over the five bands, old → new:

    prg 0   88.7 -> 84.8   (+4.0 closed)
    prg 1   94.3 -> 86.0   (+8.3 closed)
    prg 2   69.1 -> 64.1   (+5.0 closed)
    prg 3    5.0 ->  5.0   (control, already matching)

Still **−35 dB at 1–4 kHz on prg 1** after the fix. The envelope is worth
having and it is not the answer.

### The cutoff mapping is NOT the cause — it is very good

    prg   source pos   E4XT Hz   FILFRQ   AKAI Hz   octaves off
      0        0.145       133       40       138        +0.05
      1        0.173       157       42       159        +0.02
      2        0.516      1169       69      1128        -0.05

Both machines put the filter within 0.05 octaves of each other. Whatever is
left is not where the filter sits.

### What is left: the envelope DEPTH scale has never been measured

`akai_filter_env_bytes()` converts the E4B amount to the AKAI depth byte as

    depth = amount * AKAI_ENV2_DEPTH_MAX      # 0..1 -> 0..50

a straight linear map, on the assumption that "full depth" means the same span
on both machines. **Nothing has ever measured what it means on either.** If the
E4B's amount 0.87 sweeps five octaves and the AKAI's depth 43 sweeps one and a
half, the AKAI stays dark exactly as measured — and the remaining 25–35 dB is
the right order for that kind of mismatch.

So the open question is specific and answerable: **how many octaves does AKAI
env2 depth N move the filter?** Sweep depth at a fixed base FILFRQ and a fixed
envelope, and track the corner. The E4B side needs the same treatment before the
two can be mapped onto each other rather than assumed equal.

Until then the depth conversion is a guess that happens to point the right way.

### s3ked identified the field, and it is NOT the one our law covers

They searched every single-byte keygroup field for the values we wrote and found
exactly one match: **`MODVFILT3`, offset 153** — *"amount of control of filter
frequency by assignable source 3"*. The full set of fields that differ between
the two builds:

    ATTAK2      off  20   new [40, 40, 40]   old [ 0,  0,  0]
    DECAY2      off  21   new [73, 71, 71]   old [50, 50, 50]
    SUSTN2      off  22   new [25, 15, 18]   old [99, 99, 99]
    RELSE2      off  23   new [69, 74, 72]   old [45, 45, 45]
    MODVFILT3   off 153   new [43, 41, 27]   old [ 0,  0,  0]

**The law we already have (§116) is for `MODVFILT1` — source 1, not source 3**,
and whether the matrix sources scale alike is on this project's own untested
list. So it must be measured for source 3 specifically rather than inherited.

### The shift is a PRODUCT, which our conversion does not account for

§116's law is

    octaves = 0.002075 * SUSTN2 * MODVFILT1

— the envelope's **sustain LEVEL multiplies the depth**. At what we wrote
(SUSTN2 25, depth 43) that is ≈ **2.2 octaves** at the sustain level, provisional
until source 3 is measured.

This matters beyond the constant. `akai_filter_env_bytes()` sets `SUSTN2` from
the source envelope's sustain and `depth` from the source amount, treating them
as independent — but on the AKAI they multiply, so a source with a low filter-
envelope sustain gets its sweep divided as well as lowered. Our three programs
sit at SUSTN2 25/15/18; at 15 that is nearly a sevenfold reduction against full.
**Whether the E4B behaves the same way decides whether our conversion is
structurally right with a wrong constant, or structurally wrong.** That question
has gone to eosed.

### Open: the difference reverses at note 79

s3ked captured notes 57 and 79 as well, which turned out not to be
confirmatory. Late-window centroid, new minus old (Hz):

    pair          n69          n57          n79
     0 vs 20   +97 (±2)    +128 (±1)   -218 (±1)
     1 vs 21   +43 (±1)     +72 (±1)   -156 (±0)
     2 vs 22  +100 (±1)     +23 (±1)   +252 (±1)
     3 vs 23    -0 (±0)      -0 (±1)     -0 (±1)   <- control

**The sign flips at note 79 on programs 0 and 1** — the new build is brighter at
57 and 69 and darker at 79, against a per-program spread of 0–2 Hz, with the
control flat at −0 across all three notes. So it is not the rig, and it is not
what "we added a filter envelope" predicts on its own. Candidates: key-follow
(`K_FREQ`) interacting with a corner that now moves, or the envelope pushing the
corner past the sample's own bandwidth at the higher pitch. Unchased.

Recorded because measuring one note would have missed it entirely.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
