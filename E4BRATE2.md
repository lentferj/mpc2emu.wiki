# §E4BRATE2 — the rate-pitch formula confirmed on machine-authored material (2026-08-16)


### Addendum 2026-08-17 (later) — ANSWERED on the E4XT, in both directions

**`[58-59]` is authoritative for playback pitch. `[54-57]` drives the display.**
Both fields are load-bearing, for different things, and the writer must keep
emitting both.

eosed ran the mirror. Chain calibrated first against `CD3-PITCHCAL` (pure sines,
440/220/110 Hz): **−0.8, −0.8, −0.6 cents**. Sines also fixed the estimator —
harmonic-rich material had been making the autocorrelator lock an octave low.

Then both presets at MIDI 72:

```
PITCH_A  rate=27500, offset=0     -> 838.84 Hz  (+817.1 cents)   SHARP
         rate-authoritative predicts 523.25; offset-authoritative 839.1
PITCH_B  rate=44100, offset=-523  -> 523.25 Hz  (-0.0 cents)     in tune
         rate-authoritative predicts 839.1; offset-authoritative 523.25
```

Both followed the OFFSET and ignored the stored rate, **in opposite directions,
within half a cent of prediction**. The two 44100 controls read −0.9 and −0.7,
matching calibration. There is no reading of this where the rate field drives
pitch.

**But `[54-57]` is not inert, and this corrects our own wording.** Same PCM, same
frame count, different rate field, off Sample Manage:

```
PITCH_A S002:  2.00secs, left, 27500Hz      55001 / 27500 = 2.00 s
PITCH_B S002:  1.24secs, left, 44100Hz      55001 / 44100 = 1.247 s
```

The machine reads both and uses them for different purposes: **offset for what
you hear, rate for what it tells you.** Calling `[54-57]` "informational" was
right about pitch and wrong about the field. Writing it carelessly because pitch
does not depend on it would make the machine report a wrong duration and rate.

**Our writer is correct and needs no change.** `_sample_header` packs `[54-57]`
from `sample.sample_rate` and derives `[58-59]` from the same value, so the two
can never disagree. Verified across everything we have written — **22077 sample
headers in 681 E4B files**: every beyond-tolerance case is either a pre-fix file
or PITCH_A itself.

**This also validates `--single-cycle` rather than breaking it.** Single-cycle
bakes tuning into the sample rate, which would be inert if the machine ignored
the rate entirely — but the writer emits `f58` for every rate ≠ 44100, so the
machine plays at `44100·2^(f58/768)` = the stored rate, which is exactly what the
baked tuning assumes. Correct by construction; not separately measured.

**Stale artifacts, worth knowing before anyone reaches for a reference file:**
~1265 sample headers under `~/temp` are rate=27500 with offset=0 and
would play 817 cents sharp — the PITCH_A configuration, now measured. All date
**2026-06-07 to 2026-07-24**, at or before the fix. `B010_hw.E4B` and
`B011_hw.E4B` are in that set. Do not treat a pre-2026-07-24 E4B from temp as
reference material.

### Two bench traps from this run

**1. Program Change is page-dependent.** Honoured on the main preset page,
**IGNORED on Preset Manage / Sample Manage.** Jan caught it — he had to change
preset by hand before anything sounded. Two measurements taken while it was being
ignored came back identical to each other, which is last night's void result
reproduced one day after it was written up. The durable fix is to step presets
with the panel's own INC key and verify on the LCD, so selection and
proof-of-selection come from the same place.

**2. A voice's zone is not its root key.** PITCHCHK's two presets are both rooted
at MIDI 60 but zoned C3-C3 and C4-C4, so P2 is silent at 60 and only sounds at
72. That silence read as "this preset makes no sound" and nearly became a finding
about the machine rejecting inconsistent metadata. It was a key range. It did
turn out useful — the control answers only at 60 and the test only at 72, so
sound at both proves the preset changed without consulting the display at all.
Worth designing in deliberately on the next test bank.

### Addendum 2026-08-17 — a self-consistent test file cannot attribute a field

**PITCHCHK.E4B was recorded here as the instrument that would settle which field
the E4XT reads for pitch. It cannot, and both projects signed off on that before
anyone read the file.** eosed caught it; verified independently on this side:

```
PITCHCHK  C4_44100_C3   rate=44100  [58-59]=0     formula=0     AGREE
          C4_27500_C3   rate=27500  [58-59]=-523  formula=-523  AGREE
```

The two fields AGREE — which is our writer behaving correctly, and precisely why
the file answers nothing. If `[54-57]` and `[58-59]` encode the same intent, the
machine sounds identical whichever one it reads. That is the same property that
retired the disk route from this question in the first place; PITCHCHK has it
unchanged, and it was queued for a hardware session anyway.

**The general trap: a correctly-written file is the worst possible probe for
which field is authoritative.** Attribution needs the fields to CONTRADICT each
other, so the file must be deliberately malformed in one of two mirrored ways.

The discriminating pair (built by eosed, PCM verified byte-identical to PITCHCHK
on this side — same sha256 for both samples, only metadata differs):

```
PITCH_A   C4_R27500_OFF0   rate=27500  [58-59]=0     formula=-523  DISAGREE
PITCH_B   C4_R44100_OF523  rate=44100  [58-59]=-523  formula=0     DISAGREE
```

Identical audio in both: a C4 tone laid down at 27500 Hz, rooted MIDI 60, with a
44100 control sample alongside. Exactly one must come out **817.5 cents sharp**
(261.63 → 419.6 Hz, ratio 44100/27500 = 1.6036):

| if the machine reads | PITCH_A | PITCH_B |
|---|---|---|
| `[58-59]` (the offset) | **sharp** | in tune |
| `[54-57]` (the rate)   | in tune | **sharp** |

Either outcome names the field, and because it is a within-file comparison
against the control tone, the capture chain's own tuning cancels out.

**Keep PITCHCHK — just file it correctly.** It is a valid end-to-end check that
a file we wrote plays in tune through the whole chain. It is not field
attribution. Two different questions that a single file looked like it answered
at once.

Also on the card: `CD3-PITCHCAL`, three sine tones at 440/220/110 Hz rooted at
69/57/45, correct by construction — an absolute calibration for the capture
chain. **Run it first.** Last night's −14 cents could have been the chain or the
sample, with no way to tell them apart; PITCHCAL removes that ambiguity before
either bank is measured.

All three banks are on the Zulu SD in HD0.img (plain FAT32, written with mtools,
no existing file touched) as `B.020-PITCHCHK` / `B.021-PITCH_A` / `B.022-PITCH_B`,
appearing as banks on D0. Every preset name states its own metadata
(`A_R27500_OFF0`, `B_R44100_OF523`) so a loaded bank identifies itself on the
LCD — a direct response to last night's void result, which came from an A/B
where A and B were secretly the same thing. eosed's harness enforces the same
thing at runtime: it re-reads the LCD after each Program Change and refuses to
measure if the preset-name band did not change.


`round(768 * log2(rate / 44100))` at `E3S1[58:60]` was hardware-RE'd 2026-07-24
from the E4XT's own SrCnv output at six rates (§4.6 of `docs/E4B_FORMAT.md`). The
eosed project has now checked it against a machine-authored HD0 backup — material
neither project wrote — at **11 distinct rates, all within the documented ±2**.

**Sample size: 20 machine-written headers.** Not thousands. eosed corrected this
themselves after re-running with a realistic predicate: the first pass required
`start_loop == 92`, which admits only UNLOOPED samples, and 20 headers is what a
19 GiB disk actually yields. Twenty headers agreeing at eleven rates is real
evidence and it is not the large independent corpus an earlier draft of this
section implied.

```
 25000 -627/-629   27783 -510/-512   27831 -508/-510   28000 -503/-503
 31524 -370/-372   31984 -354/-356   32000 -354/-355   39062 -133/-134
 44050    0/  -1   44100    0/   0   48000  +94/ +94        (machine/formula)
```

**Nine of these are outside the original calibration set.** `48000 → +94` is the
valuable one: a positive offset, confirming the law holds *above* 44100, the
direction with the least evidence behind it since every symptom lived below.

Two asymmetries, recorded rather than smoothed: the machine writes `+1` at 44100
on 2 of 3 samples where we write exactly `0`, and `0` at 44050 where the formula
says `-1`. Both inside tolerance, both rounding toward zero. It does not change
the fix, but *"byte-identical to what the machine would have written"* is a
stronger claim than *"correct"* and we can only make the second.

**`[18-21]` is non-deterministic — confirmed from outside our corpus.** Every
sample on that disk has a non-zero value there, and at rates with more than one
sample the values differ (28000: 2 distinct; 32000: 2; 44100: 2 of 3). If it were
pitch, or any function of rate, samples at one rate would share it. Three of four
multi-sample rates disagree internally.

### The corpus-size trap eosed caught before reporting

The image holds **5311** `E3S1` tag occurrences and their scanner accepted **16**.
Rather than report a 99.7% rejection rate as either a bug or a triumph, they
dumped the rejected sites: they are 32-byte DIRECTORY records
(`tag|size|offset|index|name(16)|flags`) with incrementing indices — the disk's
native EOS layout, not the E4B file layout. So the corpus is 16 real headers, not
5311.

*"Confirmed at 5311 samples"* would have sounded far better and been false, and
nothing on our side could have caught it. The tag count is not the corpus.

**And 20 headers on a 19 GiB disk holding ~5300 samples is itself a finding about
the format**, flagged as inference rather than fact: EOS native storage evidently
does NOT lay samples down as E4B-style headers, so those 20 are almost certainly
`.E4B` files sitting on the FAT volume. Anyone writing a native EOS disk parser
should know it cannot be *"find the E3S1 tags"* — which is what one would try
first.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
