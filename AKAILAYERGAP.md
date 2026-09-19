# §AKAILAYERGAP — a partial layer fusion left a hole that gap-fill patched with the wrong sample (2026-08-31)


**Found by ear, by Jan, looking at the K2000R panel: "why does Layer 3 only cover one octave?"** Not by any measurement — the whole-patch spectral numbers had been flat across three builds and gave no hint of it.

**The source shape.** the reference preset on the AKAI is 6 keygroups in 3 identically-shaped choke pairs, verified by direct raw-byte read (not inferred): kg0/kg1 both keys 24-59, kg2/kg3 both 60-71, kg4/kg5 both 72-127, every one `mute_group=0`, every zone full-velocity 0-127. `_apply_mute_groups` ([§AKAIMUTEGRP](AKAIMUTEGRP)) collapses the three choke-losers into one click voice, so `_fit_layers` sees 4 voices: 1 click spanning 24-127, plus 3 disjoint, identically-shaped pad survivors that tile the keyboard exactly.

**The bug.** `_fit_layers` ran a single greedy pass that fused only the MINIMUM pairs needed to reach the K2000's 3-layer limit — one fusion. It picked the two closest by continuous-parameter distance, which were the two NON-adjacent pads (24-59 and 72-127), leaving the middle pad (60-71) standing alone. The fused voice's own keymap now had a real hole at 60-71, and `_build_keymap_entries`'s gap-fill — mandatory, HW-confirmed 2026-06-24, a genuine delete-lockup hazard and correct in isolation — patched it by extending the 24-59 zone's sample across 60-71. That is the exact range the third, un-fused pad already covers with its own correct sample. **Two layers sounding together over one octave where the AKAI plays one.**

**Why it read as "better" rather than "wrong".** Jan's own observation, and it is the tell: the doubled octave sounded *closer to the original* than the rest of the keyboard. The accidental second voice was adding back some of the brightness the conversion was otherwise missing. A bug that improves the sound in the range it corrupts is not going to be found by listening for faults.

**Fix.** Two passes. PASS 1 closes every ADJACENT (`_spans_adjacent` — touching, no key between them), envelope-matching fusion, repeatedly, with NO regard for `limit`: an adjacent fusion can never create a hole, and it costs no more parameter-averaging than a partial fusion that leaves one. PASS 2, only if still over `limit`, falls back to the old closest-fusable-pair behaviour. the reference preset now goes 4 voices → **2** clean layers (click + one merged pad carrying all three original samples in their own correct zones), using fewer of the K2000's three layers rather than more.

**Confirmed on hardware** (k2kremote, DUMP rather than panel-hunting): the reference preset now has exactly 2 keymaps in RAM against 3 for every other program in the file; ALG page reads `Layer:1/2`; the merged keymap's per-key sample-ID table shows exactly 3 distinct, cleanly-separated values in a 48/12/46-key split with no interleaving and no fourth value. Two limits on that verification, stated rather than glossed: the keymap format's key-index-to-MIDI-note offset is not calibrated, so the boundaries could not be confirmed to land exactly at 24/60/72; and the small integer sample IDs could not be resolved to names, so "the right sample in the right zone" rests on the structure being right, not on identity.

**Test.** `tests/test_krz_writer.py::test_fit_layers_closes_every_gap_free_fusion_even_past_the_limit` builds the reference preset's exact shape and asserts 2 layers, 2 fusions, and gap-free non-overlapping zones — confirmed to reproduce the old 3-layer/hole result exactly when the two-pass logic is reverted to one pass.

**Measured effect.** v10 was the first build of the night to move both whole-patch centroid and roll95 toward the AKAI at once (5173→5352 Hz and 8070→8410 Hz; v9 had moved the wrong way). And on note 63 — inside the repaired octave, and never measured before Jan suggested it — roll95 reads 18850 Hz against 8410 Hz at note 48, more than double any other note. A before/after at note 63 against v8/v9 is the outstanding evidence and has not been captured.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
