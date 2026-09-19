# §KRZLEVELCURVE — the K2000 envelope LEVEL field is dB-linear, not linear amplitude percent (2026-08-31)


**The root cause of Jan's "the sustain on the original seems louder and more prominent."** Found at the end of a long chain that discarded three wrong answers first (see [§KRZDECAYRATE](KRZDECAYRATE) for the refuted one, and the re-scoping of the "sustain does not hold" row in TODO.md for two findings that turned out to have been measured on the wrong layer entirely).

**`_lvl_byte` treats the field as a signed linear-amplitude percent** — `round(pct)`, where `pct = env.sustain * 100`. It is not. Measured on a purpose-built RAM-only rig (k2kremote: ROM program 199 edit buffer, never saved; KeyMap 151 Sawtooth so there is no sample contour underneath; Algorithm 1, filter NONE, no LFO, AMPENV User; Att1/2/3 all 0 s at 100 %; Dec1 time 0.50 s; note 48 vel 100, held 2.5 s; only Dec1's level swept; every value referenced to the 100 % capture's own plateau, so no absolute reference enters):

| Dec1 % | measured dB vs 100 % | effective amplitude | linear-% would be |
|---|---|---|---|
| 100 | 0.00 | 1.000 | 1.000 |
| 71 | −9.71 | 0.327 | 0.710 |
| 50 | −18.07 | 0.125 | 0.500 |
| 35 | −24.06 | 0.0626 | 0.350 |
| 25 | −28.02 | 0.0397 | 0.250 |
| 18 | −31.93 | 0.0253 | 0.180 |
| 12 | −37.47 | 0.0134 | 0.120 |
| 6 | ≤ −43.79 | — | 0.060 |
| 3 | ≤ −45.89 | — | 0.030 |

The 6 % and 3 % rows are **floor-limited** (2.9 dB and 0.2 dB above the measured noise floor) and are lower bounds, not measurements — flagged as such by k2kremote rather than reported as values.

**Over 25–71 % the field is dB-linear at 0.398 dB per displayed-% unit, and the fit is essentially exact** (errors 0.00/0.00/0.02/0.00 dB at 71/50/35/25). It then **breaks at both ends**: +1.83 dB at 100 %, +1.12 dB at 18 %, +4.28 dB at 12 %, with the step size climbing from 0.398 to 0.559 to 0.923 dB/unit as the level falls. So it is dB-linear through its usable middle and a curve at the extremes — not one law. A power-law fit drifts (exponent ~2.6 at the top to ~1.7 at the bottom) and was correctly not asserted.

**The third instance of one pattern in this writer.** [§KRZENVDEPTH2](KRZENVDEPTH2) (filter-envelope depth) and [§KRZLFOPITCH](KRZLFOPITCH) (LFO→pitch depth) were both a plausible linear mapping onto a field that is actually a curve; both were found the same way and both were fixed by storing the **measured curve as a table and interpolating** (`KRZ_DEPTH_CENTS`, built from a byte-by-byte hardware walk). The level field is the same mistake and wants the same fix. **Note the symmetry that makes it embarrassing:** the AKAI's own `SUSTN1` is *also* dB-linear, at 0.60676 dB/unit, and that has been measured and wired in `_AK_SUSTAIN_DB_PER_UNIT` since August. Both machines store sustain in dB; only the K2000 side was read as linear amplitude.

**Consequence for the reference preset.** The AKAI's sustain is −29.73 dB. Under the mid-range fit that needs Dec1 ≈ **20.7 %**. The converter writes **3 %**, which the fit puts at −36.8 dB and the floor-limited measurement bounds at ≤ −44 dB. So the written sustain is somewhere between **7 and 15 dB too quiet** — at the reference preset's actual value it lands at or below the rig noise floor and is simply inaudible, which is precisely the complaint.

**The envelope TIME grid is fully confirmed (2026-08-31), which retires [§KRZLONGENVGRID](KRZLONGENVGRID).** Displayed step size click-mapped end to end: 0.020 s/click from 0.020-2.000, 0.040 from 2.000-5.000, 0.100 from 5.000-10.000, 0.500 above 10 -- every step exact, matching `KRZ_ENV_TIME_GRID` in full. Displayed-vs-actual in the long band lands within 0.3% (mean ratio 0.9995, sd 0.0027 at 6/8/10 s). k2kremote reclassified their own earlier 3% short-band figure as a measurement systematic rather than a device offset -- extrapolating a dB-linear fit into the rounded bottom of a 160 ms decay overshoots proportionally more -- and said so unprompted. `r2 = 0.995` at every long setting, so the dB-linear segment law holds across the full 0.16-10 s range.

**A retracted shape claim, and it flipped a diagnosis.** k2kremote first reported the decay as "steepest early, shallowing toward the plateau -- straight in AMPLITUDE, not dB," inferred from a coarse eyeball of the slope, and it was carried into the choke analysis. **Re-measured properly it is decisively dB-LINEAR:** the amplitude falls by a constant ratio per unit time (0.63/0.59/0.59/0.58/0.59 per 0.42 s) and a dB-vs-time fit across 13 points gives **r2 = 0.986 against 0.69 for an amplitude-linear fit.** s3ked's original suspicion was right and the intermediate correction was wrong. This matters because s3ked had explicitly flagged the segment law as load-bearing -- "'we linger' versus 'we lack attack' are opposite conclusions and the segment law is what picks between them" -- so the choke diagnosis reverts to *we lack attack*, s3ked's first reading.

**Two things confirmed in passing, both worth keeping.** The decay reached its plateau in exactly the programmed 0.50 s (flat from ~0.9 s after a 0.4 s note-on) — an independent re-confirmation of the timing result that killed [§KRZDECAYRATE](KRZDECAYRATE). And the plateaus are genuinely flat (seven readings across 0.9–2.8 s within 0.5 dB at 50 %), so these are steady-state levels rather than points on a still-moving curve.

**IMPLEMENTED 2026-08-31 from the full 25-point sweep.** `KRZ_LEVEL_PCT_DB` in `models/common.py` carries the measured points verbatim with `krz_level_pct_to_db` / `krz_db_to_level_pct` interpolating between them — the same measured-table-plus-interpolation shape `KRZ_DEPTH_CENTS` already uses. `krz_writer._fill_env` converts the model's linear-amplitude `sustain` through the table (via `krz_db_to_level_pct`) instead of multiplying by 100, and a new `_lvl_byte_amp` exists for any future caller holding an amplitude rather than a display value. `krz_parser._decode_env` mirrors it: the ratio of two displayed percents is not an amplitude ratio, so both levels go through the curve and the amplitudes are divided — that error read every K2000 program's sustain far too HIGH and affected every K2000 source this project reads, not only its own output. **the reference preset's pad sustain now writes 21 %, which the table puts at −29.84 dB against the AKAI's own −29.73 dB: 0.11 dB.** Suite green at 543; the tests were confirmed to fail when the table is swapped for a naive linear-dB law, so they pin the curve's shape and not merely reader/writer agreement.

**The full measured sweep (25 points), superseding the 9-point table above.** Stitched from two gain settings tied on a 7-point overlap (50/45/40/35/25/18/12) where both arms are demonstrably linear: offset 29.925 dB, sd 0.211 dB. Low-gain arm (F4 AMP Adjust 6 dB) supplies 100–25 %, high-gain (36 dB) supplies 30–1 %.

| % | dB | % | dB | % | dB |
|---|---|---|---|---|---|
| 100 | 0.00 | 50 | −18.07 | 18 | −31.95 |
| 95 | −1.68 | 45 | −20.07 | 12 | −37.96 |
| 90 | −3.34 | 40 | −22.08 | 9 | −41.98 |
| 85 | −5.03 | 35 | −24.07 | 6 | −47.99 |
| 80 | −6.70 | 30 | −25.92 | 4 | −59.92 |
| 75 | −8.37 | 25 | −28.03 | 3 | −69.01 |
| 71 | −9.71 | 22 | −29.13 | | |

**Shape: two dB-linear segments and then a collapse** — 0.331–0.337 dB/unit above 75 % (a distinct slope, *not* the mid-range figure), 0.366–0.423 from 71 down to 25 %, then accelerating hard: 0.70 at 22 %, 1.00 at 18 %, 1.34 at 12 %, 2.01 at 9 %, 5.96 at 6 %, 9.09 at 4 %. No single law fits.

**A hardware finding that came free with the method, worth keeping on its own:** the +30 dB pass saturates the K2000's own amp stage at the top — at F4 AMP Adjust 36 dB, 100 % against 50 % differed by 3.7 dB instead of 18, with a capture peak of only 0.108. **F4 AMP Adjust saturates well before its 48 dB maximum on a full-level signal.** That is why the high-gain arm contributes only 30 % and below.

**Honest holes, preserved rather than smoothed:** 3 % carries about ±1 dB (9.7 dB above floor). 2 % and 1 % were floor-limited lower bounds and *visibly non-monotonic in slope* — the giveaway that they are noise — and are **excluded from the table entirely** rather than recorded as values. Below 3 % the table extrapolates and says so; 0 % is special-cased to true silence rather than the extrapolated tail.

**One table, not several — the ATTACK stages measured (k2kremote, 2026-08-31).** Same sawtooth rig, with Dec1 set to ramp UP to 100 % over 3.80 s so that the level just after note-on is whatever the attack stages ended at. Att1/2/3 all at 50 % measured **−16.76 dB** raw against all three at 100 %. Correcting for the Dec1 ramp already rising inside the measurement window (a computable bias, checked across four progressively tighter windows: −17.90 / −17.59 / −17.93 / −16.87 dB) puts it at **−17.6 to −17.9 dB against Dec1's own −18.07 dB** — agreement within a few tenths, with linear amplitude (−6.02 dB) excluded by about 12 dB. So `KRZ_LEVEL_PCT_DB` governs the attack stages too and one table is correct for all seven.

**The RELEASE stage levels are now MEASURED too, and share the curve (2026-08-31).** Flagged as inference when the attack test was run, then tested rather than left standing — at s3ked's urging, on the grounds that "a plausible inference from a code comment, load-bearing for a shipped value, never measured" is precisely the shape that had already reversed twice that night. **Rel 50 % measures −18.06 dB against Rel 100 %, where the Dec1/attack curve predicts −18.07 dB and linear amplitude predicts −6.02 dB** — 0.01 dB from prediction, 12 dB from the alternative. One table covers all seven stage levels, without hedging.

The capture needed a different shape from the attack test, since the release only runs at note-off: Dec1 set to 0 s at 100 % so the level sits at full through the hold, then **both Rel1 (1.00 s) and Rel2 (5.00 s) targeted at the same level X**, so once Rel1 lands the level holds flat at X for five seconds and there is a real plateau to measure instead of a moving target. Plateau read as RMS over 2.0–4.5 s after note-off. Positive control asserted on both captures (57 dB above floor; the quieter plateau still 30.7 dB above floor).

**A navigation artefact worth recording, since it caused two off-by-one slips earlier that evening** (one of which briefly wheeled a release time to 60 s on the scratch buffer): the AMPENV cursor ring, re-verified rather than counted from memory, is 16 positions from the Loop anchor — `0 Loop, 1 Inf, 2 Att1t, 3 Att1%, 4 Att2t, 5 Att2%, 6 Att3t, 7 Att3%, 8 Dec1t, 9 Dec1%, 10 Rel1t, 11 Rel1%, 12 Rel2t, 13 Rel2%, 14 Rel3t, 15 Rel3 (User/Natural toggle)`. Position 15 is the envelope-shape toggle, **not** a Rel3 percentage — consistent with what this project already recorded elsewhere. Index-from-Loop beats counting clicks.

**A method worth copying, from the same run:** the positive control was promoted from a habit into a hard assertion in the capture script — the baseline must read >30 dB above the measured noise floor or the run aborts. It read 48.7 dB above floor. Given how much of this night was lost to measurements that were confidently reading the noise floor (see the retracted 0.8 % sustain reading above, and [§KRZDECAYRATE](KRZDECAYRATE)), that check belongs in every capture script from here.

**The knock-on nobody had noticed: this shifted every level the writer has ever emitted, not just sustains.** `_REL_KNEE_PCT = 33` was chosen meaning “33 % of full”, i.e. −9.6 dB. It measures **−24.8 dB** — the two-leg release knee has always sat ~15 dB below its own label. It has **deliberately not been “corrected”**, and that decision now rests on measurement rather than inference — the release-stage level law was tested (above) and does share the curve, so −24.8 dB is what 33 % genuinely renders. The knee and the 80/20 split were validated *by ear* on real hardware (AlphaPad #200, 2026-06-24), so what a listener actually approved is the shape the constant really produces, not the shape its name claimed. Moving it to 71 % (the true −9.6 dB) would discard that validation and change a release someone already signed off. The label is now correct in the code; the sound is untouched; re-deriving the knee in dB is left for whoever next validates a release by ear. The contrast with the sustain is the point: a sustain has to match a level the *source* specifies and was therefore genuinely wrong, while the knee was merely mis-described.

**Original pre-sweep note, for the trace.** Fitting a law from six usable points that visibly breaks at both ends would be extrapolating into 3–12 % — exactly where real material lives and exactly where the present data is weakest. A fuller sweep is requested before any code changes: the low end lifted off the floor (12/9/6/4/3/2/1 % at higher velocity or program output), the top end where the 100→71 step is steepest (100/95/90/85/80/75 %), and mid-range fill-in (60/45/40/30/22 %). Open question that decides how wide the fix goes: whether the same curve governs the ATTACK and RELEASE stage levels, or only Dec1 — `_fill_env` writes all seven stage levels through one encoder and the filter envelope (segment 0x22) uses the identical function, so a per-field law would need per-field handling.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
