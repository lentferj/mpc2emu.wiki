# §E4BZEROSUSRELEASE — a zero sustain encoded every release as an instant cut (2026-09-08)


**Status: FIXED in `writers/e4b_writer.py`, INFERRED, not hardware-confirmed.**
Bank and procedure ready: `docs/re_procedures/e4xt_zero_sustain_release.md`.

`rel_span` is the complement of the decay span, so at `env_sustain = 0` there is
nothing to traverse and `_env_span_rate(0, t)` returns **0 for any `t`** — a 5 s
release and a 5 ms release both encoded as rate 0, which the decay block
directly above documents as the **instant** rate and already floors against for
exactly this reason. Release had no such floor.

**Audible only when a key is lifted DURING the decay** of a percussive one-shot:
the envelope leaves the decay from wherever it sits and a rate-0 release drops
it to silence in one step. Held to the end of its own decay the voice is already
silent, which is why it hides — and why a probe that does not release mid-decay
measures nothing and reports a clean pass.

Reachable from every source that specifies a duration rather than a rate — SFZ
`ampeg_sustain=0`, XPM `VolumeSustain 0`, AKAI sustain 0 — since only
`e4b_parser` sets `release_rate_db_per_s`.

**The fix uses the full span as the reference distance.** The span is only a
reference for turning seconds into a slew rate, and at sustain 0 the note can be
released from anywhere up to full level, so the full span is the honest choice
and it makes the rate honour the requested seconds. Plus the decay's
minimum-audible floor.

**What is NOT established:** that the resulting duration is right. The
full-span reference is a model choice. Confirming the release now sounds does
not confirm its length — that needs a rate ladder against measured times, the
same missing measurement as the two-stage attack question in `TODO.md`.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
