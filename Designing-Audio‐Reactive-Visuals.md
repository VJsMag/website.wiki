Build a TouchDesigner patch in which a small disc expands when the bass comes in and settles between hits. Leave the disc visible during silence. That resting size gives the audience something to measure the first movement against.

## Build the control signal

Put these five CHOPs (channel operators) in the same network and wire them in the order shown. The numbers below are starting points for rehearsal.

| Operator | Setting | What to look for |
| --- | --- | --- |
| Audio Device In | Select the interface and input carrying the music. | The waveform moves when the source plays. The patch needs an input only. |
| Audio Filter | Choose **Low Pass**, cutoff units **Frequency**, cutoff **120 Hz**, and a fully wet mix. | Low notes pass through. A hi-hat on its own should make a much weaker signal than a kick. |
| Analyze | Select **RMS Power**. | Each input channel now has a level for the current block of audio samples. Watch for a rising value on a kick and a sustained value on a held bass note. |
| Math | Set **Combine Channels** to **Maximum** so either side of a stereo feed can move the disc. On the Range page, map the measured quiet and loud levels to **0** and **1**. | One channel represents the strength of the low end. |
| Limit | Set the type to **Clamp**, minimum **0**, maximum **1**. | Background noise below your quiet setting becomes zero. A louder-than-rehearsed passage stays within the visual range. |

To set the Math range, watch the Analyze values with the source connected and the music stopped. If the reading wanders between 0.004 and 0.008, try **0.01** for the lower end. Then play several strong kicks at performance level. If those reach about **0.20**, try that for the upper end. Use the readings from your own feed. Raising the upper end leaves more room for loud hits. Raising the lower end discards more quiet detail. [Audio input](https://derivative.ca/UserGuide/Audio_Device_In_CHOP) · [Audio Filter](https://derivative.ca/UserGuide/Audio_Filter_CHOP) · [Analyze](https://derivative.ca/UserGuide/Analyze_CHOP) · [Math](https://derivative.ca/UserGuide/Math_CHOP) · [Limit](https://derivative.ca/UserGuide/Limit_CHOP)

## Give the disc weight

Connect a **Lag CHOP** after Limit and name it `bassenv`. Choose **Lag Value**, set the lag units to **Seconds**, and try **0.03** for the rise and **0.20** for the fall. Leave overshoot at zero. The resulting curve is the *envelope*. A short rise lets the motion catch the front of a hit. A longer fall lets the disc settle through the space that follows. [Lag CHOP](https://derivative.ca/UserGuide/Lag_CHOP)

Add a **Circle TOP** (image operator) next to the CHOPs. Set **Radius Unit** to **Fraction Aspect**. Enter the following Python expression in both the X and Y radius parameters. At rest the radius is 0.12. At a full-strength hit it reaches 0.28. To make the performance more restrained, reduce the 0.16 multiplier. [Circle TOP](https://derivative.ca/UserGuide/Circle_TOP) · [Referencing a CHOP channel](https://derivative.ca/UserGuide/Introduction_to_Python_Tutorial)

```python
0.12 + 0.16 * op('bassenv')[0].eval()
```

## Listen before widening the effect

Play five seconds of each test through the same input, at the level you expect during the set.

| Test sound | What to watch | Adjustment |
| --- | --- | --- |
| Connected input, music stopped | The disc rests at its small size. | If it twitches, inspect the input selection and measure the quiet level again. |
| Hi-hat alone, then kick alone | The kick produces a larger expansion. | If the hat drives the image strongly, confirm the filter is fully wet and try lowering the cutoff. |
| A repeated kick pattern | Each hit has a distinct rise, with some recovery before the next. | If hits merge into one swell, shorten the fall. If the motion shivers on the decay, lengthen it. |
| A held low note, then a full chorus | The held note keeps the disc open. Stronger and weaker moments in the chorus should still read differently. | If the disc stays at its largest size throughout the chorus, inspect the level before Limit and raise the upper end of the Math range. |

A sustained bass line can hold the image open even when the drummer stops. This patch measures low-frequency energy. For a move that must land exactly on a particular kick, ask for an isolated kick feed or make that entrance a manual cue.

**Related guides** · [Performing Your First VJ Set](https://github.com/VJsMag/website/wiki/Performing-Your-First-VJ-Set) · [Wiki home](https://github.com/VJsMag/website/wiki) · [Generative Visuals and Feedback](https://github.com/VJsMag/website/wiki/Generative-Visuals-and-Feedback) · [MIDI and OSC Performance Controls](https://github.com/VJsMag/website/wiki/MIDI-and-OSC-Performance-Controls)