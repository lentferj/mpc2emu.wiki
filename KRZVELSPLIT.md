# §KRZVELSPLIT — a pure velocity split has nothing for disjoint-fuse to fuse (2026-08-30)


Full writeup in `TODO.md` under the same tag.

The K2000's 3-layer default guard (`_fit_layers`, `writers/krz_writer.py`)
only fuses voices that are DISJOINT in key range — correct for a spread-out
drum kit, but a pure velocity split (every layer sharing one key region,
distinguished only by velocity, e.g. an AKAI keygroup's soft/hard dynamic
layers) has no disjoint pair to offer it, so it fell through unchanged to
becoming a >3-layer "drum program" — silent except on the drum channel.
Added `_group_overlapping()` (union-find on the same disjoint check) and
`_thin_velocity_voices()` (reuses `zone_reducer._thin_and_redistribute`, the
same primitive `--reduce-velocity-layers` already uses) as a second reduction
axis, applied only when what survives disjoint fusion is a single overlapping
cluster — a real drum kit surviving as several small clusters is left alone,
deliberately, to avoid thinning per-pad velocity layers nobody asked to have
touched. HW-confirmed 2026-08-30: the motivating patches (preset 4, split patch 3
E on the AKAI->KRZ route) went from unplayable-except-on-drum-channel to
matching the pre-regression build's own behaviour exactly.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
