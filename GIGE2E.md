# §GIGE2E — GigaSampler end to end, over 146 real files (2026-08-09)


**Status: verified. `.gig` is no longer a declared gap in the release matrix.**

`.gig` had a matrix row and no fixture — "no local GigaSampler file" — so the
parser had unit coverage and the path from a real GIG to a written bank had
never been walked. `~/linuxsampler` holds **146** of them (1.4 GB), which
closes that.

### What was checked

| | |
|---|---|
| files parsed | **146 / 146**, no failures |
| totals | 151 presets, 910 samples, 2 698 zones |
| converted end to end | 12 files × 4 output formats = **48 conversions, 0 failures** |
| content preserved | key coverage identical in 11 of 12; the 12th is explained below |

Both extension cases occur — 117 `.gig` and 29 `.GIG` — and both work: the
registry holds `.gig` only, but `convert.py` lower-cases the suffix before the
lookup. Worth stating because it looked like a 20% gap until it was tested.

### The one difference, and why it is not a loss

KRZ reports FEWER zones than the source for several files (61 → 16, 61 → 7,
61 → 13). That is re-grouping, not loss: a KRZ keymap is 128 entries and
`krz_parser` merges contiguous runs of the same sample back into one zone, so
61 single-key zones over one sample come back as a handful of ranges. **Key
coverage is identical**, which is the measure that matters — comparing zone
counts alone would have raised a false alarm here, and did until coverage was
checked.

One file gains keys (60 → 128). That is the documented keymap gap-fill:
`krz_writer` fills holes because a hole locks the K2000 up on Master→Delete,
and the trade-off is recorded in `TODO.md`.

### Fixture selection

The matrix picks its GIG **by rule** — the smallest file carrying at least 5
samples and 5 zones — rather than by name, so the cell does not depend on one
library staying where it is, and no commercial filename enters a tracked file.

### MPC60 closed too, the same day (2026-08-09)

`.set` and `.img (MPC60)` were the last two declared gaps, and for the same
reason as GIG: every local SET was a **720K-truncated** copy that the parser
correctly refuses, so the intact path had never run. Two archives of intact
**800K** disks (819 200 bytes exactly) closed it:

| | |
|---|---|
| disks parsed | **34 / 34** |
| totals | 34 presets, 664 samples, 459+205 zones, 40 kHz throughout |
| end to end | 4 disks × 4 targets, key coverage preserved |

The fixture filters on the 819 200-byte size on purpose. Emptying `NO_FIXTURE`
re-activated a legacy line that pointed `.img (MPC60)` at the old truncated
copies and silently overwrote the intact fixture — four green cells became
four red ones, and the cause was a fixture-selection line rather than any
parser. That line is gone; the size filter is what stops it recurring.

**Nothing is now marked "no fixture".** The remaining honesty about coverage
is elsewhere: `.sf2` and `.exs` are synthesised, and axis C does not cross the
sub-options of the flags it drives.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
