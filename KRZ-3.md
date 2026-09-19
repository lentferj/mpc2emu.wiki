# §KRZ-CWM — Fidelity gaps found via ConvertWithMoss cross-reference (2026-07-22)


TODO item: *"KRZ: fidelity gaps found via ConvertWithMoss cross-reference"*.
Source: a full byte-level diff of ConvertWithMoss's KurzFiler-derived
`format/kurzweil/*.java` against `writers/krz_writer.py`. Ordered easiest-first.

**Update 2026-07-27 — PR #232 changes the "nothing to learn on the program
side" conclusion below.** At the time of the original 2026-07-22 diff, CWM's
KRZ writer only emitted a flat default program. [PR #232](
https://github.com/git-moss/ConvertWithMoss/pull/232) (merged) adds real
program-side modulation handling:

- **Velocity(AttVel=100)→cutoff on the F1 filter page**, read+write, claimed
  round-trip-verified against a real K2000-saved FM-bass program. Their depth
  scale: `MAX_VELOCITY_MODULATION_CENTS = 9600` (8 octaves) — a candidate
  value for our own still-blocked "Modulation routings" depth calibration
  (see `TODO.md`, filter Src2=`HOB0[7]`; our own unconfirmed estimate there
  is a *different* number, ±10800 ct, sourced from the general F-page
  Src-Depth range in the manual rather than measured). Worth a disk-save
  cross-check of both numbers before trusting either — **not wired into
  `krz_writer.py`**, since this needs our own hardware confirmation, and it's
  unclear from the PR description alone whether their "one F1 modulation
  source" model maps directly onto the *two* independent slots our own RE
  documented (Src1=`HOB0[5]`/depth`[6]` for ENV2, Src2=`HOB0[7]` for
  velocity/mod-wheel) or whether real K2000 programs only ever populate one
  of the two at a time in practice.
- **Envelope "unused stage" semantics**: a K2000 envelope stage with *both*
  zero time and zero level is unused on the device and holds the previous
  stage's level, rather than decaying to silence — CWM's reader was treating
  it literally and producing silent FM-bass conversions. **Checked against
  our own writer, not applicable:** `writers/krz_writer.py._env_time_byte`
  floors every written time byte at `3` (`max(3, ...)`), so `_fill_env` never
  emits a literal on-disk time of `0` — the ambiguous (0-time, 0-level) case
  this PR fixes can't occur in mpc2emu's own output. It matters to a *reader*
  of third-party KRZ programs, which mpc2emu didn't have at the time this
  note was written — see [§KRZ](KRZ)-READER below, which added exactly that.

  **UPDATE 2026-07-28: this bit us too, now that the reader exists.** A
  second CWM cross-check (post-#232 merge) found `krz_parser._decode_env`
  had the *exact same* bug the note above flagged as "not applicable" —
  applicable now that [§KRZ](KRZ)-READER shipped a real reader after this note was
  written, and apparently missed in that work. Confirmed against the local
  201-file corpus: **30.6% of 7228 voices** read `sustain==0.0` before the
  fix (silent/held-forever presets), dropping to 1.6% after — a much larger
  real-world impact than CWM's own "FM bass" framing suggested. Fixed the
  same way: `seg[6]==0 and seg[7]==0` (raw decay bytes) → `sustain=1.0`
  (holds at the attack peak) instead of the literal `level/peak=0`. New
  regression test `test_decode_env_unused_decay_stage_holds_peak` in
  `tests/test_krz_roundtrip.py`. Full writeup in `docs/KRZ_FORMAT.md` §4.4.
  Not yet hardware-confirmed on a real K2000/K2000R.

### 1. Per-sample gain (`Soundfilehead.volumeAdjust`) — DONE + HW-CONFIRMED (2026-07-23)

`volumeAdjust` (Soundfilehead byte 2) and `altVolumeAdjust` (byte 3) are signed
i8 in **0.5 dB steps** (−64.0…+63.5 dB — the MISC-page "Volume Adjust"). We used
to write `0`. Now applied in `writers/krz_writer.py`:

```python
def _vol_adjust_byte(volume_db: float) -> int:
    return max(-128, min(127, round(volume_db * 2)))   # 0.5 dB steps, signed i8
```

Gain is per-zone in our model (`ZoneMapping.volume`, dB) but the header field is
per-sample, so `write_krz` aggregates the **mean** volume of every zone referencing
a sample into `sample_gain_db[name]` and passes it to `_write_sample_object`, which
packs `_vol_adjust_byte(gain) & 0xFF` into both volumeAdjust and altVolumeAdjust.
The common MPC case is 1 zone : 1 sample (exact); a sample shared by zones at
different levels averages (lossy, rare). **0 dB → 0**, so unity samples are
byte-identical and the HW-verified filter floppies are untouched.

**HW-confirmed on the K2000R (2026-07-23).** `tests/re_banks/gen_volume_adjust_test.py`
builds a constant-pitch `VOLADJ` floppy: three key-blocks playing the *same* 240 Hz
sine at unison, differing only in zone volume (0/−6/−12 dB → bytes 0/−12/−24). On
hardware each block stepped down in loudness exactly as intended → the K2000 honours
the field and the 0.5 dB/step scale is correct. (An initial 0/−12/−24 dB build had a
silent −24 dB block = below monitor level, plus an octave-label mismatch — the K2000
calls MIDI 60 "C3", our `_note_name` calls it "C4"; display-only, no byte impact.)

### 2. Partial key-tracking in the keymap entry `tuning` — needs a test source

`_build_keymap_entries` writes a **constant** per-zone `tuning` = `100·(R_sample −
R_zone) + fine_tune`, i.e. it assumes 100 % chromatic tracking (the K2000 does the
per-key transpose itself). To honour a source `key_tracking` (0..1, where 1 =
normal, 0 = drum/fixed pitch), make the tuning per-key:

```python
# per key `note` in the zone, instead of a constant offset:
tuning = round((key_tracking - 1.0) * (note - R_sample) * 100) + fine_tune
# key_tracking == 1.0 -> constant fine_tune (today's behaviour); == 0.0 -> fixed pitch
```

*Blocked on:* an input path that actually carries keytrack ≠ 1 (XPM/SFZ). Add the
plumbing only alongside a real source + HW drum-map check. Beware the existing
hole-fill and up-pitch-ceiling logic operate on the *constant* assumption — a
fixed-pitch (keytrack 0) map has no up-pitch problem, so gate the ceiling cap off
when `key_tracking == 0`.

### 3. Native 8-level multi-table keymap — larger, weigh vs current splitting

The keymap `Level[8]` field can point the 8 dynamic levels (velocity `j·16…+15`)
at up to 8 distinct entry tables inside **one** keymap:

```
Level[j] = (8 - j)*2 + tableIndex_for_level_j * (num_entries * entry_size)
tables laid out after the header: numTables x (entriesPerVel+1) x entrySize
```

CWM builds these from source velocity zones (`KurzweilCreator.calcBandOverlap` /
`setTableIndexOfLevel`, sharing a table across levels with identical content).
Adopting it would let `_split_voice_by_velocity` fold velocity bands back into one
keymap + **one** layer, relieving the 32-layer cap and the "3 regular layers"
spread. *Trade-off:* our current per-band split-layer approach is HW-verified; the
multi-table form is not. Decision + HW confirm required before touching a working
path — keep as a design item, not a drive-by change.

**Read side done (2026-07-27, [§KRZ](KRZ)-READER below):** `parsers/krz_parser.py`
decodes native `Level[8]` multi-table keymaps (real third-party content uses
them — 15-30 keymaps in the local corpus, depending on how it's counted).
This item is about the *writer* still never emitting them; unaffected.

### 4. Stereo / multi-root sample objects — broader feature

We emit mono, single-`Soundfilehead` samples. The multi-header generalization
(also in `docs/KRZ_FORMAT.md` §3.1):

- `KSample.numHeaders = N − 1` (N headers); `flags` bit `0x01` = stereo, headers
  in L/R pairs, even index = left; keymap `subSample` references the **left** (odd:
  1,3,5…).
- each header's envelope offsets become `(numHeaders − 1 − i)·32 + 8` and `+6`
  (we hardcode `8`/`6`, valid only for the single/last header).

Gated behind general stereo support in the converter; HW confirm needed.

### 5. Doc-only reconciliations (no code change)

- **Object-type hash decode:** our unconditional `hash >> 10` mislabels objects
  with the `0x8000` bit clear (types > 42 use `hash >> 8`: 111 QA-bank / 112 song
  / 113 effect). We never emit them; only relevant if we add a reader. Documented
  in `docs/KRZ_FORMAT.md` §2.2.
- **Entry-index base:** CWM sounds entry `i` at MIDI note `i + 12` (`basePitch=0`,
  `BASE_NOTE=12`); we index entries by raw MIDI note. Ours is HW-confirmed to play
  correctly, so this only matters if an external reader (incl. CWM) reads our files
  — verify whether it sees our zones shifted +12 before assuming interop.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
