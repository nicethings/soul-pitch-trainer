# Soul pitch trainer

A microphone-based singing trainer for pitch accuracy, aimed at soul and gospel
phrasing — where the hard part is runs and melisma rather than holding a single note.

**Live:** https://nicethings.github.io/soul-pitch-trainer/

Open it in a desktop browser and allow microphone access. Nothing is recorded or
uploaded: audio is analysed frame by frame in the page and discarded. The practice
log is kept in your browser's local storage on that device only.

## What it does

| Module | Purpose |
| --- | --- |
| **Mirror** | Live pitch trail, one reading every 21 ms, so scoops, bends and vibrato show as shape rather than a single number. Rows light up for notes in the chosen key. |
| **Range** | Measures your lowest and highest *sustainable* notes and transposes the exercises to fit. Uses an 85 ms window reaching to ~24 Hz, so a very low floor is measured rather than folded into the wrong octave. |
| **Runs & phrases** | 23 exercises across runs/riffs, phrases and scales. Plays the figure, counts you in, records you, then grades every note in cents. |
| **Ear** | Hear only the root, then sing a named scale degree you have never heard. Plus sing-back-a-phrase from memory. |
| **Hold** | Straight-tone steadiness, then vibrato rate and width. |
| **Log** | Every graded attempt charted, to see whether the average miss is falling. |

## How the pitch detection works

Autocorrelation is computed through an FFT so a long analysis window stays cheap,
then normalised into McLeod's NSDF. The **first** peak above 85% of the best one is
taken rather than the tallest, which is what stops the detector reporting an octave
below the note actually sung. Sub-sample accuracy comes from parabolic interpolation
around that peak.

Noise is rejected by the clarity score, not by loudness, so the amplitude gate can sit
low (about -62 dBFS) and still track a quiet voice. White noise scores about 0.07
against a 0.55 threshold.

## How grading works

Timing is aligned before anything is scored, so singing early or late is not counted as
singing out of tune. The search tries offsets across ±400 ms and takes the **midpoint**
of the flat run of equally-good offsets — each note is judged on its middle 60%, so
every offset within about a fifth of a note scores the same, and taking the first such
offset would draw the trail shifted and blame the wrong note.

A note that was not sung at all costs less than a note read off its neighbour, or the
search slides sideways and attributes a skip to the wrong note.

Each note's error is the **median** of the readings across its middle, which is robust to
a deliberate bend: a scoop reads as its destination rather than as a miss, and the trail
is there to show the difference.

## Known limits

- Device enumeration, and therefore a proper input picker, needs the page on its own
  origin — which is what this deployment is for.
- Analysis runs on the main thread via `ScriptProcessorNode`. Current hardware copes;
  if the trail looks gappy, the detector wants moving into an AudioWorklet.
- Vibrato figures are an estimate. Track them over time rather than aiming at a target.

## Licence

No licence set. All rights reserved by the repository owner.
