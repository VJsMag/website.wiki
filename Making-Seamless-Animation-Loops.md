A seamless loop keeps its movement, lighting and texture changes coherent when playback returns to the beginning. This guide develops two original Blender exercises: a constant-speed rotation and a smooth elliptical path. Both last four seconds at 30 frames per second. Start with a visible, asymmetrical object and a fixed camera so that timing errors are easy to see.

## Define one complete period

Four seconds at 30 fps requires **120 delivered frames**. Number them 1–120. The next instant, frame 121, occupies the same phase of the next cycle as frame 1. Blender's output range specifies the frames to render; set Start to 1, End to 120 and Step to 1. Confirm that the scene frame rate is 30 fps. [Frame Range](https://docs.blender.org/manual/en/latest/render/output/properties/frame_range.html)

Think of the cycle as 120 evenly spaced samples around a circle. Including both the starting sample and its identical closing sample would put two copies of the same instant beside each other during repeated playback. The closing pose can still be useful as an animation control key.

## Exercise 1: one uninterrupted rotation

Use a fresh object with its origin at the desired rotation centre. Select XYZ Euler rotation before animating, and keep its X and Y rotations at zero. Blender exposes rotation modes alongside the object's numerical transforms. [Transform](https://docs.blender.org/manual/en/latest/scene_layout/object/properties/transforms.html)

1. At frame 1, enter **0°** for Z Rotation and insert a keyframe on that property.
2. At frame 121, enter **360°** explicitly and insert another Z Rotation keyframe. Enter the numeric value so the second key records a full revolution.
3. Open the Graph Editor, select both Z Rotation keys, and choose **Linear** interpolation. Blender's linear interpolation connects keys with straight segments, giving this example a constant angular speed. [F-Curve Properties](https://docs.blender.org/manual/en/latest/editors/graph_editor/fcurves/properties.html)

The angle advances by `360 / 120 = 3°` per frame:

| Frame | Z rotation | Rendered in the clip? |
| --- | ---: | --- |
| 1 | 0° | Yes |
| 31 | 90° | Yes |
| 61 | 180° | Yes |
| 91 | 270° | Yes |
| 120 | 357° | Yes |
| 121 | 360° | No: closing control key |

Playback moves from 357° to the next cycle's 0°, which is visually the next 3° step. Watch the silhouette and moving highlights to judge the result. A symmetrical object can conceal a timing error, so give the test object a clearly distinguishable side.

## Continue the movement around the boundary

On the Z Rotation curve, add a **Cycles F-Curve modifier**. Set both Before and After to **Repeat with Offset**, and both Count values to **0** for unrestricted repetition. The modifier repeats the curve while offsetting successive copies to join their values. It must be first in the modifier stack. Here, the numerical angle continues through successive revolutions. This animation modifier is separate from the Cycles rendering engine. [F-Curve Modifiers](https://docs.blender.org/manual/en/latest/editors/graph_editor/fcurves/modifiers.html)

Matching the start and closing poses is one check. Their velocities must also agree if the intended motion is continuous. An object that arrives moving right and leaves moving left has a visible reversal even when its positions match. Deliberate pauses can work well; rehearse them as part of the rhythm.

## Exercise 2: an elliptical path

Give a second, unanimated object a fixed Y Location of zero. Add drivers to its X Location and Z Location using the property context menu, then edit each driver's **Scripted Expression**. These expressions use Blender's supported `frame`, `pi`, `sin` and `cos` inputs; they need no custom Python functions. [Drivers Panel](https://docs.blender.org/manual/en/latest/animation/drivers/drivers_panel.html)

For X Location:

```text
1.5*cos(2*pi*(frame-1)/120)
```

For Z Location:

```text
1.5+0.5*sin(2*pi*(frame-1)/120)
```

Remove any unused default driver variable so the expression has no irrelevant object reference. Keep these properties free of competing keyframe animation.

The phase advances through one complete turn every 120 frames. The horizontal radius is 1.5 scene units; the vertical radius is 0.5, centred at height 1.5. Check the following values, allowing for floating-point rounding:

| Frame | X | Z |
| --- | ---: | ---: |
| 1 | 1.5 | 1.5 |
| 31 | 0 | 2 |
| 61 | −1.5 | 1.5 |
| 91 | 0 | 1 |
| 121 | 1.5 | 1.5 |

Position and velocity repeat smoothly because sine and cosine are periodic. The object changes speed along this ellipse; constant angular phase does not imply constant distance travelled. For a synchronized size pulse, the expression `1+0.1*cos(4*pi*(frame-1)/120)` makes two complete pulses per cycle. Integer multiples preserve the shared 120-frame period.

## Check motion blur at fractional times

First evaluate the seam without blur. Then, if using the Cycles renderer, try Motion Blur with **Position: Center on Frame** and **Shutter: 0.5**. Blender measures shutter duration in frames, making this a 1/60-second exposure at 30 fps. Centred exposure samples time on both sides of a frame, so the animation must continue coherently before frame 1 and beyond the closing phase. [Motion Blur](https://docs.blender.org/manual/en/latest/render/cycles/render_settings/motion_blur.html)

The repeated rotation curve and periodic expressions provide that continuation. Simulation-driven cloth, particles or fluids require their own periodic-state plan; matching two object transforms does not establish that their internal states repeat.

## Render and inspect the seam

Render an image sequence into a dedicated folder and verify that it contains exactly 120 frames. Confirm that image-sequence writing is enabled, then encode at the same 30 fps. Blender documents sequence rendering and subsequent movie assembly as separate stages. [Rendering Animations](https://docs.blender.org/manual/en/latest/render/output/animation.html)

Make a short review sequence from the last eight frames followed by the first eight, repeated three times. Inspect position, direction, brightness and blur. Check animated textures, exposure and camera movement individually if the seam remains visible. Finally, loop the encoded file in the intended VJ application: the authored frames and playback behaviour both need to support the result.

## Sources

- [Blender: Frame Range](https://docs.blender.org/manual/en/latest/render/output/properties/frame_range.html)
- [Blender: Transform](https://docs.blender.org/manual/en/latest/scene_layout/object/properties/transforms.html)
- [Blender: F-Curve Properties](https://docs.blender.org/manual/en/latest/editors/graph_editor/fcurves/properties.html)
- [Blender: F-Curve Modifiers](https://docs.blender.org/manual/en/latest/editors/graph_editor/fcurves/modifiers.html)
- [Blender: Drivers Panel](https://docs.blender.org/manual/en/latest/animation/drivers/drivers_panel.html)
- [Blender: Motion Blur](https://docs.blender.org/manual/en/latest/render/cycles/render_settings/motion_blur.html)
- [Blender: Rendering Animations](https://docs.blender.org/manual/en/latest/render/output/animation.html)

## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Building a VJ Loop Library](https://github.com/VJsMag/website/wiki/Building-a-VJ-Loop-Library) · [Building a First 3D VJ Scene](https://github.com/VJsMag/website/wiki/Building-a-First-3D-VJ-Scene)
