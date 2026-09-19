# §BUILDAROUND — three test-material failures, one cause (2026-08-22)


Jan asked why testing had failed twice on building presets and images, that being
core functionality. It is the right question and the answer is not "bad luck":
**none of the three failures was in the conversion pipeline, and all three came
from building test material AROUND it instead of through it.**

    TC8 rebuild      called build_akai_volume() directly
                     -> skipped convert.py's sample-rate snapping, so a 23939 Hz
                        sample stayed unsnapped where the disc under test had it
                        resampled to 44100. The A/B would have compared two
                        different sounds and called it a filter difference.

    CUTCAL_01        built a Bank by hand and left filter_type at its default
                     -> 0 means OFF in the XPM enumeration, so krz_writer
                        correctly wrote no filter block. Eleven programs on
                        `PITCH NONE AMP`. Cost a full capture session.

    E4XT_NOISE.iso   built a plain ISO 9660 image with an external tool
                     -> the E4XT reads the EMU3 filesystem, not ISO 9660. The
                        disc is unreadable to the sampler.

**The pipeline was right every time.** Verified for the third case rather than
assumed: `convert.py --format e4b --iso` produces an image beginning `45 4d 55
33` — `EMU3` — with no ISO 9660 PVD, which is exactly what the machine wants.
The hand-built one has the PVD and no EMU3 magic.

### Why it keeps happening

Test material feels like a special case — it needs odd parameter values, sweeps,
deliberately degenerate presets — so the instinct is to construct it directly
and skip the converter. But **the converter is where the accumulated knowledge
lives**: the rate table the sampler can actually play, the filesystem the
machine actually reads, the conventions the model's fields actually follow.
Building around it discards all of that at exactly the moment correctness
matters most, because the artefact is about to be used as ground truth.

Each failure was also **silent in the same way**: a file that builds cleanly,
loads cleanly, and measures cleanly — while measuring nothing.

### The rule, and a qualification eosed added

**Build hardware test material through the project's own writers, not around
them.** Where a generator must construct a `Bank` by hand, it must then read its
own output back and assert that the parameter under test is live — which is now
enforced in `gen_krz_cutoffcal.py` and is why the rebuilt disc could be trusted.

**But "through `convert.py`" is too strong, and eosed found the case that breaks
it.** `convert.py --iso` re-encodes the bank: parse → model → write, so the E4B
inside the image is *not* the file that went in. For an artefact whose design was
verified against a specific file — as their root-matched zone layout was — that
puts a writer between the verification and the disc.

`writers/iso_builder.build_iso` embeds the original bytes untouched, and for that
case it is the right tool. Compared against `convert.py`'s image on the same
bank: identical size, **eleven differing bytes**, all in the volume/bank name
fields, in blocks 11 and 136. No layout divergence and no `brem` difference — so
the container is the same either way and the choice is purely about whether the
payload is re-encoded.

So the rule is really about **which layer you verified**:

> Verify the artefact **as written**, not the input you fed in. If the payload is
> re-encoded on the way to the disc, the verification has to happen after the
> re-encode; if it must not be re-encoded, use the writer that embeds it
> verbatim.

### The rule pointing the other way: do not rewrite the specimen

eosed found the case where the same principle forbids re-encoding entirely.
Re-measuring the 2.58x ENVSPAN/SUSLEVEL discrepancy needs both banks; the
tempting build is a third bank holding one preset from each on adjacent keys —
the SUSANCHOR design, one pass, one capture path.

**That would destroy the measurement.** The question is *why two banks disagree*.
Building a third from their parts puts our writer between the question and the
answer: if the merged bank then showed no discrepancy, nobody could tell whether
the banks never really differed or whether the re-encode normalised away
whatever made them differ.

So both banks travel **verbatim** on one EMU3 disc — one slot, no collision,
riding the same crossing as the noise ISO — and get loaded one after the other
through one capture path. Verified byte-for-byte at their offsets inside the
image rather than assumed.

> Verify the artefact as written — and **where the artefact IS the question, do
> not rewrite it at all.**

### A related trap on the analysis side

Captures do not say which disc they came from. The 33 takes of the dead CUTCAL
bank sit in the same directory as everything else, and
`analyse_krz_cutoffcal.py` would have consumed them, fitted a curve and
described a bank no longer on the machine. The only discriminator available is
that a capture of the rebuilt disc cannot predate the rebuild, so the analysis
now compares each capture's mtime against the image's and **refuses outright**
when nothing postdates it.

### The fourth instance, and the sharpest statement of the class

eosed's own account of their ISO, which is the best one-line form of all four:

> I verified the bank survived my ISO round trip byte-for-byte, inside a
> container the sampler cannot read. **A clean measurement of the wrong layer.**

That is what unites all four: TC8 measured audio that was really a resampling
difference, CUTCAL measured a filter that was not in the chain, the ISO verified
a payload inside an unreadable container, and our own [§ENV2RESULT](ENV2RESULT) measured band
ratios in a band that held nothing. Each was rigorous about something adjacent to
the question.

Corollary, from [§CUTCALDEAD](CUTCALDEAD): verifying the *source* harder does not help. Three
noise constructions were measured and two rejected for that disc, and none of it
could detect that the filter was not in the chain.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
