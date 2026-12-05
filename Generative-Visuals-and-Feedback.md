Generative visuals develop from rules evaluated while the show runs. Feedback adds memory to those rules. A small shape can leave trails, turn into a spiral or build a tunnel when each successive image passes through a transformation. This exercise builds a TouchDesigner TOP network with a visible source, controlled decay and a deliberate reset. The values are rehearsal starting points. Recheck the result at the resolution and frame rate intended for the show.

## Make a source you can recognise

Create a Rectangle TOP named `seed` at 640 × 360. Set Size Unit to Pixels and Size to 48 × 12. Use a pale cyan fill, for example RGB 0.2, 0.7, 0.7, with Fill Alpha 1. Set Background Color to black, Background Alpha to 1 and Border Width to 0. Set Center Unit to Pixels and move the centre 80 pixels to the right. That offset makes rotation easier to see. These shape, colour and unit controls are documented in the Rectangle TOP guide. [Rectangle TOP](https://derivative.ca/UserGuide/Rectangle_TOP)

Use this as an opaque image exercise. Set the source's Common-page Pixel Format to **16-bit float (RGBA)** and let downstream nodes inherit it with **Use Input**. Keep all TOPs at the source resolution with square pixels. Check the visible source before building its history.

## Connect the network

Create a Feedback TOP named `feedback1`, a Transform TOP named `transform1`, a Math TOP named `decay1`, a Composite TOP named `composite1`, a Null TOP named `feedback_out` and a Level TOP named `level1`. Make these connections in order.

| Node | Input connection | Purpose |
| --- | --- | --- |
| `feedback1` | `seed` | Image supplied during reset |
| `transform1` | `feedback1` | Movement applied to the accumulated picture |
| `decay1` | `transform1` | RGB multiplication applied each cycle |
| `composite1` | `seed` and `decay1` | Fresh shape combined with its trail |
| `feedback_out` | `composite1` | Named image referenced by the feedback |
| `level1` | `feedback_out` | Final colour adjustment for the audience image |

Set the Feedback TOP's **Target TOP** parameter to `feedback_out`, assuming these nodes share a parent network. Keep **Reset** at 0 to run feedback. A value of 1 passes its connected input through. **Reset Pulse** resets for one frame. The reference to the downstream target completes the feedback relationship. [Feedback TOP](https://derivative.ca/UserGuide/Feedback_TOP)

The Null gives the target a stable name while you insert processing before it. It passes its image through. View `level1` while experimenting so the complete network is being requested. [Null TOP](https://derivative.ca/UserGuide/Null_TOP)

## Set a controlled starting state

On `transform1`, set uniform Scale to 1.005, Rotate to 0.25 degrees and Translate to zero. Leave the pivot at the image centre. On its Tile page, choose Extend **Zero**. Use a black background with alpha 1 and enable **Comp Over Background Color** so newly uncovered areas stay opaque. Scale and rotation are applied repeatedly as the image returns through the network. [Transform TOP](https://derivative.ca/UserGuide/Transform_TOP)

On `decay1`, set **Multiply** to 0.94 on the Multi-Add page, with Pre-Add and Post-Add at 0 and Operation at No Operation. On the Common page, set **Channel Mask** to R, G and B, with A deselected. Keep OP-page operations Off and the Range mappings at their neutral 0–1 to 0–1 settings. The documented multiplication then attenuates RGB while the channel mask preserves alpha. [Math TOP](https://derivative.ca/UserGuide/Math_TOP)

On `composite1`, choose **Maximum**. This selects the greater value in each channel from the fresh shape and attenuated history. The opaque source also restores output alpha to 1. Keep the inputs at matching dimensions and use the default neutral transform settings. Each output channel is bounded by the brighter of its two input values. [Composite TOP](https://derivative.ca/UserGuide/Composite_TOP)

Keep `level1` at neutral defaults initially. Its position after the feedback target lets you adjust the final image's gamma or colour while the accumulated image uses the saved recurrence settings. Keep opacity at 1 for this opaque exercise. [Level TOP](https://derivative.ca/UserGuide/Level_TOP)

Pulse reset once and let the patch run. The source should remain recognisable while earlier copies move and fade. Change one control at a time, returning to the saved starting values between trials.

## Learn what the controls accumulate

| Control | Suggested exploration | What to watch |
| --- | --- | --- |
| Math Multiply | 0.85 to 0.98 | Short trails through longer persistence |
| Uniform scale | 0.995 to 1.01 | Movement toward or away from the pivot |
| Rotation | −0.5 to +0.5 degrees | Direction and curvature of the history |
| Seed position | Small manual movements | Separation between new material and old trails |

These are suggested test ranges. The image depends on their combination, the source and the number of feedback updates per second.

For an ideal attenuation factor of 0.94, an isolated pixel contribution falls to half after approximately 11.2 updates, calculated from log(0.5) / log(0.94). That is about 0.19 seconds at 60 updates per second and 0.37 seconds at 30. A scale of 1.005 compounds to about 1.35 after 60 updates. These calculations explain why apparently small changes can produce conspicuous motion. Resampling, overlap and renewed source pixels alter the visible result.

## Rehearse an intentional transition

Begin with Math Multiply at 0.85 and move the seed slowly. Raise Multiply toward 0.97 over eight musical bars, then reverse rotation over the next eight. Lower the seed's fill colour to black while leaving its background opaque, and observe the history decay. Restore the cyan fill and pulse reset at the start of a new phrase.

A reset returns to the connected source image. To clear to black, make the source black before pulsing. Keep a reset control available beside the performance controls and practise finding it without opening the network editor.

Save three reproducible states with their source colour, decay, scale and rotation values. Reopen the patch and reconstruct each state. Then repeat the exercise at the intended show resolution and update rate, recording actual performance and any visible change in timing.

## Diagnose a patch that behaves differently

If there is only a fresh rectangle, inspect Reset, Target TOP and whether `level1` is being viewed or consumed downstream. If the screen fills with persistent brightness, lower Multiply and inspect the Composite operation, channel mask and colour adjustments. An Add operation sums contributions and needs a separately tuned injection level. If the image unexpectedly repeats at the edges, inspect Transform's Extend mode. Keep the original exercise saved so each added effect has a known starting state.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Testing VJ Hardware Performance](https://github.com/VJsMag/website/wiki/Testing-VJ-Hardware-Performance) · [MIDI and OSC Performance Controls](https://github.com/VJsMag/website/wiki/MIDI-and-OSC-Performance-Controls) · [Writing a First GLSL Visual](https://github.com/VJsMag/website/wiki/Writing-a-First-GLSL-Visual) · [Designing Interactive Visual Installations](https://github.com/VJsMag/website/wiki/Designing-Interactive-Visual-Installations)