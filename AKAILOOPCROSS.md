# §AKAILOOPCROSS — the pool-base conclusion is REFUTED BY THE CORPUS; loop_start is the suspect (2026-08-18, REOPENED)

> **This finding was withdrawn.** It is kept for the trace of how it was reached and why it failed; do not build on it.


**Three artefacts that cannot all be true, recorded before any of them is
explained away.**

**What the machine says** (s3ked, S3000XL):

* its own selected-program register reads **PRGNUM 122** after the program
  change — the machine naming its own selection, not an inference from audio
* a 25 s hold runs to 25.20 s with no discontinuity at 20.00 s, so the thing
  sounding is **looped**, which excludes the 20 s pink one-shot at PRGNUM 121
* the resident sample names read back **distinct**, so no collision in that pair
* the audio measures lag-1 +0.863, matching our written pink's +0.868

**What the image says**, by two independent extraction routes:

```
parser:  NOISEWLP.S3  stored 'NOISE W LOOP'  lag-1 -0.0024  white
raw:     header@0x0036a000  PCM@0x0036a0c0   lag-1 -0.0021  white
         header@0x0051a000  PCM@0x0051a0c0   lag-1 +0.8684  PINK  ('NOISE P LOOP')
```

The raw route searches the image bytes for the stored name and reads PCM at
`header + SAMPLE_HEADER_LEN`, so name and audio necessarily come from the same
physical object — the failure mode s3ked proposed. The two loop samples are
**1.8 MB apart** on the image with the one-shots between them, so an
off-by-one-directory-entry read is not available as an explanation either.

**One real slip found while checking, which changes nothing:** the PCM slice had
been `0x8a+0x2e = 0xB8` where `SAMPLE_HEADER_LEN` is `0xC0`. Eight bytes. It did
not affect any measurement, but it was an unverified offset, which is what the
challenge was actually about.

### SETTLED HALF: the served content IS crossed, at sample level

s3ked cross-correlated the captures, with controls:

```
CONTROLS
  120 ref vs itself      +1.0000 at lag 0
  120 white vs 121 pink  +0.0335
THE TEST
  PRGNUM 122 capture vs 121 PINK   +0.9992 at 0.8 ms
  PRGNUM 122 capture vs 120 white  +0.0330
  PRGNUM 123 capture vs 120 WHITE  +0.7329 at 1.7 ms
```

+0.9992 is the same waveform, not a similar one, and no spectrum is read
anywhere — so the pink/lowpassed-white confound is irrelevant to it. (Their first
attempt failed its own control: a 64-sample lag grid never landed on lag 0, so a
signal against itself scored −0.008 while still giving +0.43 for the real pair.
That is how correlated pink is, and why the control mattered.)

**So both facts stand: the disc is correct and the machine serves crossed
content.** No single artefact is being discounted.

### The disc is now verified at EVERY level, including the machine's own route

s3ked's hypothesis was that the directory entries might carry each other's start
blocks — which would satisfy both findings, since the parser and the raw search
both read a file's bytes rather than following the directory. Tested by parsing
the 24-byte entries and following each start block:

```
entry NOISEW1S  start blk   5 -> 0x0000a000  header 'NOISE W 1SHOT'  white
entry NOISEP1S  start blk 221 -> 0x001ba000  header 'NOISE P 1SHOT'  PINK
entry NOISEWLP  start blk 437 -> 0x0036a000  header 'NOISE W LOOP'   white
entry NOISEPLP  start blk 653 -> 0x0051a000  header 'NOISE P LOOP'   PINK
entry NOISEWS1  start blk 873 -> 0x006d2000  header 'NOISE W SHOR'   white
entry NOISEWSL  start blk 895 -> 0x006fe000  header 'NOISE W SHOR'   white
```

Entry -> start block -> header name -> audio, correct at every link. The
hypothesis was the right shape and is not the fault.

### TESTED AND DISPROVEN: this is NOT [§AKAINAME12](AKAINAME12) — they are two defects

The hypothesis below was that the duplicate stored name was the only abnormal
condition in the volume and might have disturbed the machine's name table.
**s3ked tested it and it is wrong.** They CLR'd and loaded only the four 20 s
files individually, so the colliding pair never entered memory — resident
duplicate names: none — and the crossing persisted:

```
CONTROLS
  120 vs itself          +1.0000 at lag 0
  120 white vs 121 pink  +0.0343
THE TEST
  PRGNUM 122 'NOISE W LOOP' vs 121 PINK   +0.9818    matches pink
  PRGNUM 123 'NOISE P LOOP' vs 120 WHITE  +0.9144    matches white
```

Peak levels agree independently: white returns at −9.5/−9.2 dBFS and pink at
−17.6/−17.3, and 122 sits on the pink level.

**The rebuild fixes [§AKAINAME12](AKAINAME12) and NOTHING ELSE. The crossing will still be
there afterwards.** Recorded explicitly at s3ked's request, because "the rebuild
fixed both" is exactly the story that gets told later.

### ALSO DISPROVEN: there is no data pointer in the sample header

s3ked's next hypothesis was that the header might carry its own pointer to the
audio — which both extraction routes would have missed, since both assume the PCM
is contiguous at `header + SAMPLE_HEADER_LEN`. Diffing the full 192-byte headers:

```
1 differing byte out of 192
0x09:  NOISEWLP 33 (0x21 'W')    NOISEPLP 26 (0x1a 'P')
```

Character 7 of the name, and nothing else. No `u16`/`u24`/`u32` differs anywhere,
so nothing can carry the 0x1B0000 block distance between them. **The stronger
form:** if a data pointer existed it would have to be *identical* in both, and
then both would play the same audio — which they demonstrably do not.

### The disc is now exhausted

Following s3ked's point that the directory had been followed to the header but
not the header to the data, the one remaining partial check was closed too — zone
1 of keygroup 1 had been read and the rest assumed:

```
all six programs: 1 keygroup, zone1 correct, zones 2-4 empty
```

Verified end to end: entry → start block → header → name → PCM → program →
keygroup → all four zones. **Nothing on the medium is wrong**, and the machine
still serves crossed audio for the loop pair while serving the one-shot pair
correctly.

### AMENDED 2026-08-18 — the rule is NARROWER than stated, and was UNDER-DETERMINED

`SDZERO` (partial loops) does **not** reproduce the off-by-one:

```
prg  names      period   sounding
 94  LOOP 3S       --    SILENT
 95  LOOP 4S    4.000    its OWN
 96  LOOP 5S    5.000    its OWN
 97  LOOP 7S    7.001    its OWN
```

Three of four looped programs play the sample they name. Only the first loaded
is silent. So the observed behaviour there is "the first-loaded looped sample is
silent, the rest are correct" — not the rule below.

**And the CALNOISE evidence could not have established that rule anyway.** On
that disc each one-shot and its matching loop carried IDENTICAL PCM — a
deliberate choice of this project's own bench disc, and the cross-correlation
test was then proposed *resting on* that sharing. It made the observable
two-valued (white or pink) while the question was four-way: "122 sounded pink"
cannot separate slot 1 from slot 3, so **"plays the slot before" and "plays the
slot after" fit that data equally**. The rule was under-determined in its central
claim, not merely over-generalised. (`SDZERO` does rule out `+1`: at slot 0 that
reading predicts LOOP 4S, and the capture is silent.)

**The lesson worth keeping, in s3ked's words:** careful analysis cannot exceed
what the instrument can express, and the instrument's limits are usually
invisible from inside the analysis. The two-valued observable was a property of
the disc supplied, not of the method applied to it, and neither project noticed
until the constraint was load-bearing.

> **REOPENED WITHIN THE HOUR. Jan asked whether the corpus represents this, and
> it does not.**
>
> ```
> 768 factory volumes with samples
> the FIRST sample in directory order is LOOPED in 700 of them   (91.1%)
> ```
>
> If "a looped sample at the pool base does not play" were a property of the
> machine, **nine in ten commercial library discs would have a silent first
> instrument.** That would be notorious, not a discovery. The conclusion below is
> therefore wrong as stated, however clean the measurement was — and the
> measurement is not in doubt; its *generalisation* is.
>
> **What is actually different about our discs:**
>
> ```
> FACTORY looped samples, loop_start == 0 :   1.2%   (204 of 16493, S3000 only)
> OUR bench discs                          : 100%   -- every loop we have written
> ```
>
> Factory loops start INSIDE the sample, at a sustain point. Every loop this
> project has ever written starts at frame 0. Restricted to real S3000 material
> with a genuine loop, the number of factory volumes whose FIRST sample is looped
> with `loop_start 0` is **six across 43 discs — and all six carry
> `loop_length == 1`**, degenerate rather than looped.
>
> **No factory volume is in the condition our silent samples were in.** That is
> the answer to "why is this not common knowledge": nobody makes discs like ours.
>
> **The test, which needs no disc** (Jan's suggestion, and the method lesson
> applied): write `loop_start` on the RESIDENT sample over SysEx and replay — the
> same route that settled the rate question in twenty minutes. `loop_start = 1`
> is the sharpest probe, since a single frame separates "at the base" from "not
> at the base" with everything else identical.
>
> **THE FIX IS PULLED BACK PENDING THAT.** Reordering our volumes to put a
> one-shot first makes them unlike 91% of factory volumes, to dodge a symptom
> whose cause we had wrong. If `loop_start` is the trigger, the correct fix is to
> stop writing `loop_start 0` — a different change, in a different place, and
> much closer to what the format evidently expects.
>
> **A standing rule for the probe, Jan's, 2026-08-18:** a SysEx write must be
> **re-read and confirmed** before anything is concluded from what follows. A
> capture cannot distinguish *"the write took and the hypothesis is wrong"* from
> *"the write never took"*, and only the readback can. Read the NEIGHBOURING
> fields too — if setting `loop_start` also moves `loop_length`, the result
> belongs to two changes and would be credited to one.
>
> This is not a general caution. `loop_start` has obvious constraints (below the
> loop end, below the sample length), so it is a plausible candidate for silent
> clamping — and we know this machine *accepts* without validating (255 written
> to byte `0x01`, read back as 255) but nothing yet says a write is never
> silently dropped. A value that will not stick would itself be a finding worth
> more than the capture.
>
> **The lesson, and it is Jan's:** ask whether the corpus represents a finding
> before building on it. A hardware measurement can be perfectly real and still
> not generalise, and 16493 factory samples were sitting on this disk the whole
> time.

### THE MEASUREMENT (sound) AND ITS GENERALISATION (refuted)

**A LOOPED sample placed at the base of the sampler's object pool does not play
correctly — sometimes silence, sometimes degraded non-periodic audio. Move it off
the base and it is fine.**

The decisive pair. Same volume, same file, same lone-loop arrangement, same
loader, byte-identical loop record; only the address differs:

```
SOLO LOOP at SLOCAT 131072 (the base)   SILENT   -72.8 dBFS
SOLO LOOP at SLOCAT 483872              PLAYS    -8.2 dBFS, period 5.000 s
                                                 at corr 0.967
```

**"Positional, not ordinal" OVERSTATES IT, and Jan's question is what exposed
that.** In every test the two properties moved together:

```
SOLOLOOP alone           loop is 1st loaded AND at the base    silent
SOLOSHOT then SOLOLOOP   loop is 2nd loaded AND above the base plays
```

The machine assigns addresses in load order, so **a sample cannot be first
without landing at the base.** The two are not merely unseparated by our tests —
they may be structurally inseparable by any ordinary load. Telling them apart
would need something artificial: load two samples, free the first, and load a
loop into the freed space.

So the supported claim is the narrower one: **a looped sample that is the first
one loaded — and therefore the one at the base — does not play correctly.**
Which of the two is the operative property is open.

**This changes nothing about the fix.** Emitting a one-shot first makes the loop
neither first nor at the base, so it is correct under either reading. The
distinction would only matter for explaining the mechanism, which we do not have
either way: nothing here says *why* — a wrap in the loop-pointer arithmetic, a
reserved region below 0x20000, an off-by-one at the boundary, all remain
possible and none is evidenced.

Everything trustworthy fits: `SDZERO`/`SDADDR` (loop at base, silent),
`SOLOLOOP` (both loaders, silent), `WHOLELOOP`/`PARTLOOP` bulk (one-shot at base,
all correct), `PARTLOOP` item-loaded (loop at base, **degraded** — correlation
0.29 against 0.77–0.99 everywhere else, and playing neither of the other resident
samples). That last one had looked like a counter-example until s3ked asked what
it was *actually* playing rather than accepting that it made a noise.

**Two loose ends closed by the same finding:**

* `SLOCAT` is [§AKAISDATA](AKAISDATA)'s field at header `0x16-0x18`. The machine recomputes it
  and ignores what we store — which is exactly why `SDADDR` played identically to
  `SDZERO`: both had their loop placed at the base by the loader whatever address
  we wrote. That result becomes a corroboration rather than a dead end.
* The resident loop record is **byte-identical to what we wrote**, field for
  field (`loop_start 0`, `loop_length 220500` at `0x2c`, `loop_times 9999` at
  `0x30`). s3ked's `0x2a` reading had straddled the 16-bit fraction and the low
  half of the length; our layout is correct.

### THE FIX, in the writer

`build_akai_volume` now emits an **unlooped sample first** when the volume has
one. Under the bulk load a user performs from the front panel the machine takes
directory order, so the one-shot takes the base and no loop can land there.

Deliberately a **reorder, not a filter**: nothing is added, removed or altered. A
volume with no one-shot at all is left exactly as it was and **warned about**,
because inventing a dummy one-shot to occupy the base would put content on the
disc the source never had.

**Not verified:** whether the machine assigns the base to the first *directory*
entry or the first *sample* entry. Our volumes have always emitted samples before
programs so the two have never differed — and the fix is correct under either
reading, since the sample moved to the front is both.

**Still wanted:** hardware confirmation of a *converted* volume ordered this way.
The mechanism is confirmed; the fix built on it is not yet.

### SUPERSEDED: THE SLOT-0 RULE IS CONTRADICTED — DO NOT CITE IT (2026-08-18, later the same evening)

**A loop at slot 0 sounded.** s3ked loaded items individually, choosing the
order, and put a LOOP first:

```
samples loaded : LOOP 3S, SHOT 2S, LOOP 4S     -> a LOOP at slot 0
prg  names     slot   peak    lasts   reading
 85  SHOT 2S      1   -8.5     1.90   correct
 86  LOOP 3S      0   -0.0    12.70   SOUNDED
 87  LOOP 4S      2   -8.2    12.40   3.500 s, its own, correct
```

So the rule stated below is **not supported** and must not be used. It is left
visible rather than deleted, because the observations it was built on are real
and the next rule has to explain them too.

**One thing it DID settle, and that survives:** "the first loaded LOOP is silent
wherever it sits" is false — on `WHOLELOOP`/`PARTLOOP` the first loaded loop sits
at slot 1 and sounds. That was one of the two premises the writer-side workaround
needs, and it holds.

### STEP BACK (2026-08-18, at Jan's request): the method is the problem, not the disc

**The load-method hypothesis is already contradicted by data we had.**

```
SDZERO / SDADDR    4 samples, BULK, loop at slot 0     SILENT
PARTLOOP items     3 samples, ITEM, loop at slot 0     SOUNDED
CALNOISE 'alone'   1 sample,  ITEM, loop at slot 0     SILENT   <-- same loader
```

Rows two and three share a loader and disagree, so the loader is not the whole
story. What they do not share is the number of resident samples. That is one
observation and not a rule — the point is that the hypothesis we were about to
spend a crossing on was already refuted by a capture taken hours earlier, and
nobody re-read the old data before proposing the next test.

**A control was never run:** every "alone" observation used a LOOPED sample, so
"a lone looped sample is silent" and "a lone sample is silent" are not separated
by anything we have. `SOLOLOOP` / `SOLOSHOT` now exist for exactly that — same
seed, same audio, same length, differing only in `SPTYPE` and the loop record.

### THE METHOD CHANGE, which is the real answer

Every investigation today compared **files on a disc** against **captures from a
speaker** and inferred what happened in between. Each round therefore cost a card
crossing, and the inference step is where all three withdrawn rules died.

**The machine will say what it loaded, and the one question that matters has
never been asked: in a silent case, what does the RESIDENT sample's loop record
say?**

```
read before playing any note, in a silent AND a sounding configuration:
    resident loop record    loop start, loop end, loop times, SPTYPE
    resident data address   header 0x16-0x18, which the machine recomputes
```

A difference there is the mechanism, read directly rather than triangulated
across two discs. No difference is nearly as valuable: it excludes the whole
class and points at the data address or the voice allocator instead.

**Why it took until now, which is the transferable part.** A disc-building loop
was available and each round produced a clean-looking result, so building became
the method. Reading the machine's own state was always cheaper, needed no
crossing, and was reached for only when a disc could not answer. **The tool that
is already working is the one that stops you looking for a better one** — and
three of the day's rules were wrong in ways only the next disc revealed, which is
exactly the cost of an inference-heavy loop that feels productive.

### SUPERSEDED: the live hypothesis was the LOAD METHOD, not the slot

The variable s3ked can see between the runs:

```
SDZERO / SDADDR   bulk: all samples, then all programs   -> loop at slot 0 SILENT
this run          per-item, chosen order                 -> loop at slot 0 SOUNDS
```

Every observation of the silence is consistent with that split. **If it holds,
the fault belongs to the bulk loader rather than to slot 0.**

**AGREED BY BOTH PROJECTS after an exchange that went the other way.** s3ked
first held that a loader-dependent fault is not something a file writer can order
its way around, then corrected it: *"I collapsed 'the loader is the variable'
into 'the loader is opaque to us', which does not follow at all."*

**And the meta-point they drew from it is worth more than the correction**, because
it names a failure this project has no habit of watching for:

> An overstated limitation is as wrong as an overstated finding, and it is easier
> to get away with, because nobody argues with someone talking their own result
> down.

Every other correction today ran the usual way — a claim was too strong and got
narrowed. This one ran backwards: a capability was written off too early, and the
under-claim went unchallenged for longer than an over-claim would have, precisely
because it sounded like caution. Scepticism aimed only at optimism is not
scepticism.

**Note what that does NOT do: it does not kill the writer-side workaround.**
Under a bulk load the machine takes directory order, and directory order is
`build_akai_volume`'s — so emitting a one-shot first still puts a non-loop at
slot 0 for exactly the load path where the silence appears. A user loading a
whole volume from the front panel is doing the bulk load, which is the case that
matters. The workaround would be unnecessary for item loads and effective for
bulk ones.

**The test, no rebuild needed:** CLR and bulk-load `PARTLOOP`, then CLR and load
the same five items individually in directory order. Same slots, different
loader. If the silence follows the loader, slot 0 is a red herring.

### THE PATTERN, and it is not about discs (s3ked's framing, kept verbatim in substance)

Two of this project's own instruments limited conclusions today in ways invisible
from inside the analysis, and **both flaws were in the SAFEGUARDS rather than in
the experiments**:

* CALNOISE's shared PCM was in the thing meant to *identify content*
* the harmonic overlap was in the thing meant to make a leak *unmissable*

An experiment gets re-derived every time someone reads it. **A safeguard is the
one part nobody re-derives** — it is trusted precisely so that attention can go
elsewhere — which is what makes it the expensive place to be wrong. Both faults
here were silent, plausible, and load-bearing for hours.

The corollary for this project: a check must be verified in both directions
before it is relied on, and the properties it *claims* must be tested as
arithmetic, not asserted in prose. "The period sets are disjoint" was true and
insufficient; nobody had asked whether their harmonics were.

(s3ked adds that their detector's argmax and my period set had to coincide to
produce the false leak — either alone would have been caught. That is true and
does not soften it: safeguards fail together because each is trusted to cover
the other.)

### An anomaly worth its own look: the hot, poorly-correlated capture

PRGNUM 86 sounded at **−0.0 dBFS with 0.01% pinned**, where every other capture
sat at −8, and its autocorrelation peaked at **2.542 s with only 0.29** where
everything else gave its own period to three decimals at 0.77–0.99. The written
files are all peak 0.350 — verified — so the level difference is not in what we
wrote.

**Both symptoms fall out of one cause: two voices sounding instead of one.** Two
copies of the same noise at different phase sum to roughly +6 dB (−8.5 + 6 ≈
−2.5, and clipping would take the rest of the way to 0.0) *and* smear the
periodicity, because the autocorrelation of a sum of two offset copies is much
weaker than of either alone. Clipping alone would not explain a correlation
collapse from 0.98 to 0.29.

If that is right it is a second finding hiding inside this one, and it is
testable on the capture already taken: cross-correlate it against itself and look
for **two** peaks rather than one.

### SUPERSEDED RULE, kept for the observations it must still explain

`WHOLELOOP` and `PARTLOOP` came back **indistinguishable** — every loop plays
its own sample in both — so **loop extent is excluded**. And the one-shot placed
at slot 0 **sounds**, in both volumes, stopping at 1.90 s as a 2 s one-shot must.

```
A LOOPED sample at slot 0 is silent.
A loop at any other slot plays its own sample.
A one-shot at slot 0 sounds.
```

Every trustworthy observation fits: `SDZERO`/`SDADDR` (loop at slot 0 silent,
loops at 1-3 correct) and `WHOLELOOP`/`PARTLOOP` (one-shot at slot 0 sounds,
loops at 1-4 correct). **CALNOISE is excluded** — its shared PCM means nothing it
showed can be trusted, by the criterion set before the result was known.

So the bug is bounded to **one silent instrument per volume, and only when the
first thing loaded is a looped sample** — far smaller than the "every sustained
instrument plays the wrong sample" this started as.

**A workaround we control:** slot order is directory order, and the directory
order is `build_akai_volume`'s. Emitting a one-shot first would avoid the fault
entirely for any volume containing one. Two things must be confirmed before
building it, and both were asked rather than assumed: whether it is *slot 0* or
*the first loaded LOOP* (identical on every disc so far), and whether it follows
the sample's slot or the program's load order.

### A DESIGN FLAW IN THE DISJOINT-PERIOD DISCS, found by s3ked

The period sets were chosen pairwise disjoint, and that is **not sufficient**:

```
2 x 2.5 = 5.0   in the other set
2 x 3.5 = 7.0   in the other set
```

An autocorrelation detector taking the **argmax** can score a harmonic above the
fundamental on a clean loop, so two captures were flagged as cross-volume leaks
by the very check built to make a leak unmissable. **The check manufactured the
alarm it existed to prevent** — the second time in one day that a disc of this
project's own making constrained a conclusion invisibly from inside the analysis.

Two fixes, both adopted:

* **Take the FIRST autocorrelation peak above threshold, never the largest.** A
  fundamental is always the earliest peak; harmonics are later by construction.
* **Choose period sets disjoint under integer multiples**, not merely pairwise.

CALNOISE v2 is rebuilt on both: six distinct seeds (highest correlation between
any two files 0.047), periods 2/5/7 with no collision under x2/x3/x4.

### SUPERSEDED hypothesis: loop EXTENT

The one structural difference left between the two discs is that **CALNOISE's
loops span the whole sample while SDZERO's span a part of it.** The sample-data
address is excluded ([§AKAISDATA](AKAISDATA): `SDADDR` ≡ `SDZERO`).

**This is not academic — our converter emits both shapes.** `auto_loop` finds a
sustain portion and produces partial loops, but a source whose own loop points
span the file is written through whole, and the real converted volumes on HD4
(`VF NEW` / `VF OLD`) hold **two whole-sample loops** among eighteen one-shots.

`~/temp/HD7_r4.img` carries `WHOLELOOP` and `PARTLOOP` to settle it: five
distinct seeds, no shared PCM anywhere, and **disjoint loop-period sets** —
3.0/4.0/5.0/7.0 against 2.5/3.5/4.5/6.5 — so a measured period names both which
sample sounded and which volume it came from, and a leak announces itself as an
impossible number instead of hiding as a plausible reading.

**Slot 0 in both is a ONE-SHOT** (s3ked's addition), because every disc so far
put a loop there and so could never separate "silent because it is slot 0" from
"silent because it is a loop". If it sounds, the silence belongs to looping.

### SUPERSEDED: the rule as first stated, at nine observations

**s3ked, §136 (their commit 784e3dc):**

> A LOOPED program plays the sample loaded immediately BEFORE the one it names.
> One-shots are correct.

Every observation of the evening follows, including all three silences — which
are simply the off-by-one reaching past the start of the pool when the named
looped sample is the first one loaded:

```
load W1S,P1S,WLP,PLP   122 names slot2 -> plays slot1 = P1S   PINK     observed
                       123 names slot3 -> plays slot2 = WLP   WHITE    observed
load PLP,WLP,P1S,W1S   122 names slot1 -> plays slot0 = PLP   PINK     observed
                       123 names slot0 -> plays slot-1        SILENT   observed
WLP alone              122 names slot0 -> plays slot-1        SILENT   observed
load WLP,PLP           122 names slot0 -> plays slot-1        SILENT   PREDICTED
                       123 names slot1 -> plays slot0 = WLP   WHITE    PREDICTED
```

The last two were written into the capture script's docstring **before** the
capture: measured −71.2 dBFS (silent) and slope +3.00 (white to two decimals) —
the exact reverse of what the same two programs did earlier, produced by nothing
but a swapped load order.

`SBADD` resolves correctly by name and is order-independent, so the *name* half
of the binding is sound; `0xFFFF` there simply means unresolved.

**Standing limit, recorded rather than discovered later:** not reproduced on
factory material. Until it is, "the S3000XL does this" is a claim about discs
written by one writer — ours.

### THE SAVES: the machine's own copies are CORRECT

`XCROSS 1` (four 20 s objects resident, crossing present) and `XCROSS 2` (one
sample resident, SILENT), both type-0 saves read back here:

```
XCROSS 1  NOISE W LOOP.S3  lag-1 -0.0023  white   zone1 -> 'NOISE W LOOP'
          NOISE P LOOP.S3  lag-1 +0.8685  PINK    zone1 -> 'NOISE P LOOP'
XCROSS 2  NOISE W LOOP.S3  lag-1 -0.0023  white   zone1 -> 'NOISE W LOOP'
```

Right audio, right name, right zone reference — **including in the silent
state**. So the fault is not in the medium, the directory, or the load into the
pool. It is in what the PLAY path binds to.

### ISOLATION: PRGNUM 122 alone is SILENT — neither predicted branch

s3ked loaded only `NOISEWLP.S3` + `NOISEWLP.P3`. Both load orders, three
captures: −69.9 / −71.2 / −72.8 dBFS against an −86 floor. Everything reads
correct while it is silent — zone `SNAME1` and the resident sample name match
exactly, `SLNGTH 882000`, `SSRATE 44100`, and free memory dropped 1.68 MB, so the
audio really is resident.

**A zone does not bind to a resident sample whose name it matches exactly.** That
is a failure to resolve, not a swap — and the "crossing" may be what that failure
looks like when other samples happen to be present to bind to instead.

### LEADING SUSPECT: the zone pointer at `zone_base+0x16`, which we null out

```
OUR DISC   all six programs        0xFFFF
XCROSS 1   PRGNUM 120 -> 36984
           PRGNUM 121 -> 36996     spaced 12 paragraphs apart
           PRGNUM 122 -> 37008     12 x 16 = 192 bytes = ONE SAMPLE HEADER
           PRGNUM 123 -> 37020     sequential in LOAD ORDER
XCROSS 2   PRGNUM 122 -> 36888
```

[§AKAIRESAVE](AKAIRESAVE) called this field "machine-owned and correctly left alone by us".
The overwrite was measured; **"correctly" was an inference from it and was never
tested.** If resolution of our `0xFFFF` is order- or slot-sensitive rather than
by name, both observations follow: wrong neighbour with four resident, nothing at
all with one.

### THE CORPUS ANSWER: 0xFFFF is normal, so the pointer is probably NOT the cause

With a real factory corpus available (43 discs), scanned properly through the
parser — **10 discs, 5628 programs, 90328 used zones**:

```
value at zone+0x16       count      share
0xFFFF                   31891      35.3%   <- what WE write
0x0000                   27121      30.0%
0x0a0a                   11299      12.5%
everything else          ~20000
```

**`0xFFFF` is the single most common value in factory material.** Writing it is
normal and is not our deviation. Two-thirds of factory zones carry one of the two
null-ish values, which reads as a scratch/RAM pointer that a disc simply carries
in whatever state it was saved in.

This does not fully exonerate the field — a factory disc carrying `0xFFFF` might
resolve correctly for some other reason — but it removes the explanation that
made it the leading suspect, namely "we write something no real disc writes".
**Recorded as evidence against my own hypothesis**, which is the reason the check
was worth running.

(`+0x16` is the last two bytes of each 24-byte zone, `_ZONE_OFFSETS` being
0x22/0x3a/0x52/0x6a — checked, so this is a real field and not name overlap.)

### A corpus check that FAILED FIRST, recorded so it is not repeated

Whether factory discs carry a real value there would settle whether `0xFFFF` is
our deviation. Our reader cannot parse the factory discs available locally — one
is recognised as an AKAI image and then every directory record is skipped as
"directory type 0x00" (its own TODO row). A raw-scan fallback appeared to work,
reporting 191 programs and a tidy pointer distribution of 1/2/3/4 —
**and it was false positives.** Its name validator only checked that bytes fell
in the AKAI charset range, which arbitrary binary passes, and the "zone names" it
produced read `408090 0 080` and `D0C0F0H0F0F0`. Discarded rather than reported.

The tell was in the output the whole time and only visible because the sample
rows were printed. A detector that reports a plausible distribution is not
evidence that it found anything.

**A second error compounded it:** the parser could read those discs all along.
The zero-program count that sent me to a raw scan was mine — it looked only for
S3000 type codes while the discs hold **S1000** volumes (`0x70` = 'p', the same
ASCII letter *without* bit 7). So a working component was blamed, a TODO row was
filed against it, and a hand-rolled replacement produced false data. The row has
been withdrawn rather than deleted.

### Next test: one sample, alone

CLR, load only `NOISEWLP.S3` + `NOISEWLP.P3`. Nothing to cross with.

* **plays pink** → the fault is in loading that single object; nothing is being
  swapped because there is nothing to swap with, and the machine is reading audio
  from somewhere other than where its entry points
* **plays white** → the crossing *requires* the other object present, which puts
  it in the pool or name table and makes load ORDER the next variable — then load
  the two in the opposite order and see whether it follows order or name

### The asymmetry is probably not evidence

```
whole-volume:  122->pink +0.9992   123->white +0.7329
single-file:   122->pink +0.9818   123->white +0.9144
```

The white side is lower in both. Likely a property of white noise rather than of
the swap: correlation against white is dominated by its **high frequencies**,
where most of its energy sits (+3 dB per octave band), and HF decorrelates fast
under even parts-per-million clock drift between two captures, while pink's
energy is spread evenly per octave and dominated by LF. **Testable on existing
captures:** lowpass both to ~2 kHz before correlating; if the white match climbs
toward the pink one it is drift, not information.

### SUPERSEDED HYPOTHESIS (kept for the reasoning): this defect and [§AKAINAME12](AKAINAME12) are ONE defect

The last two rows are the only abnormal condition in the volume: **two distinct
samples at distinct blocks claiming one 12-byte name**. The machine's name table
must do something with the second, and if that handling displaces or overwrites a
slot, samples *other* than the colliding pair can bind to the wrong data — with
every resident name still reading back correctly, which is what is observed.

Treating the two as independent defects was an assumption, and they were
introduced in the same build. **Test, no crossing needed:** load only the four
20 s files individually (LOAD SINGLE), leaving the colliding pair out, and repeat
the correlation. Correct pairing implicates the duplicate name and makes the
corrected disc fix both; still crossed means a genuine load-time or pool-level
fault.

**Also requested while the card is in:** save the loaded state to a scratch volume
so the machine's OWN copy can be dissected offline. If its copy has pink under
'NOISE W LOOP', the crossing is at or before load; if correct, the capture path is
implicated. Doing it before the answer is known is what stops a second crossing
being spent on it.

### The remaining asymmetry

+0.9992 for 122-vs-pink against **+0.7329** for 123-vs-white. A clean swap should
be symmetric. A loop seam falling inside one reference window would do it (the
20 s sample seams once per 20 s), as would the FILFRQ difference between swept and
unswept programs. If the load test returns "still crossed", this asymmetry is the
next thread.

### The test that should settle it

A property of the disc, built in for a different reason: **`NOISEW1S` and
`NOISEWLP` contain the same PCM** (both the `w` array), as do `NOISEP1S` and
`NOISEPLP`. One-shot and loop differ only in `SPTYPE` and the loop fields.

So a **sample-level cross-correlation of the byte-2 capture against the byte-1
and byte-0 captures** identifies the content outright — no spectral
interpretation, no lag-1, no slope. A filter lowers the correlation peak but
cannot move it to the wrong source. Awaiting that result.

### The largest uncontrolled variable

`lag-1` and a fitted octave slope **cannot separate these two shapes**:

```
true pink         flat across all nine bands
lowpassed WHITE   rises ~3 dB/band, then falls off a cliff above the corner
```

Both fit to a shallow slope and both push lag-1 high. And the two capture sets
are not obviously comparable: the one-shot captures (which read CORRECTLY) were
taken before the FILFRQ sweep, the loop captures (which read CROSSED) after it.
PRGNUM 120 was swept and left at 99, fully open; 122 and 123 were never swept and
still carry whatever default the writer wrote.

**Asked for, not assumed:** the nine octave-band values rather than the fitted
slope, and a FILFRQ readback at the moment of capture.

**Deliberately left unresolved.** The machine-register reading is the strongest
single artefact in the set and is not being discounted; the image is verified
twice by independent routes and is not being discounted either. Preferring one
now would destroy the only thing pointing at the answer — the same discipline as
[§AKAILOADTYPE](AKAILOADTYPE) one row up.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
