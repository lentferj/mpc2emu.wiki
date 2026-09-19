# §KRZNOTCHPOLES — `NOTCH FILTER` (code 4) is two-pole (CLOSED 2026-09-14)


**Raised 2026-09-14 while adding `NOTCH2` (code 36), not yet decided.**

The K2000 Musician's Guide describes **NOTCH2** as *"Two-pole Notch Filter,
Fixed Width"* and says the only functional difference from **NOTCH FILTER** is
that NOTCH2's width is fixed at 2.2 octaves. If that is the only difference,
NOTCH FILTER is also two-pole.

`parsers/krz_parser.py` maps code **4 → XPM 16**, which is BandStop **4-pole**.
Code 36 was added as **15**, BandStop 2-pole, which is what the Guide supports.
So the table now says the two-pole variant is 2-pole and the variable-width
variant is 4-pole, which cannot both be right.

**Why it was left alone.** Adding a missing mapping and changing an existing one
are different claims. Code 4 converts material today; code 36 converted nothing.
And the Guide sentence is *about NOTCH2* — it constrains NOTCH only by
implication, and an implication is not a measurement (see the day's own lesson
about reads standing in for measurements).

**What would settle it**, cheapest first:

1. The Guide's own entry for NOTCH FILTER, which k2kremote has and I do not —
   if it states a pole count, this closes with no hardware at all.
2. The ROM: k2kremote located the dispatch table at `0x1177A4` with the code
   list at `0x11785C`. If 4 and 36 share a handler they share a pole count.
3. A capture: one note through each, and count the skirt slope. 12 dB/oct
   against 24 dB/oct is not a subtle difference.

**Corpus weight:** code 4 appears where NOTCH does; code 36 in 34 files of 668.
Neither is large, and that is a reason to settle it cheaply rather than a reason
to leave it — a wrong pole count is inaudible on a notch until it is the only
thing shaping a sound.

### CLOSED by the Guide, for the price of a page lookup

k2kremote read the entry rather than inferring from the NOTCH2 sentence, and it
says so twice:

> **Two-pole Notch Filter (NOTCH FILTER)**
>
> *"The two-pole notch filter has two control input pages, one for center
> frequency, one for width."*

The DSP-function contents listing settles the family independently:

    TWO-POLE NOTCH                  code 4    NOTCH FILTER
    TWO-POLE NOTCH, FIXED WIDTH     code 36   NOTCH2
    TWO-POLE BANDPASS               code 3    BANDPASS FILT
    TWO-POLE BANDPASS, FIXED WIDTH  code 35   BAND2
    DOUBLE NOTCH WITH SEPARATION    code 56

**So "differs only in a fixed width" was never doing the work** — the pole count
is declared for each, and the only four-pole entries are the `W/SEP` ones.
Code 4 now maps to XPM 15, BandStop 2-pole. 315 slots in 60 files.

**The ROM fallback would not have settled it.** The proposal was: if codes 4 and
36 share a dispatch handler they share a pole count. They do not — each has its
own entry and name pointer at `0x1177A4`. Shared handler implies shared pole
count; **separate handlers imply nothing either way.** A test that can only fail
informatively is worth identifying before spending a hardware crossing on it.

**Not changed with it: code 56.** Its comment calls it "4-pole DOUBLE NOTCH
W/SEP" and it maps to 15, BandStop 2-pole, while every other four-pole sibling
maps to its four-pole XPM value (50 → Low4, 54 → High4, 55 → Band4). That is an
internal-consistency argument, not a printed one. 250 slots in 72 files; awaiting
the Guide's entry for DOUBLE NOTCH WITH SEPARATION.

### Code 56 answered the same day — the question had a false premise

It is neither a 2-pole notch nor a 4-pole notch. **It is two two-pole notches.**
The Guide's filters overview names all four combined functions and then splits
them by what the second filter *does*:

> *"Four of the filters ... (**both Four Pole filters, the Double Notch, and the
> Twin Peaks**) are actually two filters combined into one DSP function ... **In
> the case of the Notch and Band Pass filters, this can be used to create two
> separate notches or band passes. In the case of the four pole filters, it
> affects the shape of the roll off.**"*

and code 56's own entry calls it *"a three-stage function that puts two notches
in the frequency response"*.

**So the internal-consistency argument pointed the wrong way, and it took code 55
with it.** 50 → Low4 and 54 → High4 are right because those two halves combine to
steepen *one* rolloff. 55 (`TWIN PEAKS`) and 56 (`DOUBLE NOTCH`) combine to make a
*second* peak or notch, so their poles do not add — each half is two-pole.

| code | was | now | corpus |
|---|---|---|---|
| 55 `TWIN PEAKS` | Band**4** | Band**2** | 165 slots, 43 files |
| 56 `DOUBLE NOTCH W/SEP` | BandStop 2-pole | unchanged | 250 slots, 72 files |

**56 was right by accident rather than by argument, and 55 was wrong for the
reason 56 looked wrong.** Had the consistency argument been applied as first
intended, 56 would have been "fixed" into a second error.

**Both are choices between two wrong answers.** Two-pole loses the second notch
or peak. Four-pole would lose it *as well*, and get the remaining one's steepness
wrong — XPM's 4-pole BandStop is one *steeper* notch, a response the K2000 does
not produce at any separation setting. The second filter is unrepresentable in a
single XPM filter either way.

That is a genuine content loss, and unlike `KRZ_NULL_STAGE_SPACED` — corrected to
`content_lost: false` earlier the same day — it belongs in that bucket honestly.
**Same shape as LPGATE: the decode is faithful and the render cannot be**, so it
reports `KRZ_DUAL_FILTER_APPROXIMATED` rather than being mapped silently.
Measured after wiring: **419 layers in 79 files.**

### A counting bug this turned up, worth more than the mapping

A scan that counted only tag `0x50` reported codes 35 and 36 as **absent from
the corpus entirely**. They are not — the parser branch that reads F1 handles
tag `0x52` as well, and measured across 669 files:

| code | F1 slots (0x50) | F3 slots (0x52) |
|---|---|---|
| 35 `BAND2` | 0 | **242 in 50 files** |
| 36 `NOTCH2` | 0 | **674 in 53 files** |
| 3, 4, 50, 54, 55, 56 | all | 0 |

**They occur only in F3, and their names say why** — they are the second filter
of a two-filter algorithm. The earlier prevalence figures quoted for them were
right because they came from the parser's own collector, which follows both
tags; the direct scan written to confirm them was the thing that was wrong.
`_unknown_f1_blocks` is named for one tag and fed by two, which is what made the
confirmation look like a refutation.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
