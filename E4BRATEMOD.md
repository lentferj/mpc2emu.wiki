# §E4BRATEMOD — envelope-rate modulation is not representable at byte level


**Opened 2026-09-14. Measured on the corpus, NOT acted on, and gated on a check
that has not been run.**

### What the firmware does

eosed read the EOS 4.70 envelope segment stepper (§125) rather than arguing from
the table's shape. The index is formed as:

    (rate field + a second term) >> 5      then clamped to 0..127

So **the stored byte is a contribution to a rate, not a rate**. The internal
resolution is **32× the MIDI byte**, the clamp is applied *after* the addition —
so saturation is a property of the pair, not of the field — and envelope-rate
modulation moves in steps no parameter read can see.

### What the corpus does

380 banks, 95,132 voices, 700,257 active modulation cords:

| | cords | share |
|---|---|---|
| envelope-rate destinations, all | 102,073 | 14.6% |
| minus the stock `Velocity→VEnvAtk` @28 in slot 8 | 38,515 | **5.5%** |

**75.1% of all `VEnvAtk` cords are one identical triple** — source `0x0C`,
amount byte 28 (+0.220), cord slot 8 — and 91.5% sit in slot 8 regardless of
amount. That is an EOS template default, the same pattern `parsers/e4b_parser.py`
already documents for the stock `ModWheel→C02Amt` it ships even on voices with no
LFO. It is also why the median and the p90 of `VEnvAtk` amounts were both exactly
0.220.

Of the authored remainder: **median amount 0.110 of full scale**, p90 0.528, p99
0.551, only 18.5% reaching half scale — but present on **37.9% of voices**.

**So the defect shape is "small error on a third of the corpus", not "large error
on 5%".** That is the kind that does not announce itself.

### What is still unknown

What the modulation's full scale is in internal units. **If a full-scale cord
spans the whole 0..127 index, 0.110 is ~14 bytes and matters; if it spans a few
internal steps it is nothing.** That is a firmware question, not a corpus one.

### THE GATE IS DISCHARGED (2026-09-14, same day)

`CD7-CORDMAP.iso` — one preset, one voice, **three cords planted directly in the
E4B file bytes** at `voice[190 + 4N]`, every other slot zero — written to the
E4XT's ZuluSCSI card and **loaded natively, so the machine parsed the E4B with no
assumption of ours anywhere in the path.** Bank identified by shape before
anything was read.

| slot | planted in the E4B | read back over SysEx |
|---|---|---|
| 3 | src 40, dst 73, amt 99 | src 40, **dst 73** (`VEnvAtk`), amt 78 |
| 7 | src 41, dst 75, amt 98 | src 41, **dst 75** (`VEnvRls`), amt 77 |
| 11 | src 42, dst 82, amt 97 | src 42, **dst 82** (`FEnvDcy`), amt 76 |

**Sources and destinations byte-identical at three non-adjacent codes.** The E4B
file cord-destination byte and the EOS SysEx destination id are one enumeration,
for all 43 codes at once, and the corpus histogram above is a real reading of
what modulates what.

### The amounts differ exactly, which hands over a conversion nobody had

```
  file  99 -> 78     98 -> 77     97 -> 76     28 -> 22
  round(file * 100/127):  78         77           76         22
```

**The E4B stores the cord amount as a signed byte in ±127; the SysEx parameter
reports it as a percentage in ±100.** `models.common.cord_byte_to_amount` divides
by 127 and is therefore **correct for the file representation** — confirmed
rather than assumed, for the first time.

**The fourth row is the check that makes it a law rather than a fit.** 28 → 22 is
the EOS template default — the `+0.220` measured in the corpus histogram above —
and it lands on the same relation without having been used to derive it. A value
from an unrelated source, predicted rather than fitted.

So a cord amount of 1.000 in our model is file byte 127 and SysEx 100%, and the
median authored envelope-rate cord of **0.110 is file ~14, SysEx 11%**.

### THE LAST LEG IS CLOSED, AND IT IS A REWORK, NOT A FOOTNOTE

eosed measured the modulation's full scale on hardware (P017, flat noise,
root-matched, `Atk1` rate 72, cord `Key+ → VEnvAtk`):

| amount | note 72 | 80 | 88 | 96 |
|---|---|---|---|---|
| 0% | 3.020 | 2.960 | 3.000 | 2.920 s |
| +100% | 0.040 | 0.020 | 0.020 | 0.020 — **instant at every note** |
| −100% | 20.5 | 20.5 | 20.5 | 20.5 — **still rising at 20.5 s** |

**Both directions saturate at every note**, including note 72 where `Key+` is only
0.567 of its own full scale. Index 72 → 0 is 72 bytes = 2304 internal units, and
`0.567 × full_scale ≥ 2304` gives **full scale ≥ 127 bytes**. A 100% cord covers
the entire rate range.

**That is a floor, not a fit**, and it holds under any normalisation of `Key+`:
every alternative makes `Key+` smaller at note 72 and therefore requires a
*larger* full scale to saturate.

### What it costs the converter

One byte of index is a factor `exp(0.0581)` = **1.0598** in envelope time:

| cord amount | bytes of index | factor in envelope TIME |
|---|---|---|
| 0.110 — median authored | 14 | **×2.25** |
| 0.220 — **the EOS template default** | 28 | **×5.07** |
| 0.528 — p90 authored | 67 | ×49 |

A 2.033 s attack at rate byte 72 becomes **0.901 s** under a median authored cord
at full source deflection, and **0.400 s** under the stock `Velocity→VEnvAtk`.

**So this reader currently takes the unmodulated rate byte and drops a routing
that changes attack time by 2–5× at full source deflection**, on 37.9% of voices
for authored cords and on most voices for the template default — which is not
inert, it is the classic harder-hit-is-snappier response and it is audible.

### The sign is the opposite of the firmware reading, and the measurement wins

§127's `index = (field + modulation) >> 5` with a descending table implied
positive modulation ⇒ slower. **It is faster.** The table direction is confirmed
independently (`T[0]=65535`, `T[72]=162`, `T[127]=4`, index 0 = instant), so the
contribution enters negatively somewhere in a routine nobody has read. eosed has
withdrawn the direction claim; positive `Key+` shortening attacks as pitch rises
is also the musically expected behaviour.

**Recorded because the firmware reading was right about structure and wrong about
sign, and only the hardware could tell them apart.** A disassembly gives you the
shape of a computation; it does not give you what a register held three routines
earlier.

### What is STILL open, and it is one leg not two

The **file ↔ SysEx** leg is closed. The **SysEx ↔ internal** leg is not: §127
gives the index as `(field + second term) >> 5`, and the second term's full scale
lives in a routine nobody has read. **So amounts convert exactly between file and
parameter, and still cannot be turned into bytes of rate.** That is what decides
whether [§E4BRATEMOD](E4BRATEMOD) is a footnote or a rework.

### Why this test worked when three others that day did not

Not luck, and worth copying:

- **Three values, not one.** A single match can coincide at one value.
- **Non-adjacent codes.** An off-by-one that lands on one code cannot land on three.
- **A shape the instrument does not ship** — exactly three non-zero cords in slots
  3, 7 and 11 — so a leftover bank cannot impersonate the result, and the bank was
  identified by that shape *before* anything was read.
- **Uniqueness enforced in the build**, so the planted triples could not be
  confused with anything else in the image, checked again on the card rather than
  in `~/temp`.

**It was built so that a wrong answer could not look like a right one** — which is
the property the day's three plausible-but-wrong results all lacked, and each of
those was discovered by accident after the fact.

### The check that gates all of it

Our destination codes are E4B **file** bytes at `voice[190 + 4N + 1]`; eosed's
are **SysEx** destination ids. **Nothing has verified those share a numbering**,
and eosed raised it against their own evidence — the same mistake made with K2000
filter types earlier the same day, where a file byte and a parameter id were two
schemes read as one.

What supports the mapping today is coherence, not a check: two cords set on
hardware read back as destinations 56 and 57 and are `FilFreq` and `FilRes`, and
`FilFreq`/`AmpVol` topping a corpus histogram is what a correct mapping predicts.
**Both are what a wrong mapping with a plausible offset would also produce.**

**Cheap and decisive:** set a cord on a preset whose `.E4B` we hold, read the
destination back over SysEx, compare against the file byte. **One preset settles
all 43 codes.** Nothing here should reach a writer before that.

### An informative absence

`VEnvRts` (72), `FEnvRts` (80) and `AEnvRts` (88) — the all-segments-at-once
destinations — appear **zero** times in 700,257 cords. Authors modulate
individual segments, overwhelmingly the attack. **A converter that models
"envelope rate" as one quantity would be modelling something nobody uses.**

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
