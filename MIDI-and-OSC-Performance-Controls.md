A performance controller should let you make familiar moves while watching the stage. Begin with the actions you repeat during a set, then give each one a physical position you can remember. This guide uses Resolume for mapping and includes an optional TouchDesigner approach to shaping a continuous control signal.

## Draw the layout before assigning controls

For a small three-layer composition, sketch a layout with the layer controls arranged in the same order as the screen interface. Keep controls that belong together within reach of one hand. Label the intended result in ordinary words, such as “texture amount” or “return scale.”

| Physical control | Suggested assignment | Rehearsal question |
| --- | --- | --- |
| Three adjacent faders | Opacity of the base, texture and accent layers | Can you identify the correct layer while watching the output? |
| A row of pads | A small selection of prepared looks | Can you find the next look without searching through banks? |
| A rotary control | Amount of one frequently used effect | Is the entire turn useful, including its endpoints? |
| Two adjacent buttons | Two deliberate parameter values, such as neutral and expanded scale | Does either button restore a predictable picture? |
| A clearly separated button | Your agreed blackout action | Can you find it deliberately without brushing it during a fade? |

Use one control bank for the first rehearsal. Add a second bank when you can explain what changes between banks and see which one is active. Write that distinction on the controller or its accompanying diagram.

## Inspect the messages and choose a mode

Enable the controller’s input in Resolume’s MIDI preferences and open the MIDI monitor. Move one control at a time. Record its device, channel, message type and number. The monitor also helps identify a controller port that has changed after reconnection. [Resolume preferences](https://resolume.com/support/en/preferences)

Pads may send MIDI notes or Control Change messages. Ordinary 7-bit CC values range from 0 to 127. In **Edit MIDI**, select the destination and operate the control. Resolume’s **Absolute** mode maps the control position to a parameter range. **Relative** suits an encoder sending increments, with **Steps** and **Step Size** controlling sensitivity. **Fake Relative** handles suitable endless controls that send absolute values. A CC button can use **Button** mode. Note mappings offer behaviors including **Toggle**, **Piano** and **Value**. Choose the behavior after inspecting the messages and the controller’s documented mode. [Resolume MIDI shortcuts](https://resolume.com/support/en/midi-shortcuts)

Test a knob in both directions, slowly and quickly. Then change its parameter with the mouse and move the hardware again. Record what happens at the first movement. This reveals a mismatch between the displayed value and the physical position. Repeat after changing the selected layer and after moving a clip to another slot. Adjust the mapping target until it follows the object you intended.

## Scale the movement to the picture

Choose useful endpoints by looking at the result. A distortion might work between zero and a small amount, while an opacity fader benefits from its full range. For a received control value `x` spanning 0–127, the expression `0.30 * x / 127` produces a range from zero to 0.30. At 64, it gives approximately 0.151. This makes the endpoint decision explicit.

If a controller is already feeding a TouchDesigner patch, a **Math CHOP** can map its observed input range to the intended output range on the Range page. Check the channel viewer first because the incoming values may already be normalized. [Derivative Math CHOP](https://derivative.ca/UserGuide/Math_CHOP)

For a continuous effect amount, follow it with a **Lag CHOP**. Try **Lag Value**, units **Seconds**, equal rise and fall values of **0.05**, and zero overshoot. Lag slows rapid changes, and its setting approximates the time needed to follow 90 percent of an input change. Compare this starting point with zero lag during rehearsal. Preserve an immediate path for a cue that must happen on a button press. [Derivative Lag CHOP](https://derivative.ca/UserGuide/Lag_CHOP)

## Send one OSC message successfully

An OSC message carries an address and typed arguments. A float argument uses type tag `f`, an integer uses `i`, and text uses `s`. Configure these in the sending application. The numeric value `0.25` should be a float for the opacity exercise below. OSC applications commonly carry these messages over UDP. [OSC specification](https://opensoundcontrol.stanford.edu/spec-1_0.html)

Enable OSC input in Resolume. Set the sender’s destination to the receiving computer’s IP address and Resolume’s incoming port, which defaults to **7000**. In **Edit OSC**, select the desired control to inspect its address, type and range. For layer-one opacity, send address `/composition/layers/1/video/opacity` with float value `0.25`. The OSC monitor shows received messages. Configure any feedback destination separately, using the controller’s receiving IP and port. [Resolume OSC](https://resolume.com/support/en/osc)

Before building a whole tablet layout, make three buttons send 0.0, 0.25 and 1.0 to that address. Watch both the parameter and output. Then move to a different network connection and check the destination again. Keep a short connection note with the receiving machine, port and purpose of each direction.

## Save, reconnect and perform a short test

Save a named shortcut preset through the Shortcuts panel. Resolume stores shortcut changes in the current preset and supports **Save as** for another copy. [Resolume MIDI shortcuts](https://resolume.com/support/en/midi-shortcuts)

Save the composition and controller configuration too. During rehearsal, close the applications, reconnect the equipment and reopen the saved setup. Run a two-minute sequence containing a fade, a look change, an effect sweep, a reset and a blackout recovery. Note any action that requires repairing the setup before it works.

| Observed problem | Next check |
| --- | --- |
| A message arrives but the wrong layer responds | Inspect the destination and selection behavior. |
| A rotary jumps between extremes | Compare its transmitted values with the chosen encoder mode. |
| A tablet control has stopped responding | Recheck the receiving address and port, then inspect the message monitor. |
| An effect feels late after smoothing | Reduce lag and compare the same hand movement again. |
| One press causes two changes | Inspect duplicate assignments and any feedback route that returns commands. |


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Tempo Sync and Timecode](https://github.com/VJsMag/website/wiki/Tempo-Sync-and-Timecode) · [Performing Your First VJ Set](https://github.com/VJsMag/website/wiki/Performing-Your-First-VJ-Set)