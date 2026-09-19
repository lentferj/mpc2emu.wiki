# §KRZRESKEYTRK — per-key DSP on the K2000: `F2 RES KeyTrk` and the FUNs (idea, 2026-09-01)


**Jan's question, after hearing [§AKAILAYERGAP](AKAILAYERGAP)'s over-fusion: could the K2000 model a per-key-range resonance distribution natively, rather than us fusing less to avoid averaging it?**

**The short answer is yes, and for the common case no FUN is needed.**

**1. `F2 RES` already has its own key tracking.** The page carries `Adjust`, `Src1`/`Depth`, `Src2`/`DptCtl`/`MinDpt`/`MaxDpt`, `VelTrk`, and — the relevant one — **`KeyTrk: 0.00dB/key`**. So a resonance that rises or falls monotonically across the keyboard is directly expressible, with no function generator involved. **Our writer never touches this field**; it is part of the `_TPL_LAYER` bytes we inherit wholesale, and ROM #199 has no filter at all, so it arrives as 0.

**2. FUNs can drive resonance, and `KeyNum` is a valid input.** The manual names Key Number explicitly as a FUN input (and `BKeyNum` for the bipolar form), and `F2 RES` exposes `Src1`/`Depth`, so a FUN's output can be assigned to it like any control source.

**3. the reference preset's own shape is reachable, which was not obvious.** Its distribution is non-monotonic — 18.7 dB over keys 24–59, 25.5 over 60–71, 14.9 over 72–127, i.e. a *peak* in the middle — so a linear `KeyTrk` cannot express it. But the FUN equation set includes **`|a-b|`**: with `a = KeyNum` and `b` a constant, that is a V centred on any key, and routed to `F2 RES` with a negative `Depth` it becomes a peak. A single-peak or single-dip curve is therefore available.

**The limits, stated so this is not oversold.** There is one `KeyTrk` and a handful of FUNs per layer, so a fused layer gets **one shaped curve per DSP parameter**, not arbitrary per-zone values — a line through the points, or one bump, and no more. The equation set is arithmetic and waveform-shaping (`a+b`, `a-b`, `a*b`, `(a+b)/2`, `a/2+b`, `(a+2b)/3`, `-a*b`, `|a-b|`, `(a+b)^2`, the `warp1..8`, `ramp` and `lowpass` families); there is **no min/max, no quantise and no piecewise**, so a true step function is not available. FUN slots are also finite and shared with anything else a layer needs.

**Why it would be worth having, and it is not to reproduce the reference preset.** v15 already gets the reference preset's top range exact by fusing *less*. The value is in **raising the ceiling on fusion**: today we can only merge voices whose DSP parameters are similar, because merging averages them — which is precisely the defect Jan heard. A source with many disjoint layers pays that cost heavily (preset 6 collapses 11 voices into 3). If per-key DSP were expressible, aggressive fusion would stop being lossy.

**BLOCKED ON MEASURING THE LAW FIRST — Jan's call, and the right one.** `KeyTrk` is displayed in dB/key, but this project has now been caught three times by a plausible reading of a displayed unit ([§KRZLEVELCURVE](KRZLEVELCURVE), [§KRZENVDEPTH2](KRZENVDEPTH2), [§KRZLFOPITCH](KRZLFOPITCH)), and once by a *panel label* whose rails differed from the obvious inference (the keymap `VolumeAdjust` stopping at −63.5 rather than −64.0). The same four questions that the VelTrk work needed apply here:

1. **Where does it pivot?** The key whose resonance does not move as `KeyTrk` changes. `F1 FRQ`'s key tracking and the AKAI's `K_FREQ` both pivot, at different places; this one's pivot is unknown and a curve quoted about the wrong pivot is wrong everywhere except at one key.
2. **Is it linear in key, and linear in the setting?** One number only characterises it if both hold.
3. **What does the displayed dB/key actually mean** — dB per key at the pivot, or something that scales?
4. **Is 0 genuinely neutral**, or a smallest-available value?

And the two guards this project has learned the hard way: **gate on HEADROOM as well as the noise floor** (a ceiling-clipped point manufactures a fake slope — §171's near-miss), and **treat a null result as a broken experiment until the manipulation is shown to have been live** (the `leave_editor()` incident, where every edit was discarded before capture and the flat result read as a clean refutation).

**THE LAW IS NOW MEASURED (k2kremote, 2026-09-01):**

    resonance(key) = Adjust + KeyTrk * (key - 60)

| question | answer |
|---|---|
| pivot | **key 60** (middle C), independently 59.2 and 59.8 at two settings — **not** the endpoint pivot the amp's VelTrk uses, so the machine is not internally consistent and neither may be assumed from the other |
| linear? | in key (r² 0.9989 / 1.0000) **and** in the setting (0.04 and 0.10 give the same 1.01 gradient) |
| unit | **literal** — displayed dB/key is dB/key, gradient 1.010 / 1.009, within 1 % of unity |
| is 0 neutral? | **yes** — flat to 0.00 dB across six octaves, not a smallest-available value |

Wired as `KRZ_RES_KEYTRK_DB_PER_KEY` / `KRZ_RES_KEYTRK_PIVOT_KEY`.

**PROVENANCE, because Jan asked the right question at the right moment.** k2kremote's **first attempt was built on program 902** — a real converted the reference preset. They neutralised all seven confounds (layers 1 and 3 disabled, ENV2 depth 0, F1 VelTrk 0, keymap swapped to a sine, keymap KeyTrk 0, L2 widened so no layer boundary is crossed, LFO→pitch 0) and their control came back flat. It was still the wrong object to measure, and the cost was visible: **each confound took a run to find, two further runs were lost to state left behind in the rig, and the clean rebuild reached a better result in ONE run than 902 managed in six.** The numbers from 902 were discarded rather than adjusted.

The clean rig also caught something no amount of neutralising on 902 would have: **#199 defaults its F3 block to BAND2 under algorithm 5**, where the reference preset's layer 2 has NONE. That would have coloured every reading, and it is only visible when you start from a known program rather than a subtracted one.

**A separate finding that changes how any resonance delta should be read: resonance → output level SATURATES.** Level tracks `Adjust` at 1.00 dB/dB from 0 to 6 dB, then flattens — 6→12 dB buys 1.4 dB, 12→24 almost nothing. **the reference preset's layers sit at 19 and 14 dB, already well past the knee**, so a several-dB resonance change up there moves the output far less than its number suggests. Recorded as `KRZ_RES_LEVEL_LINEAR_MAX_DB`. Do not predict audibility from a resonance delta.

**Does this remove the keys 60–71 limit? Partly, and less than hoped.**

| L2 (keys 24–71) | RMS error | worst |
|---|---|---|
| v15 today: flat 19.0 dB | 3.26 dB | 6.5 dB |
| best ramp: 22.4 dB, KeyTrk 0.159 | **1.95 dB** | 3.5 dB |

KeyTrk **halves** the error on that layer — but does not eliminate it, because **KeyTrk is a linear ramp and the source is piecewise-constant.** Matching kg3 costs accuracy inside kg1, where v15 is currently almost exact. It trades a 6.5 dB error concentrated in one octave for ±3.5 dB spread across four.

**And on the wider hope — that this would stop fusion being lossy in general — the honest answer is: only when the source resonances are MONOTONIC in key.** the reference preset's run 18.7 → 25.5 → 14.9, rising then falling, and no ramp can follow that. Fusing all three into one layer with the best available ramp gives RMS error 2.81 dB and worst 7.8 dB — **worse than v15's three-layer split.** So the rule is: use KeyTrk to improve a fused layer whose members trend one way; keep separate layers where they do not.

**Not applied to the reference preset, and that is deliberate.** Halving an RMS error while introducing error into a range that is currently almost exact is a trade Jan should hear before it ships, not a clear win to be taken on a measurement alone. v15 stands as the best build.

Recorded as an idea to explore, not as work in progress.

**HARDWARE RESULT for the v15 fusion fix (k2kremote, 2026-09-01), and it corrects two things I said.**

Read off all three resident builds rather than assumed: `702 (v13)` and `802 (v14)` both carry **L1 5.0 dB / L2 16.5 dB**; `902 (v15)` carries **L1 5.0 / L2 19.0 [C1-B4] / L3 14.0 [C5-G9]**.

**Correction 1 — I quoted the fused value as 17.5 dB; the device has 16.5.** 17.5 is the *intended* figure (fused 0.684 x `RESONANCE_FULL_DB` 25.51); 16.5 is what the byte actually encodes (`round(0.684*48) = 33`, at 0.5 dB/step). **This is the second time in one day I have stated a model-side number as though it were the device value** — the first was quoting `Dec1` as 7 %/3 % when the panel shows 37 %/21 %. The lesson is narrow and worth obeying: **when predicting what a device will show, compute it through the writer's own encoder, never from the model field.**

**Correction 2 — "below key 60 the builds are near-identical" was wrong, and a control caught it.** Fusing two voices instead of three does not merely release kg5; it also **re-averages what remains**, and kg1+kg3 average higher than kg1+kg3+kg5 did. So the change is **symmetric**: +2.5 dB below key 72 and −2.5 dB above it. k2kremote had set note 48 up as a control on my claim, saw it move +9.4 % in centroid — three times the effect being looked for — and read the parameters rather than reporting a result. That is exactly the discipline that has been paying all week.

**Measured, all three builds resident and captured back to back (paired, same chain and knob; centroid over 0.10–0.60 s, 3 reps, v127):**

| note | Δrms (v14→v15) | Δcentroid |
|---|---|---|
| 48 | −0.22 dB | **+265.0 Hz (+9.4 %)** — L2, now more resonant |
| 72 | +0.07 dB | −67.8 Hz (−2.5 %) |
| 80 | +0.07 dB | −136.6 Hz (−3.2 %) |
| 88 | −0.09 dB | −107.2 Hz (−2.3 %) |

RMS flat to ±0.22 dB everywhere, so **[§KRZSHAREDGAIN](KRZSHAREDGAIN)'s level fix survives v15 intact** — the change is purely spectral, as it should be.

**Scored against the source, v15 improves every range:**

| keys | source | v13/v14 | v15 |
|---|---|---|---|
| 24–59 | 18.7 dB | 16.5 (−2.2) | **19.0 (+0.3)** |
| 60–71 | 25.5 dB | 16.5 (−9.0) | 19.0 (−6.5) |
| 72–127 | 14.9 dB | 16.5 (+1.6) | **14.0 (−0.9)** |

**The remaining error is concentrated in keys 60–71 at −6.5 dB, and it is a HARD LIMIT rather than a bug.** kg1 and kg3 are still fused and differ by 6.8 dB, but the program is already at the K2000's three-layer maximum and resonance is a per-LAYER DSP parameter — so there is no lever to split them. Stated explicitly so nobody re-derives it. **This is precisely the case the `F2 RES KeyTrk` / FUN idea above would address**, since a single shaped curve across one fused layer could hold two different resonances where a scalar cannot.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
