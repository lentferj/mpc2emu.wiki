# §KRZPANREAD — the KRZ writer emits pan and the reader never read it (2026-09-01)


**Found by a cross-format field-coverage audit**, not by listening: tabulating which readers populate each model field against which writers consume it showed `pan` marked as written by all four writers and read by three. The KRZ reader was the gap.

**The scale of it, measured before fixing rather than assumed:** across 40 real K2000 banks, **1715 of 2504 layers carry a non-zero pan — 68 %.** Hard-left (−7) alone appears 412 times. So every KRZ-sourced conversion was centring two thirds of its layers, and a KRZ→KRZ round trip discarded pan silently. This is the same family as [§AKAIZONELOUD](AKAIZONELOUD), [§AKAITUNEREAD](AKAITUNEREAD) and the `0x1a` velocity-loudness hardcode — a field written but never read — and the fourth such found on this project.

**The encoding.** `_patch_layer` packs pan into the F4/AMP segment (`0x53`) byte 14's **high nibble**, as a signed −7..+7 step: `hob[14] = ((step & 0x0F) << 4) | (hob[14] & 0x0F)`. The reader now inverts exactly that, and the round trip is exact to the field's own 1/7 quantisation (−1.00 → −1.000, −0.43 → −0.429, +0.57 → +0.571).

**One interaction that had to be respected, and it is not obvious from the writer alone:** the stereo path writes `0x90` into the same byte to pull one header hard left as **channel routing**, not as a musical pan. A naive inversion reports every stereo layer as hard left. Pan is therefore suppressed for a zone whose sample is stereo.

**And that guard was got wrong first, in a way worth recording.** The initial attempt tested `getattr(cur, 'is_stereo_pair', False)` — an attribute no dataclass has, so it returned `False` forever and the check never fired. `test_no_getattr_default_hides_a_misspelled_model_field` caught it immediately. **That is the second time in one session that test has caught this exact pattern** (the first was `_src_reson` stamped as an ad-hoc attribute), which is a strong argument for the guard: a `getattr` with a default is indistinguishable from working code when the name is wrong. The fix tests the SAMPLE's own `channels`, a real field, at the point where the sample is actually in scope.

**Test:** `tests/test_krz_roundtrip.py::test_zone_pan_round_trips`, using three voices with incompatible filter types so `_fit_layers` cannot merge them — pan is per LAYER on the K2000, so a fused layer keeps only the first zone's pan and would have tested nothing. The first version of the fixture used five voices and silently exercised the fusion path instead.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
