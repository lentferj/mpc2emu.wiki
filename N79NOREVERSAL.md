# §N79NOREVERSAL — the note-79 sign reversal does not reproduce (2026-08-22)


[§ENV2RESULT](ENV2RESULT) recorded, from s3ked's late-window centroid figures, that the
new-versus-old difference **reverses sign at note 79** on programs 0 and 1:

    pair          n69          n57          n79
     0 vs 20   +97 (±2)    +128 (±1)   -218 (±1)
     1 vs 21   +43 (±1)     +72 (±1)   -156 (±0)

**Re-measured here as a contour, it does not reverse. It grows.** Signed centroid
difference (new − old), median of three takes, in 0.5 s blocks across the note:

    prg  note   0.0s   0.5s   1.0s   1.5s   2.0s   2.5s
      0    57     +5    +15    +19     +6    +19    +28
      0    69    +18    +34    +72    +82    +87    +81
      0    79     +6   +118   +144   +145   +151   +131
      1    57    +23    +32    +41    +41    +42    +42
      1    69    +44   +104   +102   +102   +103   +104
      1    79    +66   +127   +126   +127   +127   +126

**Positive everywhere** — the new build is brighter than the old at every note
and every point in the note, and the effect **increases with pitch** rather than
inverting.

The control is exact at all three notes: programs 3 and 23 are byte-identical and
their contours differ by **0.1 / 0.0 / 0.1 Hz**. So the rig is sound and the
comparison is correctly paired.

### RESOLVED — it was the noise floor, and s3ked found it (2026-08-22)

They checked their own bounds rather than leave the disagreement standing. Late
window was **1.0–3.0 s** with the note on 0.0–3.0 s, so it never reached the
release — the window candidate is out. The band was **40 Hz – 16 kHz**, and that
is the cause.

Every 0.5 s block *inside* their own window gives the pair as **+3 Hz**; only the
whole-window figure reverses:

    block          p0 cent    p20 cent
    1.0-1.5 s          578         575
    1.5-2.0 s          577         574
    2.0-2.5 s          577         575
    2.5-3.0 s          578         575
    WHOLE              627         846      diff -219

Per-block energies are flat, so it is not time-weighting. **`p20` is 12 dB
quieter**, so across 8–16 kHz it sits at the noise floor while `p0` still has
signal — and the floor drags the quieter program's centroid up by 271 Hz against
the louder one's 49. Narrowing the band removes it and takes the sign with it:

    band              whole-window    0.5 s blocks
    40 Hz - 16 kHz            -219              +3
    40 Hz - 8 kHz             +143            +203
    40 Hz - 4 kHz             +234            +252
    40 Hz - 2 kHz             +238            +243

So the contour figures stand, the reversal is withdrawn, and the note-69 and
note-57 numbers from the same analysis (+97, +43) are contaminated in the same
direction by the same mechanism.

### The rule, which this project had and did not apply

**A spectral statistic over a band holding nothing measures the noise — and how
much noise it measures depends on the program's LEVEL. So it manufactures
differences between programs that differ only in loudness.**

Two instances the same day, from opposite sides:

* **[§ENV2RESULT](ENV2RESULT) (ours):** band-energy *ratios* between two near-empty bands, read
  as a −35 dB filter deficit that was not there.
* **[§N79NOREVERSAL](N79NOREVERSAL) (theirs):** a *centroid* over a band that was empty for one
  program and not the other, read as a sign reversal that was not there.

s3ked's own note is the sharp one: §139 already gates every harmonic against an
absolute floor, and §146 already excludes settings whose transfer function is too
shallow to resolve. **The discipline existed and was applied to the filter work,
then not to the statistic computed over it.**

`tests/re_banks/compare_akai_ab.py` now band-limits to 8 kHz and zeroes bins more
than 60 dB below the spectrum's own peak. **That is a guard rail, not a cure**,
and the measured limits are worth stating rather than implying it is solved — a
single 539 Hz component plus a flat floor:

    floor/peak    raw centroid    gated
        1e-9            539 Hz    539 Hz
        1e-5            749 Hz    564 Hz
        1e-4           2321 Hz    778 Hz
        1e-3           7585 Hz   2013 Hz

A floor 30 dB down still drags the gated centroid to 2 kHz, because it is far
above a 60 dB gate. Tightening the gate to catch it would start discarding real
signal.

**What actually worked was not a better centroid but a different statistic**: the
contour in short blocks. s3ked's own 0.5 s blocks gave +3 Hz where their
whole-window figure gave −219, before any gating. **A centroid is inherently
level-sensitive whenever the floor is a material fraction of the band; measuring
in blocks and comparing shapes is not.**

### Superseded: what this section originally said

Two measurements of the same captures disagree in **sign**. One of them is
wrong and this note does not establish which. The candidates:

* **a different window.** "Late-window centroid" was not defined to me in
  frames; if it reaches past the note's decay into the release or the noise
  floor, the two builds' tails could well order differently from their bodies.
* **a centroid over the whole spectrum versus a contour of it.** Once a note has
  decayed, a whole-spectrum centroid is dominated by whatever noise remains, and
  the two builds do not decay identically.

**It is not the sign reversal that needs explaining — it is the discrepancy
between two analyses of one capture set.** Recorded that way rather than as a
resolved item, because the earlier framing had it as a physical property of the
machine, and it is not established that there is anything physical here at all.

That is the day's fourth "discrepancy" to dissolve on re-measurement, after the
2.58× (a mislabelled axis), the −20.6 dB HF deficit (a band holding nothing), and
the P/K/S question (already answered). **The prior for "surprising difference"
should be bookkeeping, not physics.**

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
