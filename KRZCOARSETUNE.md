# §KRZCOARSETUNE — `zone.coarse_tune` reached the E4B and AKAI writers but never the K2000 one (2026-08-31)


**Found while chasing the reference preset's vibrato, not by looking for it.**
k2kremote's isolated-layer capture (Layer 2 alone, no other layer sounding)
still showed the same huge, unmeasurable pitch deviation as the unisolated
capture -- ruling out layer contamination/beating as the cause, and leaving
"something about this specific layer's own content, not a modulation-routing
parameter" as the live hypothesis. Reading the reference preset's AKAI source directly
(`MXS3.hda` via this project's own `akai_image_parser`) to check exactly
that: the surviving vibrato'd keygroup covering note 48 (`sample A`, root 48)
carries `coarse_tune=12` -- a full OCTAVE of AKAI TUNE (keygroup+zone TUNE
combined, correctly read by `akai_s3000_parser.py` since the 2026-08-23
[§AKAITUNEREAD](AKAITUNEREAD) fix: AKAI TUNE is 1/256-semitone units, split here into whole
semitones (`coarse_tune`) and the sub-100-cent remainder (`fine_tune`)).

**`writers/krz_writer.py` never read `zone.coarse_tune` at all** -- confirmed
by grep, zero matches in the whole file before this fix. Only `fine_tune`
(by construction always in roughly -99..+99 cents) reached the K2000 keymap
entry's tuning field. `writers/e4b_writer.py` (`_zone_entry`) and
`writers/akai_s3000_writer.py` both already read `coarse_tune` correctly;
the K2000 path is the one writer that silently dropped it. Any source zone
whose tuning exceeds the +/-100-cent range that fits in `fine_tune` alone --
which a full-octave AKAI TUNE correction like this one does by construction
-- was written to K2000 output with WHOLE SEMITONES of its intended pitch
correction missing. the reference preset's Layer 2 specifically: a full octave.

**Whether this explains the vibrato-depth measurement itself is NOT yet
established.** LFO-to-pitch modulation is proportional (cents), so a static
octave error should not, on its own, change a correctly-measured cents
figure -- the mechanism connecting the two, if there is one, is more likely
that a wrong-octave carrier throws off whatever frequency-domain assumptions
the sideband tool's harmonic-neighbour band-selection makes (which is
exactly the shape of the tool's own refusal: a required integration band
reaching an unexpected neighbouring harmonic). Not confirmed either way --
this is a real, independently-worth-fixing bug regardless of whether it
turns out to be the reference preset answer, and the next hardware step (does note
48 actually sound an octave low on the currently-loaded, unfixed build) is
what will show whether the two are connected.

**The fix.** `_krz_write_keymap` (name approximate -- the zone-to-keymap-entry
loop in `writers/krz_writer.py`): `tuning` now includes
`zone.coarse_tune * 100`; the up-pitch ceiling check (which must stay
consistent with whatever `tuning` actually contains, per its own existing
`r_zone`-not-`r_sample` reasoning) evaluates against `r_zone - coarse_tune`
rather than bare `r_zone`, since a positive `coarse_tune` uses exactly as
much up-pitch headroom as lowering the effective root by the same amount
would. One unrelated heuristic ceiling estimate elsewhere in the same file
(the velocity-stack-overflow probe, `_compute_max_pitch` call near line
1674) was NOT touched -- it only estimates whether a fusion heuristic should
fire, not a value written to hardware, and folding `coarse_tune` in there
too is a separate, lower-stakes cleanup if anyone gets to it.

**Second half, found the same morning: the resample-headroom step had the identical gap.** `convert.py`'s KRZ headroom-aware downsample step (decides how far a sample can shrink while still being able to pitch UP cleanly to whatever key a zone needs) computed its required headroom from `hi_key - root_note` alone -- the exact same omission as the keymap-tuning bug, in a different function. For the reference preset's `sample A` (zone hi_key 59, root 48, coarse_tune 12): the old code budgeted `59-48=11` semitones of headroom and resampled to 25427 Hz -- enough for 11 semitones, nowhere near the real 23 the zone needs once coarse_tune is included. That undersized resample is why the FIRST coarse_tune fix (the keymap-tuning half, above) still left note 48 hitting the up-pitch ceiling at key 37: the ceiling was correctly computed from the sample's actual rate, but the rate itself was wrong going in.

Fixed the same way: extracted the per-sample headroom computation into `krz_needed_up_semitones(bank)` (`convert.py`, module-level, was inline in `main()`) so it could be unit-tested, and added `+ zone.coarse_tune` to the per-zone need, taking the worst case across all zones sharing a sample. Verified the refactor is behaviour-preserving (rebuilt the reference preset before/after, byte-identical output) before trusting the fix's own effect. With the fix, `sample A` resamples to 24000 Hz (the project's own KRZ rate floor) instead of 25427 Hz, giving ~24 semitones of true headroom -- computed to fully cover note 48 (ceiling lands at key 48, exactly matching where the zone's own +12-semitone-shifted note 48 sits) where the tuning-only fix alone left it clamped at key 37.

**Tests**, `tests/test_convert_resample_headroom.py` (new file): 5 tests on `krz_needed_up_semitones` directly -- coarse_tune included, coarse_tune=0 matches old behaviour, worst-case-across-zones for a shared sample, a zone referencing a missing sample is ignored rather than crashing, and `root_key=0` (the "use the sample's own root" default) still works. Confirmed to fail on revert (import error, since the function is new -- the refactor and the fix shipped together).

**Hardware-confirmed, 2026-08-31 late morning: note 48 measures clean for the first time all night.** `carrier 260.78 Hz, mod 3.79 Hz, rms 9.66+/-0.73 ct, peak-sine 13.66ct, C/N 116.6dB, contained 100%` -- a clean octave-up carrier (confirming the ceiling is now fully cleared) and a peak-sine figure matching the programmed Depth=13ct within the measurement's own uncertainty. Both coarse_tune fixes are real and correct. **What they do NOT explain: note 30, same zone, same fixes, still fails identically to before.** A "root-vs-transposed" hypothesis was raised and briefly confirmed on synthetic material -- then WITHDRAWN the same day as its own analysis-window artifact; see [§KRZROOTLFO](KRZROOTLFO) below. Note 30's own refusal is unexplained again, and whether it is real or another analysis artifact has not yet been checked with the same rigor.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
