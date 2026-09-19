# §AKAIFIL2 — wiring the IB-304F second filter into both directions (2026-09-09)


**Status: in progress.** The board is characterised; this is the conversion
path. `docs/AKAI_S3000_FORMAT.md` holds the field map and the measurements,
`docs/re_procedures/akai_fil2fr_corner_law.md` the sweep that closed the last
gap.

### The two directions are gated differently, and the reason is one byte

**`LSI2_ON` reads back 1 on a machine with no board fitted.** Nothing on the
wire says whether the hardware is there, so "check the enable flag" is not
available in either direction — and the two directions do not fail the same
way, so they must not be gated the same way.

**READ (AKAI → model): gated on evidence in the data.** An inert filter 2 is
detectable — about 60% of keygroups with `LSI2_ON` set leave the filter wide
open, which is why the loss estimate fell from 18.7% of library material to
7.5% when Jan asked whether those programs had anything else set. A setting
that actually shapes the sound is the gate; a diagnostic names the assumption.
Getting this wrong adds a filter that never sounded on the source machine.

**WRITE (model → AKAI): gated on `--akai-ib304f`, never a default.** The output
carries no evidence at all, and the failure is not subtle: an S3000XL with no
board answers *"2nd filter board IB304F not fitted!"* and does not load the
program. Jan's instruction, and it is the right one on its own merits.

### The frequency law was measured, and both earlier readings of it were wrong

s3ked's mode-0 corner ladder (2026-09-09, `FIL2FR` 30/45/64/72/80):

```
  filter 2 sits at ~0.515x filter 1's corner for the same byte -- 0.96 octaves
  down, ratio stable at 0.50..0.53 across the four solid points.
```

**Both prior readings were artefacts of the comparand, in opposite directions.**
"Filter 2 measures ~2200 where our law says 2503" compared an EQ extremum
against a corner law and read a documented 1.29x gap as a filter-2 property.
The correction to it — an EQ boost peak against a resonance-peak fit, which is
genuinely like-for-like — matched to 1.1% and said the laws were *the same*.
The first was wrong; the second was right about its own quantity and wrong
about the question. **The real difference is 2x, and no comparison of EQ
extrema could have found it**, because the EQ centre and the mode-0 corner are
not the same quantity either.

### The measurements ship, not a fit through them

s3ked's own five-point fit is levered by byte 30 — the point they flagged as
weakest, whose passband window had to sit at 12–20 Hz — and it pays for
accommodating it by missing byte **45**, an unflagged point, by **−7.9%**:

| byte | measured | 5-pt fit | 4-pt fit |
|---|---|---|---|
| 30 | 43.8 | +5.6% | +18.2% |
| **45** | **105.0** | **−7.9%** | −1.2% |
| 64 | 411.9 | +0.3% | +2.0% |
| 72 | 718.1 | +1.9% | +1.4% |
| 80 | 1215.6 | +0.6% | −2.2% |

So `AKAI_FIL2FR_MEASURED` holds the five points and interpolates geometrically
between them — the shape `AKAI_FILTER_MEASURED` already uses for filter 1, for
the same reason: a fit has to choose which point to sacrifice, and here that
choice is live.

**The "shallower exponent than filter 1" reading is NOT established.** Drop
byte 30 and the exponent moves 0.06744 → 0.07024, which is 1.1% from filter 1's
0.07100; forcing filter 1's exponent outright costs 3.2% worst residual against
2.1% for a free one. **One extra free parameter buying one point of residual on
four points is not evidence of a different law shape.** The *factor* is solid;
the *shape* is not, and only the factor is claimed.

### What the ladder turned into, in one evening

Three rounds of captures, each falsifying the round before:

| round | claim | fate |
|---|---|---|
| 5 points, one exponential | filter 2 = 0.52x filter 1, shallower exponent | **exponent falsified** — an artefact of fitting through the flattened bottom |
| +20, 30 re-take, 37 | filter 2 **flattens below 45**; filter 1 does not | stands |
| +88, 94, 99, and mode 2 | top departs 88→94; **99 is a bypass**; **the corner moves with the mode** | stands |

**`FIL2FR` coverage went from 57% to 98% of active library keygroups.** Nine
measured points, 20..94, interpolated geometrically. The extrapolated regions
are now 1.3% (below 20) and 0.7% (95..98).

**Two constants that were borrowed from filter 1 turned out to be wrong, and
both were wrong in the direction that looked right.** `AKAI_FILTER_SATURATED`
(96) was applied to filter 2, so bytes 94..98 were folded into "wide open" —
but 94 is a genuine 5.9 kHz corner. It survived because 1532 of 2457 enabled
keygroups sit at 99, where the borrowed constant gives the right answer for the
wrong reason. The law's departure point was likewise assumed at filter 1's 84
and measures between 88 and 94.

### The axis nobody measured governs 89% of the material

```
  FIL2FR 64, mode 0 (LP)    414.4 Hz
  FIL2FR 64, mode 2 (HP)    246.2 Hz      41% apart at the same byte
```

**Every point of the corner law was measured in mode 0, which is 7% of real
use.** EQ is 50% and HP 39%. So the frequency axis is now sampled at nine
points and nearly closed, while the mode axis is sampled at one value out of
four and governs almost everything — and no amount of further work on the first
axis would have revealed that.

**The measured LP/HP ratio is deliberately NOT applied.** One point establishes
that the corner moves; it does not establish by how much across the range, and
s3ked flagged that capture's own normalisation band as possibly sitting inside
the highpass transition. Applying a single unreplicated point as a correction
is the mistake this table already had to undo once, on the five-point fit. A
non-LP decode carries the mode-0 corner and emits
`AKAI_FIL2FR_MODE_UNCALIBRATED`.

### Open

- **A `FIL2FR` ladder per `FLT2MODE`** — three more sweeps (BP, HP, EQ), and
  the two that matter cover 89% of real board use.
- **The HP section's order.** Its profile rises only ~17 dB from 31 Hz to its
  plateau, shallower than a 2-pole highpass at 246 Hz should manage. Either it
  is a different order or the normalisation band sat inside the transition.
- **`FIL2FR` 95..98** — between a real 5.9 kHz corner and a measured bypass,
  with a discontinuity that suggests 99 is a special "off" value the way
  `AKAI_FILTER_OPEN` is for filter 1. 0.7% of material.
- **Below `FIL2FR` 20** — 1.3%, extrapolated along the flattened slope.

### The write path, and two defects only a round trip could find

Behind `--akai-ib304f`, off by default. Model shapes the base machine cannot
make now map onto filter 2: highpass and bandpass take filter 1 out of circuit,
a 4-pole lowpass uses both sections at one corner, and band-stop/band-boost
become mode 3 with `FLT2Q` from the measured depth table. Without the flag, a
source carrying one of those shapes emits `AKAI_FILTER_SHAPE_LOST` instead of
silently becoming a lowpass — which for a highpass inverts the sound rather
than approximating it.

Every shape round-trips to within 2.8%. Getting there found two defects, and
**neither was visible in the writer or the reader alone**:

1. **EQ kept filter 1 in circuit**, which put its lowpass at the *same corner*
   as the band. The band then sat exactly on the knee, the reader correctly
   judged the lowpass to be doing the audible work, and **every band-stop and
   band-boost round-tripped back into a plain 2-pole lowpass.** Both sides
   were behaving correctly: the writer placed a filter where it hid the
   feature it had just written. A model band-stop *is* the whole filter; there
   is no separate lowpass to preserve.

2. **`UnboundLocalError` on the first highpass voice.** The new arm skipped the
   branch that binds `_vf_byte`, and code below reads it. No test caught it
   because no test fed the writer a shape the base machine cannot make — the
   suite's fixtures were all lowpasses, which is precisely the material this
   feature exists to stop being.

**Both were found by a nine-case round-trip script written in five minutes**,
after the feature was "done" and the suite was green. The tests that now cover
them were written from the failures, not from the design.

### The cascade, and an error a round trip cannot see

s3ked measured the two sections together (2026-09-09): `FILFRQ` 62 and `FIL2FR`
72, individually 679 and 678 Hz, cascaded.

**They multiply cleanly — the pair's response is the sum of the singles in dB
to within 0.04 dB over six octaves.** So a single ratio is the right model
rather than a fudge. But the pair's corner is **571 Hz, 0.841x** either
section's.

**Both directions had that wrong, in a way the round-trip test was structurally
unable to detect.** The writer placed both sections at the corner the source
asked for; the reader read the pair back as that same corner. Self-consistent
to the last decimal, and 16% below the instrument. **A round trip validates
agreement between two pieces of code, not agreement with the world**, and a
symmetric error is invisible to it — the nine-case script passed at ±2.5%
across every shape while this was live. The regression test that covers it now
asserts an absolute frequency against the measurement, which is the only kind
of check that can fail.

Two ideal Butterworth sections predict 0.802. The measured 0.841 sits above it,
consistent with filter 1's own **+0.74 dB passband bump** before its corner. The
measurement is used; the theory is recorded as the reason to believe it.

**The ratio applies only while the sections are matched**, which is how it was
measured — 1 Hz apart. How the pair's corner moves as they separate is not
measured and interpolating it would be invention, so outside a third of an
octave the lower corner is reported, understating by at most 16%.

**One more thing worth having before anyone validates a rig against a slope:**
the asymptotic 24 dB/oct is not reachable at a 700 Hz corner on this
instrument. Additivity is exact there (−12.7 and −6.8 sum to −19.5 against
−19.6 measured), but filter 2 is still in its transition, and by the time both
sections reach their asymptotes the response is 78 dB down and into the floor.
A corner near 200–300 Hz is where 24 dB/oct is actually demonstrable.

### The 4-pole path, and why unit tests could not see it break

**End-to-end on a real E4B** (97 keygroups carrying model types 3, 8 and 15):

```
  --akai-ib304f OFF (default)   LSI2_ON set on 0 of 97    4-pole decoded: 0
  --akai-ib304f ON              LSI2_ON set on 97         4-pole decoded: 21
```

The remaining 76 are honest: 49 have filter 1 wide open (a 4-pole with no
corner is open), 20 are band-stops and 7 highpasses.

**The 4-pole is the most tempting shape to let through ungated** — it *is* a
lowpass, just steeper, so "degrade the slope, keep the corner" reads like a safe
default. It is not. The second section needs the board, a machine without one
refuses the whole program, and the corner moves too, because a matched pair
sits 0.841x below its sections.

**The first end-to-end run found that the 4-pole path was not firing at all.**
`akai_velocity_filter` does not put filter 1's corner at `filter_cutoff` — it
places it at the PIVOT of the velocity line and floors it so the corner clears
the fundamentals the keygroup plays. Filter 2's byte was being derived
independently from the same nominal cutoff, so the two sections landed wherever
those two different rules put them: **1.6 to 4.2 octaves apart** on real
material. Far enough that the reader stopped treating them as a cascade, and
**every 4-pole lowpass in the conversion decoded back as a 2-pole.** Filter 2 is
now derived from filter 1's *realised* corner; the sections come out within
0.06 octaves.

**Nine unit tests and a nine-case round trip all passed while this was live**,
and could not have failed: a synthetic voice has no velocity modulation and
`hi_key` 127, which is precisely the case where the two placement rules agree.
**The fixtures were all built from the parameters the feature does not depend
on.** The regression test now carries velocity depth and a keygroup high enough
for the floor to bite — and asserts that filter 1 actually moved, so it cannot
pass by testing the degenerate case.

### A note on how the errors were distributed

Six defects in this work were each caught by the party that did **not** hold the
number: s3ked caught our resonance-peak/corner mix-up, we caught their arm-step
notch/peak mix-up and the byte-45 sacrifice, their ladder caught our shared-law
assumption, our corpus scan caught our own unguarded EQ fallthrough (via a
`KeyError` in the *display* code, not the logic), and their top-of-range sweep
caught our borrowed saturation constant. **Neither session ever caught the
quantity it was actively reasoning with.** The cheap mechanical defence — print
where each number came from before comparing two — is what found the one defect
nobody had argued about.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
