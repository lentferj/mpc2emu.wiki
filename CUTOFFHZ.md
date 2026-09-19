# §CUTOFFHZ — `filter_cutoff` now carries hertz, and the corpus says how much that was costing (2026-08-25)


**The third and last of the family.** Three defects this week had the same
shape: *a physical quantity stored in one machine's parameter scale*. The
release span was fixed 2026-08-24 ([§AKAIRELSPAN](AKAIRELSPAN)), `filter_keytrack` in EOS cord
units on 2026-08-25, and this is the third. Each cost roughly a third of the
corpus, and each was invisible to every test we had because both sides of every
round trip agreed on the wrong unit.

`VoiceLayer.filter_cutoff` was a **position on the E-MU's 57 Hz – 20 kHz
exponential**. That scale is not a superset of the others:

| machine | reaches down to | what the model could hold |
|---|---|---|
| E-MU E4XT | ~133 Hz (byte 0 → position 0.1446) | fits |
| Kurzweil K2000 | 16 Hz (byte −48) | **clamped to 57 Hz** |
| AKAI S3000XL | ~7 Hz (FILFRQ 0, measured by s3ked 2026-08-24) | **clamped to 57 Hz** |

So the model's floor sat *above* two of the three machines' real range, and
everything below it collapsed onto one value. On the AKAI that is **every
FILFRQ below 28 — 29.4% of the corpus** — arriving back as 28. The full sweep
of the sound libraries showed `filter_freq` changing on 0.6%–26.0% of zones per
disc, examples `21 -> 28`, `22 -> 28`, `23 -> 28`, `24 -> 28`.

### The fix

Store the frequency; convert at the point of use. Same move `filter_keytrack`
made the same morning, and bigger, because cutoff is set by every parser and
consumed by every writer.

- **Six parsers stopped converting Hz away.** `sf2`, `eiii`, `sfz`, `krz`,
  `exs24`, `akai` all knew their source's cutoff in hertz and were calling
  `hz_to_e4b_cutoff` to throw the precision at the E-MU scale. They now assign
  the frequency.
- **`e4b_parser` converts once, on the way in** — its byte is genuinely an
  E-MU position, so it goes `byte -> position -> Hz` at the read and no
  consumer converts back. Missing this one is what made the E4B corpus read
  100% `filter_cutoff` mismatch on the first pass: the writer had moved to Hz
  and the reader had not.
- **Four normalised-knob sources became explicit.** `pgm`, `gig`, `talsmpl`
  and the MPC 2.x `xpm` path have only a 0–1 knob and no measurement. They now
  call `nominal_knob_to_hz`, which is the E-MU curve *named as an assumption*
  rather than a silent pass-through into a field that meant something else.
  See the re-scoped "Normalised-knob cutoff sources" row in `TODO.md`.
- **The AKAI writer searches in log Hz.** `_filfrq_positions()` became
  `_filfrq_hz_table()` and `_nearest_filfrq(hz)` compares log-frequency
  distance. Searching in position space had a second effect: it compressed the
  dark end so hard that neighbouring bytes were indistinguishable.
- **The KRZ writer's velocity fold moved into octaves.** The velocity term is a
  *fraction of the 0–1 scale*, so it could not simply be added to a frequency —
  but that scale is logarithmic, so the fraction **is** a number of octaves:
  `E4B_CUTOFF_RANGE_OCT` (8.455) of them. Multiplying it out lets the sum
  happen in Hz. Identical arithmetic to the old fold inside the E-MU range, and
  unlike the old one it does not clamp a dark source up to 57 Hz before adding.
- **Saturation stopped colliding.** A saturated AKAI FILFRQ now returns
  `E4B_CUTOFF_MAX_HZ` instead of FILFRQ 95's own corner, and `_nearest_filfrq`
  uses `>` rather than `>=` at `AKAI_FILTER_OPEN_HZ`.

### Measured, on the same sweep that found it

| corpus | before | after |
|---|---|---|
| AKAI, 2292 programs / 10153 zones | `filter_freq` **16.1%** | **1.7%** |
| E4B, 58 banks / 26644 zones | `filter_cutoff` **100%** | **0.1%** |
| KRZ, 32 banks / 3186 zones | `filter_cutoff` **61.3%** | **49.3%** → see [§KRZVELFOLD](KRZVELFOLD) |

507 tests pass. Seven test fixtures had to move from positions to hertz, and
several of those had been **passing for the wrong reason**: with 0.0 and 0.5
both clamping to the bottom of the scale, two cases that were meant to be
distinct were the same test written twice.

### What is left, and why it is not fixable here

**The 94/95 collision.** The remaining 1.7% on the AKAI side is dominated by
`95 -> 94`. FILFRQ 95 has no measurement of its own and inherits 94's corner, so
the search cannot tell them apart. Irreducible until s3ked measures byte 95 —
this is a measurement gap, not a conversion error, and fitting a curve through
it would be inventing the data point.

**The KRZ residual** is a different defect entirely; [§KRZVELFOLD](KRZVELFOLD).

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
