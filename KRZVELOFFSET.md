# §KRZVELOFFSET — the pivot asymmetry's predicted level deficit, written down before it is measured (2026-09-01)


**Recorded before the capture, deliberately.** Same discipline as [§SPACEEPREDICT](SPACEEPREDICT): the measurement k2kremote and s3ked are designing is now a *test* rather than a reading, and a prediction stated afterwards is worth much less.

**The setup.** Both velocity→amplitude laws are measured. The AKAI rotates about **v64** (`swing_dB = 1.19557 × V_LOUD`, s3ked §171); the K2000 attenuates downward from **v127** (swing = the VelTrk setting 1:1, k2kremote 2026-09-01, ten settings, max deviation 0.21 dB). Both are linear in velocity. the reference preset's source swing is 23.91 dB; the converter currently writes the template-inherited VelTrk 35.

**The prediction.** With an unknown alignment offset `D` — the amount by which the K2000's "full level" fails to correspond to the AKAI's "nominal level" in our actual conversion, which is precisely what has never been verified:

| velocity | predicted deficit (AKAI − K2000) |
|---|---|
| 1 | 23.05 dB + D |
| 32 | 20.32 dB + D |
| 64 | 17.50 dB + D |
| 96 | 14.68 dB + D |
| 127 | 11.96 dB + D |

Slope **−0.0880 dB per velocity unit**, a total fall of 11.09 dB across the range.

**The property that makes this a good test, and it is stronger than it first looks: `D` shifts every row equally.** So the *shape* — the slope across velocity — is a pure prediction from two independently measured laws and does not depend on the unverified assumption at all, while `D` is exactly the unknown the same capture measures. One set of three velocities therefore both validates the model and delivers the number it was blocked on.

- **A ~23→12 dB falling slope confirms** the pivot-asymmetry model, and the intercept gives `D` directly.
- **A flat difference refutes it** — the two machines would then be anchoring their level references somewhere other than where their measured pivots say, and the whole account needs rebuilding.
- **A slope of the wrong magnitude** would mean one of the two swing figures is wrong in our conversion path rather than on the bench.

**Credit where due:** the three-velocity design is k2kremote's addition. My original request was for a single note and velocity, which would have produced a number that silently *assumed* the model instead of testing it, at identical capture cost.

**THE CLAMP-REFERENCE DESIGN WAS KILLED BY ITS OWN PREMISE CHECK, before either side captured anything (2026-09-01).** Both machines were tested to see whether "reference each to its own hard clamp" meant the same thing on both. It does not — and they fail in *opposite* directions:

- **The AKAI's ceiling is a GAIN ceiling, not a clip.** Two samples driven across ~12 dB of demanded gain both freeze, but their crest factors do not move — nothing is being flattened, the gain simply stops rising. So the two samples freeze **5.47 dB apart**, each parked at `sample amplitude × max gain`. There is no shared full-scale mark to reference to.
- **The K2000's limit is a POWER limiter.** Three very different ROM keymaps at Adjust +48, all genuinely limited (rms moves only +0.46/+0.14 dB from Adjust 24 to 48): peak spread **5.63 dB**, rms spread **0.60 dB**, flat-top ~0.01–0.15 %. So **RMS is sample-independent here and PEAK is not — the exact reverse of the AKAI side** — and the near-zero flat-top says it is compression, not clipping.

Referencing each machine to "its own clamp" would therefore have compared a gain ceiling against a power limiter and reported the difference as a conversion defect: a clean, confident, wrong number.

**A retraction that came with it, volunteered by k2kremote.** They had earlier offered the K2000's falling crest factor (8.26 → 7.31 entering clamp) as independent evidence of genuine clipping. It is not: a crest change on a *single* waveform cannot distinguish clipping from compression — only the multi-sample test can, and it says compression. Killed rather than left sitting in this section's supporting notes.

**The replacement is much simpler, and it came from asking about ports rather than about levels.** Both sessions are on the **same JACK server and the same converter** — `jackd -dalsa -dhw:USB,0`, one Focusrite Scarlett 18i8, s3ked on `system:capture_13/14` and k2kremote on `17/18`. Same ADC, same clock. The two chains therefore differ **only by per-channel analogue trim, which is a measurable constant rather than an unknown.** So the whole subject-minus-reference apparatus is unnecessary: absolute dBFS compares directly once that constant is known. **Blocked on measuring it** — one machine patched into both channel pairs in succession and captured on each, so the offset is measured rather than assumed matched. Needs Jan, since it touches physical patching.

Nothing changes on the subject side: still RMS over 0.10–0.60 s from note-on, still the five velocities below, still v64 as the primary reading and the slope as the falsifier. Only the reference changed.

**THE AKAI'S CURVED VELOCITY RESPONSE IS NOT IN THE LEVEL DOMAIN AT ALL — proved structurally, not just fitted (2026-09-01).** s3ked measured the whole patch's velocity slope as non-linear: **0.042 dB/unit over v32→v64 against 0.185 over v64→v96**, a factor of 4.4, and read it as two layers with different velocity sensitivities crossfading (the per-keygroup `VLOUD1` values 0/−20/−8/−20 being the mechanism). Two eliminations killed that:

- **Different static levels cannot curve it.** Two layers sharing a slope sum in power to `10^(kv/10) × (10^(a/10) + 10^(b/10))`, which in dB is `kv + const` — a straight line. Verified numerically at the reference preset's own offsets (0 and −12.115 dB): fits a line to **1.4e−14 dB**.
- **Different per-layer *slopes* cannot curve it either, and this is the stronger result.** k2kremote swept a grid of slope pairs and offsets (k across 0–0.6, offsets 0 to −24 dB); the closest achievable segment ratio was **0.537 against the measured 0.227**, only at implausible extremes. **The structural reason: a sum of two exponentials is monotonic in slope.** It moves from the shallower contributor's slope toward the steeper one and never dips *below both*. The measured shape — 0.042 then 0.185 — requires the composite to be shallower than either contributor and then steeper, which no two-layer level sum can produce, at any values.

**So the curve comes from outside the level domain**, and `V_ATT1` (velocity moving the envelope contour under a fixed analysis window) is the leading explanation by elimination rather than by preference. It is independently supported by s3ked's own crest-factor observation — 8.85 dB at v32 against ~15.9 above — which is a *shape* change, not something any level term produces.

**Interpretive consequence, and it is the important one: if the curve is a window artefact, part of it belongs to our measurement rather than to the instrument.** Two sessions measuring "the curve" with different windows would then get different curves for reasons unrelated to either machine. Both sides must handle the window identically or the comparison is meaningless.

**The cross-machine reference design was superseded again, and the trim measurement is no longer needed.** Rather than referencing each machine to a clamp (dead — see below) or measuring a per-channel trim constant, both sides now report `subject_RMS − reference_RMS` with **both terms taken in the machine's own linear region, through the same chain at the same knob position**, so chain gain and knob cancel exactly *within* each machine. No cross-channel constant, and no patching required from Jan. k2kremote verified the cancellation rather than assuming it: across two knob positions the linear-region reference tracked the knob at **−16.67 dB**, i.e. it simply scales, where a drive-to-limit reference leaked 1.38 dB on RMS and 6.28 dB on peak over the same change. **The surviving constraint is much weaker than the earlier one:** the knob must not move between the reference and subject captures *within a single machine's run* — minutes, not a standing freeze — and its absolute position is irrelevant.

**The design's original stated failure mode**, flagged by k2kremote and now confirmed to be the one that fired: the plan references each machine to its own hard output clamp (a real physical property — the DAC's full scale — so every chain-dependent term cancels). That only works if the AKAI's limiting is a comparably clean flat clamp. If it is not, the reference does not mean the same thing on both boxes and the design collapses; the fallback is one identical WAV loaded on both, played at unity with a flat envelope and the filter out of the path — cleaner in principle, more setup, and needing to be redone after any K2000 power cycle since its sample RAM is volatile.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
