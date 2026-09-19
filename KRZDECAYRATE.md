# §KRZDECAYRATE — REFUTED: the K2000 decay field is a time to the target after all, and the real defect is the LEVEL (2026-08-31)

> **This finding was withdrawn.** It is kept for the trace of how it was reached and why it failed; do not build on it.


**STATUS: REFUTED ON HARDWARE AND FULLY REVERTED. The hypothesis in this section is WRONG** -- kept because the investigation that produced it corrected two other things that matter, and because the near-miss is worth the record. The discriminator ran (k2kremote, K2000R, Layer 2 solo, Att1 0, Dec1 5.10s @ 50%, note 48 vel 127, 9s hold, verified MIDI timing) and came back **decisively for the OLD reading**: the level falls steadily then goes flat, reaching within 0.5dB of its plateau at t+4.97s against a programmed 5.10s -- a ~1% match, not the 16x miss a rate law would give (which predicted the target at 0.30s; at 0.30s the level was still ~-16dB and visibly falling). `krz_writer`'s original comment -- "the DECAY deliberately gets no such field: it ends at the sustain level, which both machines agree on, so its seconds are sound" -- was right. Both the `_fill_env` and `_decode_env` changes were reverted in full.

**The guard is the point.** The change was marked NOT-YET-CONFIRMED in the code before any build was made, on the explicit grounds that `_decode_env` had been changed to match `_fill_env` and the two were therefore exact inverses that would agree with each other whether or not the machine agreed with either -- [§KRZENVDEPTH2](KRZENVDEPTH2)'s lesson ("reader and writer were exact inverses and 433 tests saw nothing -- self-consistency is not correctness") applied prospectively rather than in hindsight. A green round-trip suite was produced by a wrong theory, exactly as predicted, and no hardware time or card swap was spent on it.

**Original status line, for the trace:** implemented in code, NOT confirmed on hardware; do not ship a build until the discriminator comes back positive. The round-trip tests passing is not evidence — `_decode_env` was changed to match `_fill_env`, so reader and writer are exact inverses and would agree with each other whether or not the machine agrees with either. [§KRZENVDEPTH2](KRZENVDEPTH2) records this project doing exactly that once already ("reader and writer were exact inverses and 433 tests saw nothing — self-consistency is not correctness").

**Found chasing Jan's report that "the sustain on the original seems louder and more prominent."**

**First, a reasoning error it exposed, which matters independently.** Two standing findings — [§KRZENVLOOP](KRZENVLOOP)'s "Dec1→Rel1→Rel2→Rel3 advance regardless of note-off" mechanism, and the separate "K2000 sustain does not hold" row — had **both been measured on Layer 1 only**: the choke click, whose envelope is designed to reach silence in 0.24 s and would therefore look identical whether either claim were true or false. Neither had ever been tested on a sustaining layer. Testing Layer 2 (k2kremote, isolated, 18 s hold, verified MIDI timing) gave the opposite answer: the level settles by ~3 s and holds **flat for the remaining 15 s**, straight through 5.1 s and 10.3 s, with no change across note-off. **The release stages do not run while a note is held, and [§KRZENVLOOP](KRZENVLOOP)'s mechanism does not generalise beyond the click layer.** Both prior findings are scoped to Layer 1 and should not be cited for anything else.

**What is actually wrong is the decay RATE.** Same note, both machines:

| | rate over the decay | floor | when it gets there |
|---|---|---|---|
| AKAI (s3ked, 12 s hold, repeat sd 0.01-0.04 dB) | **5.09 dB/s** | −47 dB vs peak | flat from 6 s to 11.5 s |
| K2000 v10 (k2kremote, hotter capture vs a measured silence floor) | **~17.0 dB/s** | reaches the noise floor | ~3 s, and stays there |

The K2000 capture was re-run at velocity 127 against 6 s of recorded silence at identical gain: from 3 s on, the signal sits 0.2-1.0 dB above the silence floor and at two points *below* it. **There is no audible sustain on Layer 2 at all** — the earlier 0.8 %-of-peak reading, which happened to match a correct-conversion prediction to within 2 dB, was room noise. That coincidence is worth recording as a near-miss: it would have been read as confirmation.

**The hypothesis.** The K2000 is already known to be a RATE machine for its RELEASE — the displayed time is seconds to cross a fixed ~99.37 dB span, not seconds to reach the target ([§CORPUSRT](CORPUSRT), `KRZ_RELEASE_SPAN_DB`), and `_fill_env` has written the release that way since 2026-08-25. The decay was deliberately left as a plain duration, and the code said why: *"The DECAY deliberately gets no such field: it ends at the sustain level, which both machines agree on, so its seconds are sound."* That reasoning assumes the decay field means seconds-to-target. If it is the same rate field one stage over, the assumption is wrong. For the reference preset's Layer 2 (Dec1 written 5.10 s to a 3 % sustain):

    time-to-target reading:   5.97 dB/s, target reached at 5.10 s
    rate reading:            19.48 dB/s, target reached at 1.56 s
    measured:               ~17.0 dB/s

**Blast radius, from the local corpus** (52 readable KRZ files, 567 voices, 378 with a real decay): the error is `span / travel`, so it is worst for shallow decays — **median 3.26x too fast, 58.2 % of decays more than 2x too fast, 19.0 % more than 5x.** It applies to every K2000 amp *and* filter envelope this project has ever written, and — because `_decode_env` had the same reading — to every K2000 source it has ever read.

**The discriminator, not yet run.** On the K2000R: Layer 2 (its sample sustains strongly, so the envelope is what is visible), Att1 0, Dec1 time 5.0 s at level 50 % (−6 dB), hold and time the crossing. Time-to-target predicts −6 dB at **5.0 s**; rate predicts it at **0.30 s**. 16x apart, both far above any noise floor. The same capture also settles an open question of s3ked's for free — whether K2000 segments fall linearly in amplitude or in dB — since a constant dB/s and an accelerating dB/s are distinguishable in one trace.

**Implemented, pending that result.** `_fill_env` derives a rate (preferring the model's carried `decay_rate_db_per_s`, which the AKAI reader already sets, else `travel / seconds`) and writes `span / rate`. For the reference preset's Layer 2 that is 17.0 s on the wire, giving an effective 5.85 dB/s against the AKAI's own 5.79 dB/s — 0.9 %. `_decode_env` mirrors it and now carries `decay_rate_db_per_s` out, for the same reason the release's rate is carried: a decay to full sustain has zero travel and its seconds are unrecoverable from the byte.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
