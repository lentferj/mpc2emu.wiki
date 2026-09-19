# §AKAIRATEQUANT — sample-header byte 0x01 selects the playback rate; SSRATE is descriptive only (2026-08-18, CONFIRMED — FIXED)


**Round 1, measured by s3ked on the S3000XL** (RATECAL, fingerprint OK on all
four, `SSRATE` read back correctly off every resident header):

```
stored   f0 measured   implied playback rate
44100      300.0 Hz    44100      HONOURED
22050      300.0 Hz    22050      HONOURED
11025      600.0 Hz    22050      x2 fast
32000      413.4 Hz    44100      x1.378
```

**This is NOT [§E4BRATE](E4BRATE).** There, playback is always 44100 and a 22050 sample comes
out an octave sharp. Here 22050 is dead on. The stored field is honoured for the
supported rates and something else happens for the rest.

### Two models fit those four points equally well

**A — `h[0x01]` is the playback-rate selector**, 0 = 22050, 1 = 44100, and
`SSRATE` at `0x8a` is descriptive only. `build_sample` writes that byte itself:

```python
# bandwidth: 0 = 10 kHz, 1 = 20 kHz. Anything at or above 30 kHz is
# full-bandwidth material.
h[0x01] = 1 if sd.sample_rate >= 30000 else 0
```

11025 → flag 0 → 22050 (×2). 32000 → flag 1 → 44100 (×1.378). Both exact.

**B — the machine reads `SSRATE` and quantises to a supported neighbour** ("next
one up"), which gives the identical four numbers.

### Why the difference matters more than a bench curiosity

Under **A the threshold is arbitrary and ours** — 30000 is a number that exists
only in our source file — and **nothing in the pipeline forces an AKAI sample to a
supported rate.** `build_sample` writes `sd.sample_rate` verbatim; `convert.py`
resamples only under `--max-sample-rate` or the KRZ-specific headroom path. So a
48 kHz source, which is most modern material, gets flag 1 and plays at 44100:
**147 cents flat, silently.** Under B the machine's own choice would be sane.

### CONFIRMED IN RAM, both directions, no disc needed

s3ked wrote byte 0x01 over SysEx on a **resident** sample, leaving SSRATE
untouched (it read 44100 / 22050 correctly throughout), and measured:

```
SSRATE 44100, byte 0x01 = 1  ->  300.0 Hz   baseline
SSRATE 44100, byte 0x01 = 0  ->  150.0 Hz   half speed
SSRATE 22050, byte 0x01 = 0  ->  300.0 Hz   baseline
SSRATE 22050, byte 0x01 = 1  ->  600.0 Hz   double speed
```

Model A confirmed, model B withdrawn. **The whole question was settled in twenty
minutes because the field is writable** — the disc had been built and never
needed to leave the desk.

**The transferable rule:** if a hypothesis is about a FIELD the protocol can
write, build the contradiction in the machine rather than on the medium. It is
faster, it is reversible, and control and test share every other condition
exactly. A disc is only necessary when the thing under test is the DATA itself,
or when the question is about what LOADING does.

### The field is one bit, and the machine does not validate it

Enum probe on a resident sample, values 0–7 and 255:

```
wrote   reads   f0        plays
    0       0   150.0 Hz  22050        even -> 22050
    1       1   300.0 Hz  44100        odd  -> 44100
    2       2   150.0 Hz  22050
    3       3   300.0 Hz  44100
  ...
  255     255   300.0 Hz  44100
```

**Rate follows bit 0 and nothing else.** No third rate, no silence, no hang, and
identical level (−15.8 dBFS) at every value, so nothing else in the sample path
reads the other seven bits either. **The supported set is exactly
{22050, 44100}.**

**255 was stored verbatim and read back as 255** — no clamp, no wrap, no error.
So on this machine *acceptance is not validation*, and a value reading back
correctly proves storage and says nothing about meaning. This is the second
instance from a different field (PMCHAN 22 was stored verbatim and clamped in
use), which makes it a property of the machine rather than a quirk of one byte.

### THE FIX, applied

* `writers/akai_s3000_writer.py` — `AKAI_PLAYBACK_RATES = (22050, 44100)`,
  `akai_target_rate()`, `akai_playback_rate()`. Byte 0x01 is now derived from the
  rate the audio **actually is**; the 30000 threshold is gone. `build_sample`
  warns, naming both supported rates, if handed anything else — it does not
  resample, because that is a processor's job and doing it there would hide the
  change from `--dry-run` and from the size accounting.
* `convert.py` — an AKAI playback-rate snap before the writer, running **after**
  `--max-sample-rate` and the vintage `--resample` profiles so a user's explicit
  choice is honoured first and only then made playable.

Verified end to end: a 48 kHz source now reports
`'tone48': 48000 -> 44100 Hz (unresampled it would sound -147 cents)` and writes
`SSRATE 44100, byte 0x01 = 1`. Full suite 417 passed.

`akai_target_rate` deliberately is **not** "nearest": nearest sends 32000 down to
22050 and lowpasses it to 11 kHz. Up to 44100 above 22050, 22050 at or below, so
no bandwidth the machine could have played is discarded and a low-rate sample is
not inflated fourfold on a 32 MB machine.

### The experiment that would have separated them (round-2 disc, superseded)

Round 1 never contradicted the two fields. Round 2 does:

```
F1 SR22050  PRGNUM 108  flag forced 1   A -> 600.0 Hz   B -> 300.0 Hz
F0 SR44100  PRGNUM 109  flag forced 0   A -> 150.0 Hz   B -> 300.0 Hz
```

An octave apart under A, identical under B. Corroborated by straddling **our**
threshold, which the machine has no reason to know about:

```
RATE 29999  flag 0   A -> 220.5 Hz    an octave of pitch across
RATE 30001  flag 1   A -> 441.0 Hz    2 Hz of stored rate
```

plus `48000` (the practical case, A → 275.6 Hz) and `16000`. The flag is patched
**after** `build_sample` rather than through a new argument, so the eight control
cases keep computing it exactly as production does.

**Read the measured f0 for 108/109, not `--check`'s verdict line** — it phrases
everything as honoured/not-honoured against `SSRATE`, which is the right question
for the other eight and the wrong one for those two.

### If A is confirmed

`build_sample` must stop writing an arbitrary threshold into a field that selects
playback rate. The fix is a real decision, not a constant: either resample to the
nearest supported rate at write time (correct pitch, costs a resample), or refuse
and warn. Either way `--max-sample-rate` stops being optional for AKAI output.

**Not yet checked:** whether `h[0x01]` also does what its comment says — a
bandwidth/anti-alias setting — in which case it is doing both jobs and the two
cannot be separated by choosing a different value.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
