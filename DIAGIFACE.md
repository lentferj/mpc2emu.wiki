# §DIAGIFACE — the structured diagnostics interface, and the hole a consumer found


**`models/diagnostics.py`.** Writers and parsers `emit()` structured records
that a caller reads with `collect()`; existing stdout is preserved byte for
byte via `echo=`. Built because VinSamLib's conversion wrapper reads captured
stdout **only on an exception**, so every warning from a *successful*
conversion was discarded — which cost three sessions a day on a silent K2000
program whose cause was printed in the build log the whole time.

### 16 codes across six formats

    KRZ    KRZ_LAYERS_THINNED  KRZ_DRUM_PROGRAM  KRZ_COVERAGE_REMAP
           KRZ_ROM_ONLY  KRZ_ZONES_DROPPED
    AKAI   AKAI_KEYGROUPS_DROPPED  AKAI_LAYERS_SPILLED  AKAI_NAMES_SHORTENED
    E4B    E4B_ZONE_SAMPLE_MISSING  E4B_VELOCITY_SPLIT
    EIII   EIII_SAMPLE_LIMIT  EIII_PRESET_LIMIT  EIII_KEY_OVERLAP_SPLIT
    SF2    SF2_PRESETS_TRUNCATED  SF2_ENTRIES_DROPPED

### Two conventions, both learned the hard way

**1. `remedy` never names a CLI flag.** The consumer's GUI has no command line
and was rewriting our flag names by hand. Flags live in `detail['cli_flag']`.
Enforced by a test that walks the **AST** — a first version grepped the source
and was correctly rejected by our own consistency law, since a grep matches the
word in a comment that says "never do this".

**2. `content_lost` is a REQUIRED field on `Diagnostic`, not a `detail` key.**

This is the one worth reading. It began as `detail['content_lost']` with a test
asserting every **new** code carried it. VinSamLib read it as a consumer and
found the hole: they filter with `d.detail.get('content_lost')`, which returns
`None` for the five codes written before the convention — **and `None` is
falsy**. So `KRZ_DRUM_PROGRAM`, the silent instrument this entire interface
exists because of, filtered as *"nothing lost"*. So did `KRZ_ZONES_DROPPED`,
whose name is the loss.

**The test passed the whole time, because it was scoped to new codes. Review
passed too, because no single emit site looked wrong.** The defect was in the
gap between the rule and its coverage, which is exactly where a rule written as
a test rather than as a constraint tends to fail.

Their fix, taken as offered: **a required constructor argument**. Omitting it is
now a `TypeError` at the emit site rather than a `None` at the consumer's, every
existing code had to be answered to keep the module importable, and the property
holds for every future code with no test to maintain. *A detail key can always
be forgotten; a required argument cannot.*

### Why a bool and not an enum

Considered `lost / restructured / metadata`. Rejected on the consumer's
argument: an enum gives "restructured" as a comfortable resting place for a case
nobody thought hard about, and any consumer switching on three values breaks the
day a fourth appears. **The bool forces a yes/no at emit time and its meaning is
stable forever.**

Where the bool underserves, the answer is a NUMBER in `detail`, not a category.
`AKAI_LAYERS_SPILLED` is honestly `content_lost=False` — no audio is lost — but
an S3000XL counts programs, **keygroups** and samples against one pool of ~1006
resident objects, so a faithful restructure can still be what stops a volume
loading. It therefore carries `detail['keygroups_added']`, a number that can be
added to a budget. Same shape for `E4B_VELOCITY_SPLIT` (`voices_added`) and
`EIII_KEY_OVERLAP_SPLIT` (`layers_added`).

`KRZ_DRUM_PROGRAM` keeps every layer, so its bool is False unless the layer
clamp bites — but it is silent on every normal channel, so it carries
`detail['silent_on_normal_channel']` and a test pins that both of its paths do.

### The import codes, and a default worth questioning

`SF2_ENTRIES_DROPPED` is the important one. A preset entry that yields no zones
is dropped, **which renumbers every later entry** — worse than a shortfall at
the end, because a caller asking for "the 4th preset" silently gets the 5th.
VinSamLib wrote a whole alignment routine (`resolve_ordinal`) to survive it,
which refuses rather than guesses when alignment is ambiguous — one corpus
SoundFont carries the same name at nine positions. The code publishes
`detail['dropped_indices']`, replacing that with a lookup.

**Measured over the full local library, 504 readable SoundFonts:**

    SF2_PRESETS_TRUNCATED   12 files   largest 444 listed -> 64 imported
    SF2_ENTRIES_DROPPED      2 files   4 entries total

    444 -> 64   the largest SoundFont here
    219 -> 64   a large SoundFont
    204 -> 64   another large SoundFont
    200 -> 64   another large SoundFont
     ... 8 more, down to 66

**Both figures were independently reproduced by VinSamLib** over their own
446-file scan: the same 2 files and the same 4 dropped entries.

### Two corrections worth keeping, because both are the same mistake

**Theirs:** their original report of "27 dropped entries across a 25-file
sample" was **truncation counted as drops**. Re-running their scan with the
default `max_presets` shows `one SoundFont` at 91 listed -> 64 parsed —
a delta of exactly **27**. One file's truncation, recorded as a corpus-wide drop
figure. **The conflation of the two mechanisms in their own documentation is
also why they ranked import diagnostics fourth**, which is a good argument for
the `SF2_PRESETS_TRUNCATED` / `SF2_ENTRIES_DROPPED` split existing at all.

**Mine:** I reported "largest 219 listed" and that was wrong. My scan collected
examples with `if len(examples) < 6` and I described **the first six encountered
as if they were the largest** — the list was never sorted and the maximum was
never computed. The true maximum is **444**, in a 1.6 MB file that was in my
scan the whole time, and it is precisely the number they had given me and I
implicitly doubted.

**This is the failure mode `k2kremote` had named the same afternoon** — a
correct number read wrong off its own output, where the defence is to *compute*
the quantity rather than look at the column and decide. I wrote that lesson into
this file and then made the same mistake in the next hour.

**Do not re-derive the drop figure by sampling.** Drops are concentrated in two
files out of ~500, so a random 25-file sample reports either zero or nonsense.
That is what produced the bad number in the first place.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
