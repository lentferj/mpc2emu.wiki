# §ENVSPAN — ANSWERED: the EOS envelope byte is a RATE (2026-08-18, hardware)


**Measured on the E4XT by eosed. Both controls pass, each preset twice.**

```
LO   sustain 20%  byte 72   0.540 0.540  -> 0.540s
HI   sustain 80%  byte 72   0.140 0.130  -> 0.135s
CTL  duplicate of LO        0.550 0.560  -> 0.555s     CONTROL 1: 15 ms from LO   PASS
REF  sustain 20%  byte 84   1.070 1.050  -> 1.060s     CONTROL 2: 1.96x from LO   PASS

RESULT  LO/HI = 4.00x        DURATION predicts 1.00x
```

**Same rate byte, four times the time. DURATION is dead.**

### The law, which fell out because no ratio was predicted

```
LO  sustain/peak 0.177 -> dB span 15.0      dB-span ratio  4.09
HI  sustain/peak 0.655 -> dB span  3.7      measured time  4.00     agree to 2%
                                             LINEAR span ratio 2.38  <- would be wrong
```

**The decay is linear in dB, and the time is the dB distance over a constant
rate.** The plan deliberately refused to predict a numeric ratio because the
level is a dB law and a linear guess would have been a number invented from an
assumption — that refusal is what makes this readable. A "roughly 4x" prediction
from linear percentages would have been **right for the wrong reason**, and
nobody would have noticed.

### Free calibration from the REF control

Byte 84 against byte 72, same span, 1.96x the time. **+12 on the rate byte
halves the rate** — one data point, but the first anyone has on that axis.

```
rate(72) = 27.9 dB/s     rate(84) = 14.2 dB/s     halving every ~12.3 bytes
```

Our existing `ENV_RATE_K` implies a doubling every **11.9** bytes, so **the SHAPE
of our byte↔time model is very nearly right**. What is wrong is what it is
anchored to.

### What is actually broken in shipped code

`env_seconds_to_rate()` takes no span argument. Solving for the span at which our
model and the machine agree gives **≈55 dB — i.e. decay all the way to silence.**
That is exactly how the original calibration was built: `AMP_DECAY_CAL.E4B` set
`sustain=0` deliberately "so decay is audible". **The calibration is correct for
its own span and wrong for every other**, and every decay to a non-zero sustain
is therefore too fast.

### THE FIX IS BLOCKED, and by a second discrepancy this exposed

The obvious repair is `env_seconds_to_rate(seconds, span_db)`. **It cannot be
written yet**, because computing the span needs the achieved sustain level, and
our model disagrees with the measurement:

```
model 0.20 -> byte 107 -> we predict 0.208   eosed MEASURED 0.177
model 0.80 -> byte 122 -> we predict 0.821   eosed MEASURED 0.655
```

Our own numbers give a span ratio of **8.0x** where the machine gives **4.00x**.
A span-aware conversion built on `env_sustain_to_byte` would be **wrong by a
factor of two** — a correction that looks principled and is not.

**So the rate question is closed and the fix waits on a sustain-LEVEL sweep.**
[§E4BLEVEL](E4BLEVEL) records that law as hardware-measured; these two points disagree with
it, and two points cannot re-fit it. That is the next bank: sustain across its
range, achieved level measured, at a single fixed rate byte.

**Do not "fix" the decay conversion before that exists.** The temptation is
strong because the rate finding is solid, and the result would be a
confidently-wrong number in place of a confidently-wrong number.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
