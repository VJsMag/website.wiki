A fragment shader calculates the color of each output pixel. For live visuals, that makes it possible to describe a shape with a few parameters and change those parameters during a performance. This exercise creates a ring that travels around the center of an image. You can control its size, thickness and position within the orbit.

## Create the shader in TouchDesigner

Create a **GLSL TOP** in vertex/pixel mode with **GLSL Version** set to **4.60**, and a **Text DAT** named `orbit_pixel`. Assign the DAT to the TOP's **Pixel Shader** parameter. Use the built-in vertex shader, set a custom output resolution of 1280 × 720 and choose **Output Aspect → Resolution** on the Common page. An **Info DAT** pointed at the GLSL TOP exposes compilation messages. Check that output after pasting or editing the shader. [GLSL TOP](https://derivative.ca/UserGuide/GLSL_TOP)

TouchDesigner supplies `vUV` for texture coordinates when its default vertex shader is used, and `uTDOutputInfo` contains the output dimensions. Its shader compiler adds the version declaration. Paste the code below as shown, and use the TOP's version setting for the installed application. The final color passes through `TDOutputSwizzle`, the documented output helper. [Writing a GLSL TOP](https://derivative.ca/UserGuide/Write_a_GLSL_TOP)

```glsl
uniform float uPhase;
uniform float uRadius;
uniform float uThickness;

layout(location = 0) out vec4 fragColor;

void main()
{
    float aspect = uTDOutputInfo.res.z / uTDOutputInfo.res.w;
    vec2 position = vUV.st - vec2(0.5);
    position.x *= aspect;

    float angle = 6.28318530718 * uPhase;
    vec2 orbitCenter = 0.18 * vec2(cos(angle), sin(angle));
    float radius = clamp(uRadius, 0.03, 0.24);
    float halfWidth = min(clamp(uThickness, 0.002, 0.04), radius * 0.5);
    float distanceToRing = abs(length(position - orbitCenter) - radius);
    float edgeWidth = 1.5 / uTDOutputInfo.res.w;
    float coverage = 1.0 - smoothstep(
        halfWidth,
        halfWidth + edgeWidth,
        distanceToRing
    );

    vec3 background = vec3(0.015, 0.020, 0.030);
    vec3 ringColor = vec3(0.15, 0.65, 0.75);
    vec3 color = mix(background, ringColor, coverage);
    fragColor = TDOutputSwizzle(vec4(color, 1.0));
}
```

## Expose three useful controls

On the GLSL TOP's Vectors page, create the following named entries. The first component supplies the value for each `float` uniform. Match the spelling and capitalization used in the code. [GLSL TOP uniform parameters](https://derivative.ca/UserGuide/GLSL_TOP)

| Uniform | Starting value | What it controls |
| --- | --- | --- |
| `uPhase` | 0 | Position around a complete orbit, from 0 to 1 |
| `uRadius` | 0.12 | Radius measured as a fraction of image height |
| `uThickness` | 0.01 | Half the solid width of the ring, before edge smoothing |

At 720 pixels high, the starting radius is about 86.4 pixels and the solid ring width is about 14.4 pixels. The edge transition adds a narrow softened boundary. The code caps the half-width at half the radius to keep the center open. Set the values manually first. A new uniform with a zero value can produce a different image from the intended starting point even when the shader compiles.

Set `uPhase` to 0, 0.25, 0.5 and 0.75. These positions move the ring around four quarters of the orbit. Returning to 1 should bring it back to the starting position. Increase `uRadius` while holding phase fixed, then adjust thickness separately. This establishes which visible change belongs to each control.

## Understand the image coordinates

The shader starts with coordinates centered on the image. Multiplying the horizontal coordinate by width divided by height makes one coordinate unit represent the same physical pixel distance in either direction. This keeps the ring circular on square-pixel square and landscape outputs.

`length(position - orbitCenter)` measures distance from the moving center. Subtracting the radius and taking the absolute value gives a distance from the ring's centerline. Pixels close to that line receive the ring color. `smoothstep` gradually changes the coverage across an ordered pair of edge values. Here the first edge is the half-width, and the second is slightly larger. [Khronos GLSL specification](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.4.60.html)

Render at 720 × 720 and then 1280 × 720. The ring should keep the same pixel radius because both outputs have the same height. At 1920 × 1080, the radius should increase in proportion to the greater height. Test these observations in the output you intend to send to the audience.

## Add motion after checking the still image

Change the first component of the `uPhase` uniform to Python expression mode and enter the following expression.

```python
(absTime.seconds % 8.0) / 8.0
```

This makes one revolution every eight seconds of TouchDesigner's absolute time. The documented clock pauses with application power or the root timeline. Check its behavior with the playback controls used in the show. Returning the parameter to constant mode gives manual phase control again. [Absolute time](https://derivative.ca/UserGuide/AbsTime_Class)

For a performed cue, map a controller to radius or thickness and keep phase on the chosen clock. Rehearse the limits before adding further controls. The code clamps radius and thickness to bounded intervals, so a controller can reach a limit without sending those two shape parameters outside the exercise's intended range.

## Find a problem at the stage where it appears

| Observation | What to inspect |
| --- | --- |
| The TOP reports a compile error | Read the Info DAT, then check the DAT assignment, spelling and application GLSL version. |
| The image is still | Set `uPhase` to two different constants. If that moves the ring, inspect the expression or clock driving the uniform. |
| The shape looks stretched | Check output pixel aspect and any scaling after the shader. Test a square output before adjusting the formula. |
| The ring looks too hard or thin at the venue | Inspect the complete output at its actual resolution, then increase thickness or the edge-width value deliberately. |
| Motion becomes uneven with other effects active | Measure the full composition's rendering rate and compare the same cue with a simpler chain. |

Save the shader text, uniform values and a still showing the starting result with the show. Record the TouchDesigner build used for rehearsal. Once the basic ring is repeatable, change one part of the formula to make a new look, then test the same four phase positions again.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Generative Visuals and Feedback](https://github.com/VJsMag/website/wiki/Generative-Visuals-and-Feedback) · [Testing VJ Hardware Performance](https://github.com/VJsMag/website/wiki/Testing-VJ-Hardware-Performance)