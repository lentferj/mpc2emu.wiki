# §AKAIVELARCH — the reference preset's velocity architecture is level plus filter-envelope depth plus attack rate, and only the level is carried (2026-09-01)


**Found by s3ked while refuting one of their own hypotheses**, which is worth noting because the refutation is what produced it: they had proposed that `VLOUD1` was a second, per-keygroup *velocity* term summing with the program's `V_LOUD`. Sweeping it settled that cleanly — `VLOUD1` moves the intercept only (0.59955 dB/unit, r² 0.999801, against our stored 0.60576) while the slope stays constant to ±0.0013 dB/velocity across a 41 dB range of level. It is a static per-zone offset; the "velocity" in its name denotes the *zone*, not a dependence. Our converter is correct as built and the 2026-08-17 law stands, now tested against its alternative for the first time.

**But reading every velocity route on kg0/kg1 to do that turned up the real architecture:**

| field | kg0 | kg1 | what it does |
|---|---|---|---|
| `V_ATT1` | −6 | −6 | velocity → envelope-1 **attack rate** |
| `V_ENV2` | +25 | +25 | velocity scales **envelope 2**, the filter envelope |
| `VLOUD1` | 0 | −20 | static level offset — carried |
| `VFREQ1` | 0 | 0 | — |
| `ATTAK1` | 5 | 40 | the two layers' attacks differ by an order of magnitude |

**`V_ENV2` +25 means the patch gets *brighter* with velocity, not merely louder.** Combined with `V_ATT1` −6 acting on two contours that already differ enormously, the whole-patch response across velocity folds in a timbre change and a contour change, not just a level law.

**Neither field is read by our parser at all** — confirmed by grep; the only occurrence of `V_ATT1` anywhere in the reader is a passing comment about pivot conventions. And the model has no field for either: `velocity_to_filter_cents` is `VFREQ1`, a static corner offset, and cannot stand in for an envelope scaling.

**So a converted patch with the level exactly right will still not track the original across velocity.** That is a different and less tractable failure than a gain error, because a listener meets it as the patch responding wrongly to how hard they play rather than as it being too quiet.

**It also bounds what the [§KRZVELOFFSET](KRZVELOFFSET) cross-machine run can show, which is the reason to take it first.** That run compares *levels*; a brightness difference reads as a level difference; so any residual it finds is partly this, and the offset number would be contaminated by exactly the thing not being carried. Better to know the size of that before interpreting a residual than after.

**This also explains the curve that killed the two-layer hypothesis.** s3ked measured the whole patch's velocity slope as non-linear (0.042 dB/unit over v32→v64 against 0.185 over v64→v96) and k2kremote proved no two-layer *level* sum can produce it — a sum of two exponentials is monotonic in slope and can never be shallower than both contributors and then steeper. The cause was never in the level domain: it is `V_ENV2` and `V_ATT1` moving timbre and contour under a fixed analysis window, supported by s3ked's own crest-factor observation (8.85 dB at v32 against ~15.9 above), which is a *shape* change no level term produces.

**PRIORITY REVERSED BY MEASUREMENT, 2026-09-01 — by the same person who first recommended it.** s3ked had put `V_ENV2` ahead of everything on the strength of crest factor, then noted that crest shows *that* shape moves and not *what it sounds like*, and measured brightness directly instead. The comparison was deliberately not "all routes off": the mod-matrix velocity→filter route **is** already carried by our writer (k2kremote verified 7500/8200 ct on the K2000, correct to ~45 cents), so the honest question is what the conversion loses **on top of** a route it reproduces correctly.

| velocity | AKAI centroid | conversion | difference |
|---|---|---|---|
| 32 | 1348 Hz | 1563 Hz | **−256 cents** |
| 64 | 4321 | 4331 | −4 cents |
| 96 | 4264 | 4275 | −4 cents |
| 110 | 4257 | 4240 | +7 cents |
| 127 | 4222 | 4241 | −8 cents |

**Above v64 the difference is under 8 cents — inaudible, and inside the run-to-run spread.** Total lost centroid swing across v32..v127 is **248 cents (0.21 octaves)**, essentially all of it at the bottom of the velocity range.

**The sign is the opposite of what anyone guessed, and it changes what to listen for.** Dropping `V_ENV2` makes the conversion **brighter** at low velocity, not darker: `V_ENV2` +25 scales the filter envelope *with* velocity, so the AKAI applies *less* envelope at soft velocities and darkens, while a conversion without it keeps the full envelope open. **The audible symptom of this omission is soft notes that are too bright.**

**So the recommendation is now: low priority, behind [§KRZSHAREDGAIN](KRZSHAREDGAIN)** — 0.21 octaves confined below v64, against up to 8 dB of key-dependent level error in shipping output. If it is ever built it wants to be an **envelope-scaling** field; a `velocity_to_volume`-shaped one would carry none of it, since the level effect was under 0.3 dB above v64.

**Two caveats kept attached, both s3ked's own:** this is one patch at one operating point (the reference preset's `V_ENV2` is +25 and the law is unmeasured, so +50 could be roughly double and should not be extrapolated from a single point); and **v1 is excluded as floor-limited, which is exactly where the effect was growing** — the difference was −256 cents at v32 and still increasing as velocity fell, so the bottom of the range is likely worse than this table shows.

**Blocked on:** measuring `V_ENV2`'s law — does it scale the envelope's depth in cents or its rate, is it linear in the byte, does it pivot at a velocity the way `V_LOUD` pivots at 64 — then `V_ATT1`'s, then two new model fields, then a writer for each target. And per §171's own hard-won lesson, gate the sweep on **headroom** as well as the noise floor: a ceiling-clipped point manufactures a fake slope change, and in that run it would have manufactured exactly the evidence being looked for.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
