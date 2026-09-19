# §FAILOPENCHECK — the onset check under-counted, and that direction reads as clean (2026-09-07)


**Status: FIXED in the shared harness (`~/temp/matrix/measure.py`), regression-tested
over 560 real captures. Not repo code — recorded here because [§NOTESWAP](NOTESWAP) cites this
check by name and every conclusion drawn from it before today inherits the defect.**

The overrun check counted note onsets and warned when a capture held more than were
played. It found onsets by absolute hysteresis: trigger at peak−40 dB, re-arm only
below peak−46 dB. **Those are fixed levels, so a capture whose envelope never falls
that far never re-arms, and every note after the first is merged into it.**

**Measured, not argued: on 560 real captures the old rule returned "1 onset" for 44
of them, and 43 of those hold the full four notes.** s3ked found the same failure
independently on an AKAI `ATTAK1` sweep whose level never drops below −66.5 dB
against a −75.3 dB re-arm level — one file, 63.6 s, four notes, three merged away.

### Why this outranked the over-count bug it replaced

The same function was fixed a few hours earlier for the opposite failure — a merge
guard shorter than the hold, which made it cry wolf on clean captures. **That
direction is loud. This one is silent, and it fails open.** The check exists to
report sound that was not commanded; a detector that merges events can return
*exactly the commanded count* on a contaminated capture and read CLEAN.

s3ked quantified the exposure by measuring, per capture, the share of the take
sitting above the old re-arm level — where the detector can say nothing:

- median capture **36 % blind** (inherent: a note is sounding for much of a take)
- two captures **100 % blind** → 1 onset → discarded as obviously broken
- one capture **86 % blind** → **4 onsets for 4 notes → recorded as clean**

**The failure is worst just short of the point where it becomes visible.** Total
blindness produces a nonsense count that gets thrown out; near-total blindness
produces a confident, wrong, plausible one. That is the general shape of fail-open,
and it is an argument for instrumenting the blindness rather than caveating it.

### The fix

Trigger on a **rise above the running minimum**; re-arm on a **fall below the running
maximum**. Both are differences, so the rule is invariant under absolute level and
cannot be defeated by an envelope that stays high — the same construction that makes
s3ked's `R = (t90−t50)/(t50−t10)` origin-free ([§SAMEDETECTOR](SAMEDETECTOR)).

**A rise-above-minimum rule alone is NOT sufficient**, which only showed up in test:
a 10 s attack spans more than any sane rise threshold by itself and re-fires part-way
up, and no merge guard tied to HOLD can cover an attack longer than HOLD. Tracking
both extremes yields one onset per rise-then-fall cycle at any level.

### Threshold: the tuning question was not real

Swept 5–12 dB over the 560 captures the correct-count column is **flat** — 399, 402,
405, 406, 410, 412, 412 — and the synthetic long-attack case returns 4 at every one.
So the threshold was **not** chosen by maximising that column; +13 captures across a
flat sweep is fitting to this corpus.

It rests on measured signal levels instead (s3ked): a real note-to-note transition
rises **~37 dB**, a genuine re-articulation **~9.1–9.6 dB** above its local floor.
An event rising R dB is detected only if R > threshold. **Shipped at 8 dB**, below
the re-articulations so they are reported, far above the 2–5 dB wobble inside a
sustained note.

**A correction worth keeping: 10 dB was chosen first, with the rationale "low edge,
maximises sensitivity to extra articulations".** That has the comparison backwards —
10 dB *excludes* a 9.6 dB rise, i.e. it suppresses exactly the events the argument
claimed to protect, while citing the measurement that refutes it. Caught by re-reading
s3ked's numbers against the claim, before shipping.

The residual error is deliberately biased toward **over**-counting (>4 results: 138 at
8 dB vs 132 at 10 dB). The two directions are not symmetric in consequence, so the
threshold errs toward the loud one.

### Reporting

`_onset_report()` returns **(count, blind fraction)** and the count-only entry point is
documented as not-for-use. Three outcomes at the call site, because "not 4" needed
splitting:

- **over** — something uncommanded sounded ([§NOTESWAP](NOTESWAP)), features unsafe;
- **under** — **UNINFORMATIVE, not clean**: a detector that cannot separate the
  commanded notes cannot report an uncommanded one either;
- **equal but >80 % blind** — correct count, weak evidence; do not record as clean
  without a second signal.

### Stated limit, not a defect to tune away

Notes whose envelope dips less than the threshold between them cannot be separated by
**any** envelope rule. A synthetic with 2–5 dB dips returns 1 under every method and
threshold tried. The information is not in the envelope. This sits alongside the
existing guard blind spot (a second articulation within 0.6 s of note-off is merged,
not refuted).

### Extra onsets are classified by POSITION, because amplitude cannot do it

Shipping at 8 dB made a second class visible, and the first version of the call
site reported it as contamination. **That is an overclaim, and s3ked caught it on
their own material.**

The two classes are the same size. The note-off re-articulations rise **+9.6 and
+9.1 dB** above their local floor; the mid-hold swells fall 10-11 dB and swell
back by **~8 dB**. **Any threshold catching one catches the other — rise height is
not a discriminator and no tuning makes it one.**

**Position separates them cleanly.** The re-articulations are locked to note-off,
one per note, 0.94-0.96 s after it. The swells recur *inside* a single held note
(measured 11.57 s and 9.12 s into a 12.0 s hold).

This matters because "extra onset" was printing SOMETHING SOUNDED THAT WAS NOT
COMMANDED, which is a claim about **another program's audio** ([§NOTESWAP](NOTESWAP)). A
swell inside a held note is no evidence for one. `_classify_onsets()` now splits
onsets into expected / mid-hold / post-note-off / **unassigned**, and only an
onset landing outside every commanded note window raises the [§NOTESWAP](NOTESWAP) warning;
the rest report as extra articulation and say explicitly that it is not
contamination.

**A third defect, and the worst of the three (s3ked, 2026-09-07).** The first
version of this classifier gated on `t_on <= t`, and `_onset_report` smooths
with `np.convolve(..., 'same')`, which **centres** the window — so a rising edge
is reported up to **half a window early**, 25 ms at the 50 ms window. Every
onset that led its own note-on fell through every branch into `unassigned`,
which is the branch that raises the [§NOTESWAP](NOTESWAP) claim.

It fired on **all four notes of a clean capture**: onsets at
1.29/6.89/12.49/18.09 against a schedule of 1.30/6.90/12.50/18.10. The two
clocks agreed to 10 ms and the comparison was off by less than the smoothing
lead. **The bug is in the RMS, not the timing** — the obvious suspect, the
note-on arithmetic, is correct.

Rank the three failures of this one function by cost: the over-count cried wolf
on a plausible signal; the under-count failed silent; **this one fired the
strongest claim the harness makes — that another program's audio is present —
on a maximally clean capture.** Loudest and most wrong simultaneously. Anyone
acting on it hunts a program swap that never happened.

Fixed with a leading-edge tolerance **derived from the smoothing window**
(`_ONSET_LEAD_TOL = 2 * _RMS_WIN_S`) rather than tuned, so the two cannot drift
apart.

**Blast radius, measured: 245 of 357 default-schedule captures would have raised
a false [§NOTESWAP](NOTESWAP); the fix drops that to 18.** Of the two numbers only the
*differential* is trustworthy — 227 are the centring bug proper, and the 18
remaining have a first onset at 0.42–0.63 s against a reconstructed 1.30, i.e.
their real schedule is almost certainly not the one reconstructed. **That absolute
count is NOT evidence of contamination and must not be cited as such**; it needs
the real `marks` from a run. Measuring the fix against a reconstructed grid is
the same error the fix was for, one level up.

**The tolerance was the wrong shape, and the second fix removes the cause.**
A leading-edge tolerance works, but it opens a window ahead of each note-on in
which a genuine uncommanded onset is absorbed as the expected note. s3ked's
framing is the one to keep: **that is not 1.8 % of arbitrary time, it is 100 % of
the moment the failure being hunted would occur** — exactly where a swapped
program's attack or a previous note's tail lands. Position is the risk, not
duration.

**Making the envelope CAUSAL removes it instead of compensating for it** (also
s3ked's suggestion). A trailing window cannot report an edge before it happens.
Measured over the same corpus:

| | centred | causal |
|---|---|---|
| onsets landing before their note-on | **812 / 1340** | **0 / 1339** |
| onset-minus-note_on, median | −3 ms | +21 ms (max +295 ms, slow attacks) |
| onset counts, 358 captures | `{0:2, 1:7, 3:4, 4:322, 5:6, 6:12, 7:5}` | **identical, bin for bin** |
| unassigned with ZERO tolerance | 245 | **19** |

So the causal envelope alone achieves what the tolerance achieved (245 → 19)
**with no blind window**, and changes no count. `_ONSET_LEAD_TOL` is now 0.0;
`lead_tol` survives as a parameter only for a caller supplying times from some
other, centred envelope.

The 19 that remain are the same group throughout: first onset at ~0.46 s against
a reconstructed 1.30. Almost certainly a different real schedule, **not**
evidence of contamination.

### The merge guard's margin is `D − 0.6 − L`, and the causal fix grew L

A post-note-off event at note-off + `D` survives the merge guard only while
`D − 0.6 − L > 0`, where **L is how late the detector places the note's own
onset**. Two consequences, one good and one not:

- **HOLD cancels exactly.** The margin does not depend on note length — 2 s hold
  or 12 s hold, same number. That is a stronger result than it first appears.
- **L comes straight off the margin, and the causal envelope deliberately trades
  lead for lag.** Measured here: median L = +21 ms, max +295 ms on slow attacks.

**CORRECTED — the `+295 ms` worst case above was an artifact of my own
measurement.** That script collected onsets with `abs(t − t_on) < 0.5`, so it
reported the edge of its own collection window as a maximum. The instrument's
bound became the finding, which is the same error as reading a threshold off a
flat sweep. Re-measured over 1375 onset/note pairs:

| | |
|---|---|
| median L | **+0.019 s** → margin +0.331 s |
| p90 | +0.186 s → margin +0.164 s |
| **above 0.35 s — the event MERGES** | **~2 % of pairs (≈29–33 of 1375)** |

So the exposure is real and I under-reported it while arguing it mattered.

**But "slow attack" is NOT the mechanism, and that correction is s3ked's.** The
detector triggers on an **8 dB rise above a running minimum**, and 8 dB is a
small fraction of any attack's total travel — so L is set by how fast a signal
clears its *first 8 dB*, not by attack length. Measured on their bench, an
`ATTAK1` sweep from 20 to 99 moves L only 0.020 s → 0.152 s across a 7.3 s
climb: **2 %**. A slow attack delays the peak enormously and delays the 8 dB
crossing barely at all.

**This is the third time in one session that "slow attack" was offered as a
mechanism and was wrong.** It genuinely explained the false silence, the false
contamination flag and the 15 dB level error; it did not explain the mid-hold
swells (`LFODEP` = 0 refuted that) and it does not explain detection lag. **A
mechanism with a good track record is the one that gets applied past its
range** — and here the falsifying structure was in my own hands, since I wrote
the trigger.

**What the tail actually is — TWO populations, and only one of them matters.**
Grouping L by route (medians, not maxima) across 358 captures separates effects
that the earlier "conversions into KRZ" note ran together:

| population | routes | median L | max L |
|---|---|---|---|
| **genuinely elevated group** | `krorig`, `k2000v2`, `akai2krz`, `mpc_to_krz`, `s3_to_krz_mx14`, `velfix_*` | **0.17–0.20 s** | ~0.21 s |
| **MPC baseline** | `mpc_orig`, `MX14_MPC_to_AKAI`, `mx11_mpc_to_e4b`, `mx2_*`, `cd3krz2` | **~0.019 s** | ~0.02 s |
| **single outliers** | one file inside each baseline route | — | **1.10–1.32 s**, 40–70× its own route median |

**The KRZ-ish elevation is real, ~10×, and benign** — at L ≈ 0.19 s the margin is
still +0.16 s, so nothing merges. **Everything that actually crosses the merge
threshold is a single program** appearing under many route names (its `program 0`
captures: `mpc_prog0_recheck`, `v127chk`, and one file in each of `mx2_fixed`,
`cd3krz2`, `mx2_krz_v2`, `mx11_mpc_to_e4b`, `mpc_orig`).

So the earlier lead was half right, and **the half that mattered was wrong**: the
route effect exists but never merges anything; the merging is one envelope. It is
the same program s3ked traced to the false silence, the false contamination flag
and the 15 dB level error — five distinct false signals from one envelope.

**The method point: group by MEDIAN, not by max.** A max attributes one file's
property to its whole group, which is exactly how "a route effect" was manufactured
here — by me, from a sorted list of worst cases.

This remains a case of fixing one defect creating exposure in its neighbour:
removing the leading edge was right, and it moved cost onto the guard.

**The mitigation is already in place and is the reason position beats counting.**
A merged event is merged, not refuted — but `post_off` is a positional test that
does not consult the guard, so classification still reports what counting loses.
That is the argument against resting any conclusion on a count alone, including
the grid-free form "N events for N notes leaves no room for an N+1th".

### The merge guard is the last absolute constant, and it suppresses real events

Instrumenting the **shipped** path on `MPC_to_AKAI_009` — rather than a
re-implementation of it — gives 8 raw triggers and 6 after the guard,
reproducing s3ked's independent table to 0.01 dB:

```
   1.32  +9.76  commanded      12.52 +10.69  commanded
   2.35  +8.82  mid-hold  MERGED   15.46  +9.31  §185 event
   6.92  +9.62  commanded      18.12  +9.62  commanded
   7.96  +8.66  mid-hold  MERGED   21.08  +9.17  §185 event
```

**Three limits, none previously stated.**

**1. The threshold margin is +1.17 dB, thinner than either of us claimed.** The
quietest surviving event rises 9.17 dB against an 8 dB threshold. Not the ~1.6 dB
implied by centred-window figures, and **not negative, as my own −3 dB numbers
implied** — those were measured against a *2 s lookback minimum* instead of the
detector's `run_min`, so they described a model of the detector rather than the
detector, and **they contradicted the result they were offered as support for**:
a 6.1 dB rise cannot trip an 8 dB threshold, yet the events were being reported.
An internal contradiction between a number and its own conclusion is the cheapest
error signal available, and it took a peer to point at it.

**2. A commanded note survives by 0.061 s.** Events at 15.46 and 18.12 are 2.66 s
apart against a 2.60 s guard. A slightly longer `HOLD` merges a **commanded note**
into the preceding re-articulation; the capture then reports a missing note, the
spacing gate correctly calls it `mislocated`, and nobody ever finds the reason.

**3. Two genuine mid-hold events are dropped by the guard alone** — +8.82 and
+8.66 dB, both ~1.03 s after their note-on, §187-class swells, well above the
rise threshold and invisible purely because of merging.

**The guard is now the only absolute-time constant left in a rule rebuilt to be
relative**, and it is doing real suppression rather than de-duplication. Stated
limit, not a proposed change — it genuinely stops a long attack re-firing:
**events closer than `HOLD + 0.6` to a preceding event are silently dropped,
whatever they are.**

**Method note (s3ked's, and the reason this was findable): keep raw per-event
measurements next to conclusions.** Their original per-event rises survived three
detector rewrites and were the only fixed point available to check any of them
against. Every derived figure moved; the measurements did not.

### PENDING RE-MEASUREMENT — every corpus figure below predates the clamp fix

**All corpus numbers recorded in the [§FAILOPENCHECK](FAILOPENCHECK) sections were measured with
the clamped detector**, which could not see a quiet event whose local floor sat
under `peak − 40 dB`. Each therefore **under-counts by construction**:

- the **245 → 19** blast radius of the classifier defect,
- the **two-population** lag split (route elevation vs single outliers),
- the lag distribution (median +0.019 s, p90 +0.186 s, ~2 % above 0.35 s),
- **"43 of those 44 hold the full four notes"** — the *44* is the old rule's own
  output and stands, but the corroboration that they hold exactly four came from
  the clamped build and may under-count,
- the **812 / 1340 → 0 / 1339** early-onset counts: the *conclusion* is
  structural and safe (a causal window cannot report an edge before it happens,
  whatever the counts), but the tallies themselves are from the clamped build.

**Not everything is invalidated, and the distinction is the point.** A figure
describing the **old rule's own output** is a property of that algorithm and
survives. A figure the **new detector was used to establish** does not. Blanket-
flagging would have thrown away the founding measurement along with the stale
corroboration of it.

**Record the instrument version beside every measurement** (s3ked). Tonight one
capture legitimately yielded **1, 4 and 6** onsets — absolute rule, clamped
relative rule, fixed relative rule — and nothing but a timestamp distinguishes
which build a recorded number came from. A count without its instrument is not a
measurement.

The two-population *structure* is expected to survive — it concerns lags on
captures that track the grid, which the clamp does not touch — but **expected is
not measured**, and it is recorded here as pending rather than quietly re-run.

**Why flag rather than re-run and compare:** a fail-open defect makes every
number look better, so agreement after a re-run is not evidence of anything. A
peer recounted 45 captures on the clamped build, got `over = 0`, and nearly
recorded it as an improvement. The same trap applies to every figure above.

### The absolute floor survived inside the relative check, as a clamp on the minimum

**A fail-open regression I introduced with the relative rewrite, found by s3ked
2026-09-08.** The floor did two jobs, and only one was intended: it withheld
triggering in silence (right), and it also **reset `run_min` whenever the
minimum had fallen below `peak − 40 dB`** (wrong). So a quiet event whose local
floor sits *under* the absolute floor had its rise measured from a truncated
baseline:

```
  MPC_to_AKAI_009, the capture a live finding rests on
    event 15.44 s   real rise +6.1 dB   ->  seen as  -3.2 dB   MISSED
    event 21.06 s   real rise +7.7 dB   ->  seen as  -1.5 dB   MISSED
```

**Same failure class as the absolute-hysteresis bug this replaced, arriving by
the opposite door.** There, a capture whose envelope never fell far enough never
re-armed. Here, one that falls *too* far has its minimum truncated. Both are an
absolute level defeating a check that is supposed to be relative — and this one
**fails open**: the capture returned four onsets for four notes and read clean.
A peer recount of 45 captures returned `over = 0` and was nearly recorded as an
improvement.

Fixed by tracking the running minimum over **every** sample and using the floor
only to withhold a trigger. The capture now reports 6 onsets, classified
`(4 expected, 0 mid-hold, 2 post-note-off, 0 unassigned)`.

**Fixing it exposed a second defect, in the spacing gate written an hour
earlier.** A genuine extra event *subdivides* the spacings, so a contaminated
capture read as `mislocated` — and would have been dismissed as supporting
nothing, **suppressing exactly what the harness exists to report**. Testing
consecutive differences was the wrong test. The gate now looks for a
**subsequence on the grid covering all commanded notes**, which is still
grid-free (it uses the spacing constant, never `t_on`), and distinguishes:

| onsets | verdict |
|---|---|
| 4 notes + a genuine extra | `ok` — classify the extra, do not dismiss the capture |
| 3 of 4 notes on the grid | `mislocated` — one note unlocated, per-note quantities unsupported |
| a constant grid that isn't the commanded one | `grid_mismatch` — suspect the caller's constant |

**The lesson both defects share:** a rule written to be relative is only relative
where no absolute constant touches it. The floor was three characters of
`continue` and it reintroduced the whole failure class.

### The spacings gate every onset verdict, and need no schedule at all

**The cheapest and strongest check in the harness, available to both sides all
night and taken by neither** (s3ked, 2026-09-08). The commanded spacing is
`PRE + HOLD + GAP` — known exactly, constant, identical for every note — so the
differences between consecutive onsets must equal it. **Three subtractions, no
`t_on`, no `marks`, no schedule reconstruction.** That is what makes it stronger
than everything else here: it cannot be defeated by a wrong grid, because it
never consults one.

```
  typical capture     5.60  5.60  5.60
  merging capture A   5.49  5.45  5.92
  merging capture B   5.46  5.82  3.77     <- one onset arrives 0.65 s EARLY
```

**A delay cannot make a note early.** On quiet, erratic material the detector
triggers wherever the signal swells 8 dB above its running minimum, and that is
simply not the note-on.

**Consequence, and it demotes the previous section.** A capture failing this
supports **no** onset-derived quantity — not a count, not a position class, and
not the lag `_guard_margin` is computed from. So the margin warning was firing
hardest on exactly the captures where **its stated reason was wrong**. The
warning stays correct ("do not read this as clean"); the reason moves.

**Two failure kinds, separated for one extra line:**

| spacings | kind | where the fault is |
|---|---|---|
| `[3.40, 3.40, 3.40]` | `grid_mismatch` | **the caller's constant** — the detector tracks a grid perfectly, just not this one |
| `[5.46, 5.82, 3.77]` | `mislocated` | the detector — it is not finding the notes |

Reporting both as "does not track" would send someone hunting a detector fault
that is really a wrong constant.

**Strictly more sensitive than the margin:** `krorig_600` passes the margin at
+0.185 and fails the spacing gate. Checked first at the call site, and pinned.

### The margin is per-capture, so the harness now measures it instead of quoting one

Both sides published a corpus bound for the guard margin and both were corrected:
mine was the edge of a `abs(t − t_on) < 0.5` collection window read as a maximum;
s3ked's `0.198 s` was eight captures on two programs. Re-measured, **both corpora
carry lags past 0.35 s** — ~2.2 % here, 0.8 % there — and one offender is a file
a live finding rests on.

**The rule that came out of it (s3ked's): a corpus bound is the wrong SHAPE of
claim.** However carefully measured, it says nothing about the capture in front
of you. The margin is a property of one capture and must be measured there.

`_guard_margin()` now returns `(worst detection lag, margin)` for the capture
being analysed, and the call site **warns when the margin is ≤ 0**: that capture
cannot report a post-note-off event at all, because the note's own onset was
placed late enough that such an event falls inside the merge guard and moves no
count. Reading its count as clean is reading the method's blind spot as a result.

Real captures that fail it: `mpc_prog0_recheck_000` (L = 1.184 s, margin
−0.834), `mx11_mpc_to_e4b_000` (L = 1.102 s, margin −0.752).

**And L cannot be predicted from a patch parameter.** It is set by how fast the
signal clears its *first 8 dB* — two programs at the same nominal `ATTAK1` 99
measure 0.152 s and 0.488 s. A slow first 8 dB is a different property from a
slow attack, and **only the second is visible in an envelope field**, which is
why this has to be measured per capture rather than inferred.

**The shared tell, worth carrying:** both bad numbers *stopped exactly where the
method stopped* — a maximum sitting suspiciously at a collection window's edge,
a sweep whose headroom collapsed at its last point. A statistic that terminates
at the instrument's bound is reporting the instrument.

### The harness now has a test file, and its negative control found the argument

`~/temp/matrix/test_onsets.py` — 12 checks. Two rules, both chosen because their
absence is what let three defects through:

1. **At least one case passes REAL DETECTOR OUTPUT from a REAL CAPTURE.** The
   classifier's defect survived five hand-written cases because every onset time
   in them was typed by hand and sat comfortably inside a note window. Testing
   the logic and not the interface is the same shape as verifying a write by
   reading back the field you wrote.
2. **At least one case is a negative control that makes the check FIRE.** A suite
   of clean cases cannot tell a working check from a dead one.

The stale centred-envelope times are **kept, relabelled** (s3ked): "times from a
centred envelope, must not be silently accepted". They are the only case
exercising a non-zero `lead_tol`, so rewriting them to causal values would delete
that coverage.

**The negative control failed on its first run and the TEST was wrong** — the
burst was placed at 4.2 s, inside note 0's `post_off` window (note-off 3.30 plus
1.5 s), so it is a re-articulation by the classifier's own definition.

**Corrected to 5.3 s, it produced the demonstration this whole section had been
asserting.** 5.3 s falls within the 2.6 s merge guard of note 1 at 6.91, so note
1 merges into the burst. The capture then reports **four onsets for four notes**
— and classifies **(3 expected, 0 mid-hold, 0 post-off, 1 unassigned)**.

**A count-only check reads that capture as clean: contaminated, right count, no
warning.** That is the fail-open case, reproduced deliberately in a fixture
rather than discovered after the fact, and it is caught only because position is
checked and not just arithmetic. Both assertions are pinned.

**s3ked's one-line synthesis, which covers all three defects and the botched
verification of the fix:** *a real component checked against a model of its
neighbour instead of against the neighbour.* Their measurement origin, their note
grid, this classifier, and this classifier's own blast-radius check.

**How it was introduced, which is the transferable part.** The classifier was
tested on five hand-written cases including a deliberate contamination case, and
all five passed — every onset time typed by hand, sitting comfortably inside the
windows. **It was never once fed the output of the detector it exists to
consume.** That is the same shape as verifying a write by reading back the field
you wrote: the logic was tested, the interface was not.

**Retracted, for the same reason:** an earlier version of this section reported
"worked through on the capture that triggered it — 6 onsets, expected=4,
mid-hold=1, post-off=1, unassigned=0". That used a **reconstructed schedule**,
not the capture's real `marks`, so it was hand-made input wearing a real
capture's name. The real schedule is `0.25 + 0.45 + PRE` then `PRE+HOLD+GAP`
per note. Any position-based verdict recorded before the tolerance fix should be
re-derived, not cited.

**A near-miss on the cause, recorded because it was caught before it was
written down.** The obvious reading of the swell is tremolo, and its dominant
modulation reads 0.25 Hz by FFT. The program's own LFO is at **5.89 Hz and zero
depth** — 24x faster, and muted. The FFT peak came from two to three cycles in a
12 s window, which cannot establish a rate. Cause undetermined; the untested
candidates are the material's own content and beating between overlapping
keygroups.

### The compounding, which neither side could see alone

A long attack means the previous note's release still dominates at the next note-on.
That **moved s3ked's measurement origin late** (biasing `t50/t90` toward the
exponential they were rejecting) and **held our envelope above the re-arm level**
(merging their notes away). One cause, two instruments, both failing quietly. The
design rule that follows is s3ked's and is tighter than ours was: **the hold must be
long enough that the notes separate**, which strictly implies — and is not implied by
— long enough to reach the plateau.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
