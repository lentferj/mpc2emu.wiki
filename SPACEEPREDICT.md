# §SPACEEPREDICT — what v12 should sound like, written down before anyone hears it (2026-08-31)


**Recorded before the listening test, deliberately, so the A/B tests a prediction instead of collecting an impression** — s3ked's framing, and the right discipline given how much of this night was spent discovering that a confident reading was an artefact. If Jan's ears disagree with what follows, the model is wrong and that is the useful outcome; a vague "sounds better" would settle nothing.

**The build.** `out_MXS3toKRZ_v12` carries every fix of 2026-08-31: [§KRZENVLOOP](KRZENVLOOP) (envelope byte layout), [§AKAICHOKECURVE](AKAICHOKECURVE) (two-stage choke), [§AKAICHOKEFILTER](AKAICHOKEFILTER) (velocity-floor depth compensation), [§AKAILAYERGAP](AKAILAYERGAP) (layer fusion), [§KRZLEVELCURVE](KRZLEVELCURVE) (the level table). the reference preset is 2 layers; pad sustain 0.0322 against the AKAI source's 0.0326; choke stage-1 target −23.27 dB.

**Prediction 1 — the sustain becomes audible, and this is the strong one.** v10 wrote the pad sustain as 3 %, which measures **−69 dB**: at or below the rig's own noise floor, i.e. genuinely inaudible rather than merely quiet. v12 writes **21 %**, measuring −29.84 dB against the AKAI's −29.73 dB. This is a ~39 dB correction on the single thing Jan actually complained about ("the sustain on the original seems louder and more prominent"). If the held note does not now sustain audibly and comparably to the AKAI, something is wrong that no measurement tonight has found.

**Prediction 2 — it should read as MORE clicky than v10, and this is a defect removal, not a trade.** v10's choke stage-1 was written as a raw 7 %, which plays at about **−46 dB** rather than the −23.4 dB it was designed for — so v10 suppressed the click layer by 23 dB more than intended. With the level table the same intent now writes 37 % and lands at −23.27 dB. Against s3ked's measured AKAI curve the attack-window mean error roughly halves (10.3 dB → 4.6 dB; at 4 ms, −10.14 → −5.59 dB). Unlike the byte3/byte4 question this costs nothing elsewhere. **If "clicky" does not move at all, the percept is not in the choke envelope and that rules out a whole line of investigation.**

**Prediction 3 — the 60–71 octave should stop standing out.** [§AKAILAYERGAP](AKAILAYERGAP) had that range playing two layers where the AKAI plays one, and Jan noticed it sounded *closer* to the original than its neighbours. v12 plays one layer there like everywhere else, so the range should now match its neighbours — which, if predictions 1 and 2 hold, means the whole keyboard improves rather than that octave regressing.

**What v12 will NOT fix, stated so it is not read as failure.** The AKAI's choke is at full level at 4 ms and 23 dB down at 12 ms; a straight dB-linear segment over the K2000's minimum 20 ms step cannot be both, and the grid offers no step between 0 and 20 ms. **That 20 ms step is now audio-verified, not merely click-mapped** (2026-09-01): displayed 0.020 s measures ~21 ms and 0.040 s measures ~42 ms, resolved by moving the test to note 96 where ~42 waveform cycles fit inside a 20 ms decay instead of the under-3 cycles available at note 48. So the unreachability is a measured property of the machine rather than an inference from its display. The shape stays unreachable — only *where we sit on it* is adjustable. If more attack sharpness is wanted, s3ked mapped the continuous lever: raising the stage-1 target to −12…−16 dB more than halves the attack-window error again at the cost of lingering (−12 dB: attack-window 1.8 dB, but 12 ms error +15.9 dB). That is a by-ear tuning decision, not a correctness one, and should only be reached for if prediction 2 lands and Jan still wants more.

**Bench state at the end of the session (2026-09-01, 00:10), so the next reader knows what is on the box.** K2000R in ProgramMode, no editor open, nothing mid-edit, no live connection held. The sawtooth calibration rig lived entirely in ROM #199's *unsaved* edit buffer and was discarded on exit, so no scratch objects are resident. RAM holds only the reference preset build family — 200s (v9), 400s (v8), 500s (v9), 600s (v10) — leaving a free bank for v12 whenever the card is swapped.

**RESULT (2026-09-01, v13). Prediction 1 confirmed on the bench; prediction 3 holds; prediction 2 awaits Jan's ears.**

Structural check on load, all four markers present: program `the reference preset.P` ([§AKAINAMEDOT](AKAINAMEDOT) — the free confirmation that the right build is in), 496 bytes against 720 for the 3-layer programs, `Layer:1/2`, two keymaps where the others have three, and both sustain targets exactly as specified (L1 Dec1 37 % was 7 %, L2 Dec1 21 % was 3 %, Loop Off on both).

**Prediction 1 — CONFIRMED, and v13 is the first build in the series to move the sustain at all.** Identical window and method across the whole run:

| build | centroid | roll85 | roll95 | late-sustain above floor |
|---|---|---|---|---|
| v7 | 5192.6 | 1710 | 8090 | 10.6 dB |
| v8 | 5173.1 | 1710 | 8070 | 11.1 dB |
| v9 | 4999.6 | 1710 | 8070 | 11.2 dB |
| v10 | 5352.4 | 1710 | 8410 | 11.1 dB |
| **v13** | 5396.2 | 1710 | 8410 | **24.1 dB (+13.0)** |

Four builds sat within 0.6 dB of each other; v13 jumps 13.0 dB. On an 8 s hold it stays **14.6–21.2 dB above the measured noise floor for the entire hold**, where v10's Layer-2-solo plateau sat 0.5–1.0 dB above floor — indistinguishable from room noise. The sustain has gone from genuinely inaudible to genuinely present.

**The magnitude, stated honestly rather than flattered:** +13.0 dB, not the ~39 dB the field change implies, and k2kremote flagged the distinction unprompted. The measurement window (1.2–1.9 s after onset) is still inside Layer 2's 5.1 s decay, so it samples the ramp rather than the settled sustain, and the whole-patch figure also carries Layer 1. **39 dB is the field-level correction; 13 dB is what a listener meets at that point in the note.** The two should not be quoted as the same measurement.

**Prediction 3 — holds, no regression.** Note 63, v10 → v13: centroid 5104.9 → 4965.9, roll85 3470 → 3430, roll95 18850 → 18760. Essentially unchanged, which is the correct result: the 60–71 octave was already fixed structurally in v10 by [§AKAILAYERGAP](AKAILAYERGAP), and v13 keeps it rather than re-breaking it.

**Prediction 2 — objective correlate present, percept outstanding.** Layer 1's choke target moved 7 % → 37 %, which the measured level table puts at roughly **−46 dB → −23 dB**: a large, real change in exactly the place the prediction names. Whether it reads as "more clicky" is not answerable by instrument, and per the prediction the *informative* outcome is if it does **not** move — that would rule out the choke envelope as the seat of the percept.

**The rig gain changed mid-session, and the v13 numbers above were checked against it rather than assumed safe.** Jan played the keyboard during the captures and separately turned the K2000's Volume knob up. k2kremote set the originals aside, re-captured, and then established *which* set was trustworthy instead of assuming the redo was better:

| file | peak | pre-note roll | onsets |
|---|---|---|---|
| v13 note48 (first run) | 0.00985 | −0.6 dB > floor | [0.37] |
| v10 note48 (reference) | 0.00892 | −0.3 dB > floor | [0.36] |
| v13 note48 (re-capture) | 0.02800 | −1.9 dB > floor | [0.34] |

The first v13 run has silent pre-roll and exactly one onset, so the playing did not land in it — and its peak is **within 0.87 dB of v10**, i.e. taken at the same output gain, which is what makes the +13.0 dB comparison valid at all. **The v13 figures above stand.**

**But the rig is now ~9.94 dB hotter than the whole v7–v10 series**, so: every absolute-level comparison across that series must use captures taken *before* the change (those are files and are intact); any NEW capture is on a different scale and cannot join the series without a re-measured offset. Centroid and rolloff are unaffected — verified empirically on one patch captured at both gains, roll85 identical at 1710 Hz both times — which is why prediction 3 is unharmed.

**This lands directly on the [§KRZVELOFFSET](KRZVELOFFSET) trim measurement.** That plan rests on the two capture chains differing by a fixed constant; the K2000's own output level is part of that constant, and it has just moved. So the trim must be measured *after* this change, and **the Volume knob must not move again between measuring it and capturing** — otherwise one offset gets measured and applied to captures taken under another, which would look like a conversion defect.

**Unchanged and expected:** roll85 still pinned at 1710 Hz (Layer 1 anchoring the percentile, [§KRZLEVELCURVE](KRZLEVELCURVE)'s own finding), centroid still ~5.4 kHz against the AKAI's 6790. The K2000 VelTrk half is deliberately unwired pending the trim-offset measurement, so residual level difference between the machines is not a v13 defect.

**A caveat on every earlier number in these notes.** Because v10's choke was 23 dB from its own intent, all of tonight's earlier "we are X dB out" comparisons — including s3ked's error tables — were scoring a model that was not the design. Not worth re-deriving, but they should not be read as measurements of the intended conversion.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
