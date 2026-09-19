# §WAVFMT — `load_wav` rejected every WAV that is not format code 0x0001 (FIXED 2026-08-02)


Found while checking ConvertWithMoss `8dcb97cb` (WAV files carrying an Ogg
stream) for relevance. That specific case is niche for us, but the check
exposed a much broader one underneath it.

`parsers/xpm_parser.py::load_wav` decodes through the stdlib `wave` module,
which accepts **only** `WAVE_FORMAT_PCM` (`0x0001`) and raises
`unknown format: N` for anything else. The exception is caught and turned into

```
  [ERROR] Could not load WAV <path>: unknown format: 3
```

and the sample is dropped. The failure is at least loud and names the file —
no silent corruption — but these are not exotic files:

| code | meaning | how common |
|---|---|---|
| `0x0003` | IEEE float (32/64-bit) | **ordinary DAW export**; confirmed on a real 2ch/48 kHz/32-bit file in `~/Dokumente/New Project/Audio/` |
| `0xFFFE` | `WAVE_FORMAT_EXTENSIBLE` | the standard way to write 24-bit and >2-channel WAV; the real format code sits in the `SubFormat` GUID |
| `0x674F`–`0x6751`, `0x676F`–`0x6771` | Ogg Vorbis in WAV | niche (FL Studio DirectWave packs) — CWM's actual commit |

A local scan of 496 `.wav` files found 493 plain PCM and one real float file,
so this is not currently biting a corpus we convert often. It would bite the
moment someone builds a bank straight from DAW-exported material, which is a
normal workflow.

### Fix strategy

Do **not** reach for a dependency. `load_wav` already reads the whole file
into `raw_file` for the `smpl` chunk, so the `fmt ` chunk is right there:
parse it directly instead of delegating the container walk to `wave`.

1. Read `fmt `: `wFormatTag`, `nChannels`, `nSamplesPerSec`, `wBitsPerSample`.
2. If `wFormatTag == 0xFFFE`, the effective code is the first two bytes of the
   `SubFormat` GUID in the chunk extension — resolve it and continue as that
   code. This alone fixes most 24-bit files.
3. `0x0001` → the existing 8/16/24-bit paths, unchanged.
4. `0x0003` → float32 (or float64) to int16: scale by 32767 with a clamp,
   since float WAVs legitimately exceed ±1.0 and a bare cast would wrap.
5. Anything else, Ogg codes included → keep today's named `[ERROR]`. Failing
   clearly beats mis-reading; CWM took the same line, accepting only a data
   chunk that really begins with an `OggS` page.

Worth keeping the 16-bit-only contract at the `SampleData` boundary — the
conversion belongs in the loader, next to `_convert_24_to_16`, not in the
writers.

### What was implemented (2026-08-02)

`_parse_wav_chunks()` walks the RIFF chunks directly and `load_wav` dispatches
on the resulting code; `import wave` is gone from the parser. Float PCM is
converted by `_float_to_int16()`. Covered by `tests/test_wav_formats.py`
(15 assertions).

Three things the implementation turned up that the plan did not anticipate:

- **The stdlib module was also truncating ordinary PCM files.** `wave` clamps
  its reads to the **RIFF size field**, and real MPC exports understate it —
  in `~/temp/SamplerExports` the field is 556 bytes short of the actual file.
  Every one of those 71 samples was losing its last **186 frames** (~4 ms) and
  having `loop_end` clamped that much early. Reading the `data` chunk as
  declared recovers a length of exactly 4.000000 s, and the new output is a
  strict superset of the old: byte-identical prefix, 186 frames longer. So the
  container walk fixed a silent data-loss bug that had nothing to do with
  format codes.
- **Round, do not truncate.** `int(v * 32767.0)` biases every sample toward
  zero; measured over 500k samples of a real 32-bit float take, truncation
  gives a mean error of 0.497 LSB against rounding's 0.250. The converted
  output now matches a float64 round-half-even reference exactly.
- **Clamp before scaling.** Float WAVs legitimately exceed +/-1.0 — headroom
  is the point of the format — so an unclamped cast wraps a loud peak into the
  opposite polarity.

- **32-bit *integer* PCM was a separate gap**, found only by running the
  corpus: code `0x0001` with `wBitsPerSample == 32` is not float, and the PCM
  branch handled 8/16/24 only. 12 of a 300-file random sample failed on it
  until `_convert_32_to_16()` was added — the same strided high-two-bytes copy
  as the 24-bit path, verified against an arithmetic `>> 16` reference on a
  real 48 kHz stereo file.

Validated on ~3,700 real WAVs in `~/Mixbus` and `/mnt/music/rehearse`, of
which **3,363 are 32-bit float** — i.e. material the old code rejected
outright. A random 300-file sample now loads 300/300, where the first run of
that same sample loaded 288. A 44 MB / 3.7-minute float take converts in ~3 s;
sampler sources are far shorter, so the pure-Python conversion loop is not
worth optimising further.

### FLAC — raised and DECLINED 2026-08-02

Reading FLAC as a sample input was raised alongside this fix (the corpora at
`/mnt/music/sorted`, `/mnt/music/rehearse` and `~/Mixbus` hold a lot of it).
**Declined — do not re-raise without a new reason.**

It is not a variation of the WAV work. That needed no decoder; FLAC needs a
real one and Python ships none, so every route costs something permanent: a
third-party dependency (`soundfile`/`pyflac`, i.e. libsndfile or libFLAC),
shelling out to `flac`/`ffmpeg` and inheriting whatever is installed, or
carrying a pure-Python decoder. mpc2emu stays small and self-contained — the
same reason the resampler implements its own windowed sinc rather than
importing numpy ([§RESAMPALIAS](RESAMPALIAS)).

The two arguments that settle it:

- **Nothing we read embeds FLAC.** The sampler containers mpc2emu parses
  (E4B, EIII/ESI, KRZ, XPM/PGM, SFZ, SF2, EXS24, GIG, TAL) all carry PCM.
  Adding a decoder would buy exactly one thing: loose `.flac` files in a
  folder import. (For the record, FL Studio's DirectWave *does* store its
  samples FLAC-compressed — but mpc2emu does not read DirectWave, so it
  costs us nothing today. If that format is ever added, this decision is
  worth revisiting **for that reader only**.)
- **Folder input has a trivial user-side workaround.** Converting a folder of
  `.flac` to `.wav` beforehand is one `flac`/`ffmpeg` command, and the user
  keeps control of the decode.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
