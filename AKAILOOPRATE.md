# §AKAILOOPRATE — RETRACTED: the loop does not play 11% fast; I measured a stacked sine (2026-08-18)

> **This finding was withdrawn.** It is kept for the trace of how it was reached and why it failed; do not build on it.


> **RETRACTED the same day it was written. There is no 11% pitch error, no
> +1.82 semitones, and no reason to suspect the AKAI rate field.** Everything
> below the banner is the original text, kept unedited so the reasoning stays
> inspectable — but its conclusion is wrong and it must not be cited.
>
> **What actually happened.** The autocorrelation was arithmetically correct and
> its premise was false. It assumed the captured audio was our white noise,
> whose only periodicity is the loop, so a correlation peak could only be the
> loop period. **The capture was not our white noise.** It carried a stacked
> sine on top of it, and a sine correlates at ~1.0 at *every* integer multiple
> of its own period — so `r = 0.9999 at lag 1.8004 s` measured the tone, and
> would have landed on some equally convincing lag whatever our sample did.
>
> **Where the tone came from.** `NSWHITE.P3` on the old `NOISE` volume is
> **PRGNUM 0**, re-confirmed from the image bytes 2026-08-18 17:54 —
>
> ```
> HD4.img  volume 'NOISE'
>   NSWHITE.P3   PRGNUM   0   PMCHAN 0 (ch 1)
>   NSPINK.P3    PRGNUM   1   PMCHAN 1 (ch 2)
> ```
>
> — and programs sharing a PRGNUM all sound together. It stacked with the boot
> TEST PROGRAM and with a resident library program on `PMCHAN 255` (OMNI), which
> answers every channel and so cannot be escaped by choosing a different one.
> s3ked reached the same conclusion independently and retracted their §135.
>
> **The tell I walked straight past, and the lesson.** The section's own "What
> has NOT been ruled out" list opens with *"the note s3ked actually played —
> unknown to me"*. I recorded that the identity of the sounding thing was
> unverified, and then reasoned about its pitch anyway. **An unverified premise
> noted in prose does not become verified by being noted** (cf. [§PROSEGUARD](PROSEGUARD));
> it should have blocked the measurement, not annotated it.
>
> Note also how well the wrong answer behaved: 1.8004 s is *nearly* a clean
> semitone ratio, close enough to feel like a real physical effect with a small
> residual. Plausibility was the trap, not sloppiness in the arithmetic.
>
> **The fix is already on the card.** `CALNOISE` (HD7, id 7) puts its four
> programs on PRGNUM 120-123 with explicit channels 0-3 and **no OMNI**, and
> ships `HD7.manifest.json` carrying the spectrum and lag-1 correlation measured
> on the frames actually written (white -0.0022, pink +0.8713). A capture of the
> WHITE source reading lag-1 near +1 now means the sampler is not playing what
> we wrote — which is the check that would have caught this in one line.
>
> **The damage is wider than this section, checked rather than assumed.** After
> retracting the above I compared every capture in `~/temp/s3ked-logs/` (50 wavs)
> against the octave-band spectrum of the frames we actually wrote. **Not one of
> them contains our noise.** Two populations:
>
> ```
> ctl_nswhite / test2_clean / gainhold / playagain / pf_*  100.0% in ONE band -> pure sine
> new-NSWHITE / ns-60 / sptype-0 / iso_* / loop-*           ~80% in one 8-16 kHz spike
> our written NOISEW1S.S3                    slope +3.1 dB/band, lag-1 -0.002  (white)
> ```
>
> The sine TRACKS THE PLAYED NOTE -- 48 -> 131.0 Hz, 60 -> 261.5, 72 -> 523.0,
> exact octaves -- so it is a resident program answering, not rig hum, and it is
> a *pure* sine (harmonics all below -60 dB), so it is not our own `_gen_tone`
> either. **This means TEST 2's "loop mode 0 sustains" rests on the same void
> evidence** and its TODO row has been reopened. Note the direction: the original
> "loop in release" claim is not restored, it is *unmeasured*.
>
> **`tests/re_banks/is_it_our_noise.py` now exists so this cannot recur.** It
> compares octave-band shape and lag-1 against what noise must look like, which
> no tone can fake, and it is verified both ways: PASS on the written white and
> pink frames, FAIL on every capture above. Run it BEFORE any analysis --
> a plausible wrong result is the failure mode here, not an implausible one.
>
> **Still genuinely open, and untouched by this retraction:** whether the
> S3000XL honours the stored rate field at `0x8a` at all. That question came
> from [§E4BRATE](E4BRATE) on the E-MU side, not from this measurement, and it needs a
> deliberate two-rate test on `CALNOISE`.


**Found while verifying s3ked's TEST 2 capture rather than accepting its
summary.** The loop-mode question it was built for is settled — mode 0 sustains
— but the same capture carries a discrepancy nobody was looking for.

`NSWHITE` is 88200 frames, looped whole, stored at 44100 Hz. **That is 2.0000 s
per loop.** Autocorrelating a 100 ms window from the sustain against itself at
varying lags:

```
lag 1.8004 s   r = +0.9999      <- the loop period
lag 2.0000 s   r = +0.2203
```

**r = 0.9999 is not ambiguous.** It is genuinely looping, and the period is
1.8004 s, not 2.0000. That is `2.0000 / 1.8004 = 1.1109`, i.e. **+1.82
semitones sharp**, or an implied playback rate of ~48990 Hz against a stored
44100.

### What has been ruled out, from the file

Read from our own written bytes on the pre-session backup:

```
root note (0x02)  60        correct, and what the generator asked for
zone tune (+0x0e)  0
STUNO (0x14)       0
rate  (0x8a)   44100 Hz
zone1 sample  'NSWHITE'     resolves correctly
key range      24..127
```

**Nothing in the file is transposing it.** And it is not a played-note effect
either, at least not a clean one — against root 60 the integer semitones give
2.0000, 1.8877, 1.7818, 1.6818 s, and **1.8004 sits between two of them**,
1% from note 62 and 5% from note 61.

### What has NOT been ruled out

- **The note s3ked actually played.** Unknown to me, and the cheapest thing to
  ask. If it was 62 the residual is 1%, which is a different and much smaller
  problem than 11%.
- **A global tune on the machine**, master or program level, that we do not read.
- **The capture clock.** The wav is 48 kHz nominal; an 11% error is far beyond
  plausible drift, so this is unlikely rather than excluded.
- **The same class as [§E4BRATE](E4BRATE) on the E-MU side** — where EOS ignored the
  stored rate field and played everything as though it were 44.1 kHz, making
  sub-44.1 samples play sharp by exactly `src/dst`. **That bug had this shape**:
  a stored rate that the machine does not honour. Worth checking whether the
  S3000XL derives playback rate from `0x8a` at all.

### Why it matters beyond a bench sample

If a converted sample plays 11% sharp, **every pitched AKAI conversion is out by
nearly two semitones** and nobody has noticed because the corpus work has been
about names, zones and filters rather than tuning. `CD3-PITCHCAL` exists on the
E-MU card for exactly this kind of question and there is an AKAI equivalent
volume — that is the instrument to point at this.

**Do not act on this yet.** One measurement, on one sample, with the played note
unknown.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
