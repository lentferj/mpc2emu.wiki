# §KRZDBLZERO — two consecutive null release stages loop the envelope back to Att1 (2026-08-27)


**Cited by `writers/krz_writer.py::_fill_env` since 2026-08-27 and never given a heading here** — one of two dangling citations `test_citations_resolve.py` has been failing on ever since. Written up now from the code comment that is its only record, plus what the later [§KRZENVLOOP](KRZENVLOOP) work established about the same bytes.

**The finding, as recorded on the bench.** A release shaped `[(rel, 0), (0.0, 0)]` gives Rel2 a time AND level of both zero, immediately followed by Rel3 which is always `(0.0, 0)`. The K2000 reads that as **two consecutive null stages** and responds by looping the whole envelope back to Att1 while the key is still held, repeating every ~`rel` seconds, instead of holding at silence.

**Why the shipped shape never hits it.** The validated two-leg release gives its own Rel2 a real nonzero TIME (`rel * (1 - _REL1_TIME_FRAC)`) even though its level is 0, so Rel3 is the only genuine `(0, 0)` stage. When [§KRZRELKNEE](KRZRELKNEE) later added the low-sustain branch (both legs aimed at silence rather than one at the knee), it deliberately kept the same 80/20 time split for this reason — "one zero-zero stage, not two" — rather than collapsing to the simpler `[(rel, 0), (0.0, 0)]`.

**Relationship to [§KRZENVLOOP](KRZENVLOOP), which is the part that needs stating plainly.** [§KRZENVLOOP](KRZENVLOOP) (2026-08-31) found that `_fill_env` had the ENV segment's byte layout wrong: byte 0 is a loop flag, not Att1's time, and the pairs are `(level, time)` not `(time, level)`. Because `_env_time_byte` floors at raw value 3, that bug wrote a literal 3 into the loop-flag byte on nearly every short-attack envelope — an active loop back to Att3 — which produced exactly the symptom described above: the envelope re-cycling while the key is held. **So the observed behaviour is real and was correctly recorded, but the mechanism attributed to it here (a rule about consecutive null stages) is very likely wrong**; both shapes tested on the bench that day would have carried the same accidental loop byte, and the one that "worked" differed for an unrelated reason. This has not been re-tested since the byte-layout fix landed.

**What to do about it.** Nothing, for now, and deliberately: the existing two-leg shape avoids the pattern by construction, costs nothing, and is independently validated by ear (AlphaPad #200). Removing the avoidance on the strength of a mechanism that is now doubtful would be trading a working shape for an untested one. The right resolution is a cheap re-test on the corrected writer — write `[(rel, 0), (0.0, 0)]` with the loop byte verified 0 and see whether the re-cycle appears — and until that is run, this section stands as "symptom real, mechanism unconfirmed, mitigation retained".

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
