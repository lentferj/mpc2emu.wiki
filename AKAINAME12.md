# §AKAINAME12 — two bench samples truncated to the same 12-character name (2026-08-18, FIXED)


`NOISE W SHORT1` and `NOISE W SHORTL` both store as **`NOISE W SHOR`**. AKAI names
are 12 characters and zones reference samples BY NAME, so the machine resolved
both programs to one sample. The one-shot that had to fall silent at t=2.000 —
the entire point of the pair — played the looped audio instead.

Measured by s3ked on the S3000XL: PRGNUM 124 held flat to 3.95 s, and the two
captures correlated **+0.6133** despite being built from deliberately different
seeds. That number is the signature of one sample answering twice with
independent note-on phase. Confirmed here from the image, which is unambiguous:

```
NOISEWS1.S3  stored 1819131d0f0a210a1d12191c
NOISEWSL.S3  stored 1819131d0f0a210a1d12191c    identical
```

**The defence already existed and was bypassed.** `akai_s3000_writer.uniq()`
handles exactly this for real conversions, and its own comment states the failure
mode — *"two SAMPLES sharing a name and carrying different audio ... zones
reference samples BY NAME ... silent, and wrong rather than absent"*. The bench
generator called `build_sample` directly with hand-written names and never
reached it. So this is not a writer regression; it is a second path to the disc
that skipped the writer's judgement.

**Fix:** `NOISE2S 1SHT` / `NOISE2S LOOP`, differing at character 9 rather than
character 14, so nothing depends on the exact ceiling.

**Guard:** `tests/re_banks/akai_disc_verify.py`, shared by both bench generators,
reads the built image back and refuses it on duplicate stored names (compared as
raw bytes, after truncation and charset mapping — decoding first would hide
either), duplicate PRGNUMs, PMCHAN 255, or a PRGNUM sitting at the 127 clamp. It
reproduces this defect on the shipped disc and passes the corrected one.

**Why a shared module rather than a check in each generator:** the two discs built
that day shipped *different* defects — this one, and [§AKAIPRGCLAMP](AKAIPRGCLAMP)'s collapsed
PRGNUMs — so neither script would have caught the other's. Both were invisible in
everything the builds printed, because both printed the request rather than the
stored byte.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
