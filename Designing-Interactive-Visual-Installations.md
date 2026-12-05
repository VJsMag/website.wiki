An interactive visual installation needs a response that a visitor can discover. Begin with a small promise, such as “as a person approaches, the texture becomes clearer.” Decide what happens before someone arrives, while they stay and after they leave. Those transitions give the work a beginning and an ending even when the visitor has never seen its controls.

## Describe one interaction in observable terms

For this exercise, use a distance reading to control the amount of texture over a calm background. A distant visitor sees only the background. Approaching opens the texture, and leaving lets it settle away. Keep a visible indication of the current state in the operator interface during development.

| State | Visible behavior | Transition to check |
| --- | --- | --- |
| Idle | Calm background | A valid approach begins a response |
| Responding | Texture stays visible while the visitor remains | The visitor can remain without restarting the entrance repeatedly |
| Settling | Texture returns gradually to the background | A new approach can begin another interaction |
| Input unavailable | An intentional ambient look | Fresh valid readings allow a controlled return |

Choose a single interaction area and mark where the distance measurement begins. Test with someone who has received no explanation. Ask them what they think caused the image to change. If their answer differs from the intended relationship, adjust the visual response, the detection area or the amount of movement required.

Derivative's interactive-systems lesson discusses using distance and time to make decisions from noisy input. A useful design question is how the work should respond differently to someone passing through and someone remaining in front of it. [Logic in interactive systems](https://learn.derivative.ca/courses/200-intermediate/lessons/203-chops-intermediate/topic/logic-in-interactive-systems/)

## Establish the useful measurement range

Measure the sensor's actual readings at the near and far edges of the interaction area. Write down the units and observe the variation while a person stands still. Keep a validity signal and the time of the most recent sample alongside the distance. These let the patch distinguish a fresh measurement from an old value held after a connection fails.

Suppose the useful distance range is 0.5 to 2.0 metres. A proximity value can be calculated as `clamp((2.0 - distance) / 1.5, 0, 1)`. At 2.0 metres it is zero, at 1.25 metres it is 0.5, and at 0.5 metres it is one. These numbers define this exercise's area. Use the measurements from the actual installation when adapting it.

In TouchDesigner, a **Math CHOP** can map the measured range to the desired control range. Follow it with a **Limit CHOP** set to Clamp to constrain the result to 0–1. Validate the source reading before mapping it, because an invalid distance of zero could otherwise become a full-strength proximity value. [Math CHOP](https://derivative.ca/UserGuide/Math_CHOP) · [Limit CHOP](https://derivative.ca/UserGuide/Limit_CHOP)

## Prototype the response with a manual input

Create a **Constant CHOP** and name one channel `proximity`. Its value slider lets you simulate approaches and departures while you develop the visual behavior. Set it to zero before connecting it to the next operator. [Constant CHOP](https://derivative.ca/UserGuide/Constant_CHOP)

Create a persistent 0/1 `present` state, initialized to zero. Update it for each valid sample and retain it between samples.

| Proximity | New `present` value |
| --- | --- |
| At least 0.65 | 1 |
| At most 0.45 | 0 |
| Between 0.45 and 0.65 | Retain the previous value |

The retained state implements hysteresis. Moving `0.7 → 0.5 → 0.7` leaves `present` at one, supplying a single entrance edge to the animation.

Feed `present` into a **Trigger CHOP** and set the following explicitly. Use the envelope as the texture layer's opacity. A new entrance during release restarts the envelope with this configuration, so rehearse that transition. [Trigger CHOP](https://derivative.ca/UserGuide/Trigger_CHOP)

| Parameter | Setting |
| --- | --- |
| Trigger On | Increasing Values |
| Release = Trigger Threshold | On |
| Trigger Threshold | 0.5 |
| Multi Trigger | Restart Envelope |
| Complete Envelope | Off |
| Re-Trigger Delay, Min Trigger Length | 0 seconds |
| Delay Length, Peak Length, Decay Length | 0 seconds |
| Attack Length | 0.3 seconds |
| Peak Level, Sustain Level | 1 |
| Min Sustain Length | 0 seconds |
| Release Length | 1 second |
| Attack Shape, Release Shape | Linear |
| Time Slice | On |

Test `0 → 0.7 → 0.5 → 0.7 → 0.4`. Expect `present` to read `0 → 1 → 1 → 1 → 0`, with one attack followed by release.

Rehearse slow, fast and interrupted approaches. Tune the timing for a clear entrance and ending, then save those values before substituting a real sensor.

## Tune noise and dwell time separately

If small measurement fluctuations disturb a continuous parameter, compare a raw and filtered signal. TouchDesigner's **Filter CHOP** can smooth input channels, and a **Trail CHOP** can make the difference visible. Increase smoothing only while checking how much the response lags behind a real movement. [Filter CHOP](https://derivative.ca/UserGuide/Filter_CHOP)

A dwell requirement is a separate decision. For example, the design may require a visitor to stay in the area for half a second before the main animation starts. Start a timer when the condition becomes true, cancel it when the condition ends, and permit the transition only after the full interval. A **Timer CHOP** provides duration, completion and callback outputs for such timed processes. Rehearse leaving the area just before the interval finishes so the pending entrance cancels correctly. [Timer CHOP](https://derivative.ca/UserGuide/Timer_CHOP)

## Rehearse the room's edge cases

Have a visitor approach from the sides, pause near the thresholds, leave quickly and return during the settling animation. Try two visitors together and decide which measurement the piece should follow. Make that rule visible to the operator, such as nearest valid participant in the interaction area.

Temporarily stop the input during rehearsal. After an explicitly chosen timeout, reset `present` to zero, enter the ambient fallback and show the input condition to the operator. Choose the timeout using the sensor's expected update interval and the experience's response needs. Evaluate the first fresh valid sample on recovery and check the resulting entrance. Include this reset and first-sample evaluation in the startup procedure.

Finally, start the installation from a closed application and let someone else follow the opening instructions. Include the sensor position, calibration values, expected idle image, recovery action and observed test results. Keep that record with the show files so a later operator can restore the same interaction.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [MIDI and OSC Performance Controls](https://github.com/VJsMag/website/wiki/MIDI-and-OSC-Performance-Controls) · [Generative Visuals and Feedback](https://github.com/VJsMag/website/wiki/Generative-Visuals-and-Feedback)