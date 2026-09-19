# §E4BLEVEL — Amp-envelope sustain LEVEL byte is exponential/dB-law on real hardware — WRITER FIXED + HW-CONFIRMED (2026-07-28)


**Context:** while building the [§E4BREAD2](E4BREAD2) listen-control bank above, a
second calibration reference preset ("SIMPLE REF") was included: an
ordinary envelope through the normal write path, `Envelope(attack=0.5,
decay=2.0, sustain=0.5, release=1.0)`. `models/common.py:env_level_to_byte`
encodes the 0.5 sustain fraction **linearly**: `pct=50 -> round(50*127/100)
= byte 64`, and the parser's inverse (`env_byte_to_level`) reads byte 64
back as `0.504` — self-consistent in software, confirmed by round-tripping
the written file through `parse_e4b` before the hardware test.

**Symptom (hardware-observed):** on a real E4XT, this preset's sustained
portion (after the 0.5s attack, in the middle of the 2s decay-then-hold) was
audible but far quieter than "half volume" — the listener had to raise the
E4XT's own output volume knob from ~45% to 100% (more than doubling the
gain) to hear the sustain clearly. A linear amplitude ratio of 0.5 is only
about −6 dB, which should not require anywhere near a 2x+ gain boost to
become clearly audible.

**Hypothesis:** the EOS envelope LEVEL byte (0-127, used for every
non-terminal stage target — Decay1's level *as read by the old, pre-E4BREAD2
parser*, and both Decay1/Decay2 sustain targets under the new one) likely
does not map linearly onto output amplitude the way `env_level_to_byte`
assumes. Plausible explanations, most likely first:
  - The byte feeds an exponential/dB-law VCA stage internally (common in
    envelope-generator hardware — a linear control value produces an
    exponential *voltage* response), so "50% of the level byte range" is a
    much larger attenuation in dB than 50% of linear amplitude would be.
  - The level scale is itself already a dB or other non-linear percentage
    in the EOS UI, and `env_level_to_byte`'s straight `pct * 127/100` is
    the wrong codec for anything except the two endpoints (0% and 100%,
    which are unaffected either way — this is why every other envelope
    stage in the writer that targets "full" or "silence" is unaffected;
    only genuine partial-sustain presets would sound wrong).

**Scope:** every E4B preset mpc2emu writes with a sustain level strictly
between 0% and 100% is potentially affected — this is a writer-side
calibration gap, independent of the [§E4BREAD2](E4BREAD2) parser fix above (which reads
existing third-party bytes; this is about what byte value we *write* for a
given intended sustain fraction). Filter-envelope sustain uses the same
`_fenv_level` codec and would carry the same risk if `filter_env_amount` is
ever turned up (currently written inert/amount-0 by default, so not
audible today, but the byte would still be wrong if that changes).

**MEASURED 2026-07-28.** Live SysEx parameter-edit automation was tried
first (`tests/re_banks/run_amp_level_cal_sweep.py`, via the sibling
`../eosed` project) and abandoned after three rounds of incoherent,
non-monotonic results plus one device crash — see the "live automation"
TODO entry and `../eosed/docs/RESOLUTION_NOTES.md` §14/§15. Switched to
a **file-based bank** instead: `tests/re_banks/gen_amp_level_cal.py` builds
`AMPLVLCAL.E4B`, one preset with 9 voices, each covering exactly one key
(MIDI 48-56) with `Envelope(attack=0.01, decay=0.15, sustain=i/8, release=
0.3)` for `i=0..8` — i.e. the *normal* write path (same mechanism that
already HW-confirmed the [§E4BREAD2](E4BREAD2) fix cleanly, no live parameter edits at
all). Loaded via a ZuluSCSI CD image exactly like the [§E4BREAD2](E4BREAD2) listen
bank; played back with plain Note On/Off (`tests/re_banks/
play_amp_level_cal_notes.py`, MIDI only, no SysEx) while recording
`system:capture_15/16` (the E4XT's audio-in feed) via `ffmpeg -f jack`.

Measured plateau level per note, in dB relative to that note's own attack
peak (`analyze_envelope_recording.py --mode level --fixed-hold 2.3` — the
`--fixed-hold` option was added because the quiet notes fall below the
note-segmenter's gate before the actual note-off, so the plateau window
must be taken from a known fixed duration after the peak, not from the
gate-detected region end):

First pass used broadband RMS and pinned the bottom 3 points (0/12.5/25%)
at an identical -55.4 dB floor — re-checked by re-recording the same bank
at 75% hardware output volume (up from ~50%): the low points got **more**
negative (-67.7 dB), not less, which is the signature of a fixed recording
noise floor (interface self-noise) becoming relatively quieter as the
signal-carrying peak grows with output volume — i.e. those 3 points were
below the recording chain's broadband noise floor, not real measurements,
and the volume knob can't fix that (broadband noise floor is independent
of it, self-normalized dB-to-peak measurement cancels out any actual gain
change).

**Fixed by switching to a narrowband measurement** at the test tone's own
220 Hz (`analyze envelope via FFT bandpass ±15 Hz around 220 Hz`, using a
long ~1.9s window for good frequency resolution, referenced against the
100%-target note's own plateau rather than each note's short attack
transient) — this rejects broadband hiss outside the tone's own frequency
and recovered clean, monotonic data all the way down to 0%:

| target% | measured dB | measured% (linear) |
|--------:|------------:|--------------------:|
|     0.0 |     -99.73  |  0.001 |
|    12.5 |     -90.27  |  0.003 |
|    25.0 |     -70.61  |  0.029 |
|    37.5 |     -58.55  |  0.118 |
|    50.0 |     -46.49  |  0.474 |
|    62.5 |     -35.20  |  1.737 |
|    75.0 |     -23.11  |  6.992 |
|    87.5 |     -10.22  | 30.847 |
|   100.0 |       0.00  |100.000 (reference) |

All 9 points fit a straight line in dB (i.e. the byte really is
exponential/dB-law in amplitude, confirming the hypothesis above)
extremely well:

**`measured_dB ≈ 1.010 × target_pct − 98.74`** (least-squares fit over all
9 points, `R² = 0.996`; fitting only the 25-100% subset tightens further
to `dB ≈ 0.948×pct − 94.15`, `R² = 0.9996` — both describe essentially the
same curve, and either is usable for a fix). This **supersedes** the
first-pass partial fit above (`0.846×pct − 84.13`) — same shape, corrected
slope/intercept now that the low end is real data instead of noise floor.

**Implied fix**, not yet applied — inverting the fit to solve for the byte
value (0-100 sustain%) that a **linear** intended amplitude fraction
`frac` (0.0-1.0) should actually be written as:
`sustain_pct = (20*log10(frac) + 98.74) / 1.010`. Sanity check: `frac=1.0`
→ 100.0% (exact, by construction — it's the reference point);
**`frac=0.5` → 92.9%** (not 50% — confirms the "half volume" bug's
magnitude: to sound like true half-amplitude, the written byte needs to be
~93%, not 50%); `frac=0.1` (−20 dB) → 78.0%; `frac=0.01` (−40 dB) → 58.2%.
This would replace `env_level_to_byte`/`env_byte_to_level` in
`models/common.py` for the **amplitude-envelope sustain field only** — NOT
the rate fields (already separately calibrated and confirmed correct), and
NOT necessarily the filter-envelope sustain (same codec today, but filter
env is written inert/amount-0 by default — needs its own decision, see
Scope above).

**Not yet decided: whether/how to apply this to the parser too.** The
writer-fix question (what byte to WRITE for an intended fraction) is
separate from whether the PARSER's `env_byte_to_level` (used to interpret
third-party E4B files' *existing* sustain bytes) should also switch to this
curve — that would change how mpc2emu interprets every third-party preset's
sustain level, a much bigger blast radius than fixing our own writer.
Needs a decision before implementing, not just a formula.

**HARDWARE-CONFIRMED 2026-07-28.** `models/common.py:env_sustain_to_byte()`
implements the inverted-fit formula above (both endpoints special-cased to
exact byte 0/127); `writers/e4b_writer.py`'s amp-envelope sustain encoding
now calls it. Built `tests/re_banks/gen_hw_confirm_batch.py` ->
`HWCONFIRM.E4B`, 5 keys (48-52) at sustain 0/25/50/75/100% through the
*normal* (now-fixed) writer path, played and recorded on the real E4XT,
narrowband-measured against the 100% key's own plateau:

| target% | measured% |
|--------:|----------:|
|     0.0 |      0.0  |
|    25.0 |     22.7  |
|    50.0 |     45.6  |
|    75.0 |     67.3  |
|   100.0 |    100.0  |

Approximately linear, night-and-day from the pre-fix measurement (a
"linear 50%" target used to measure at 0.47% actual amplitude — see the
measurement above). Small residual deviations (25→22.7, 50→45.6, 75→67.3,
all slightly under target) are consistent with the calibration curve's own
~2 dB fit residual, not evidence the fix is broken. Writer-side fix closed;
the parser-scope and filter-envelope-scope questions above remain open by
deliberate choice, not oversight.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
