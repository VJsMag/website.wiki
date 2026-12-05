A first 3D visual needs a readable composition, controlled surfaces and a lighting setup you can adjust with confidence. This Blender exercise builds three bevelled columns on a dark floor, then renders a still suitable for judging the scene before animation. The values below are a starting composition, with checks that help you decide what to change.

## Establish a small scene

Create a new file and clear its default objects. Work in Object Mode, using one scene unit consistently throughout the exercise. Name the objects `Left`, `Centre`, `Right`, `Floor`, `Camera` and `Key` so the Outliner is easy to navigate.

Add three cubes and enter these locations and dimensions. Keep all three rotations at zero. Add a plane for the floor.

| Object | Location X, Y, Z | Dimensions X, Y, Z |
| --- | --- | --- |
| Left | −2, 0, 1 | 1, 1, 2 |
| Centre | 0, 0.3, 1.7 | 1, 1, 3.4 |
| Right | 2, 0, 1.3 | 1, 1, 2.6 |
| Floor | 0, 0, 0 | 12, 12, 0 |

Each column's centre height is half its height, placing its base on the floor. The slight depth change in the centre column gives you another cue for judging shadows and perspective. Save the project before proceeding.

## Give the edges a visible highlight

Select the columns and apply their scale with **Object → Apply → Scale**. Applying scale keeps the visible geometry in place while resetting the object's scale values to one. Modifiers can depend on these values, so doing this before adding bevels makes the dimensions easier to reason about. [Apply](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/apply.html)

Add a Bevel modifier to each column with Affect set to Edges, Width Type to Offset, width to **0.06**, Segments to **3** and Limit Method to None. Keep Clamp Overlap enabled. Offset measures from the original edge to the new edge; the segment count controls the subdivisions around the bevel. [Bevel Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html)

These narrow bevels give light a small curved surface to describe. At preview size, check that the edges remain visible without making the columns look rounded. Leave the floor plane unbevelled.

## Build two simple materials

Create a material for the columns with a Principled BSDF connected to the Material Output's Surface input. Set Base Color using hexadecimal **146E8C**, Metallic to **0.35** and Roughness to **0.28**. Assign the same material to all three columns. The shared material lets you compare their orientation and lighting without adding a colour difference.

Create a separate floor material with Base Color **111318**, Metallic **0** and Roughness **0.6**. Keep transmission and emission off for both materials. Principled BSDF brings surface properties such as base colour, metallic response and roughness into one shader. [Principled BSDF](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html)

Treat the colour values as creative inputs. The rendered colours will also depend on lighting, reflections and the display transform. Avoid adjusting several material properties together; first compare roughness 0.28 with 0.5 while leaving the rest unchanged.

## Place the camera numerically

Add a camera with these settings:

| Setting | Value |
| --- | --- |
| Location | X 0, Y −12, Z 7 |
| Rotation mode | XYZ Euler |
| Rotation | X 65°, Y 0°, Z 0° |
| Lens type | Perspective |
| Focal length | 50 mm |
| Sensor fit / width | Horizontal / 36 mm |
| Clip start / end | 0.1 / 100 |
| Depth of field | Off |

Make it the scene's active camera and inspect its camera view. These coordinates aim toward the columns from above their front side. Setting sensor width as well as focal length removes an otherwise hidden variable from the framing. Blender's camera documentation explains how these settings affect the view and how clipping limits visible distance. [Cameras](https://docs.blender.org/manual/en/latest/render/cameras.html)

Set output resolution to **1920 × 1080**, square pixels, and use **50%** resolution for a 960 × 540 preview. Check that all columns have breathing room around their silhouette. Leave depth of field off while evaluating edge detail and focus on the composition.

## Light the forms

Use the Cycles render engine for this exercise. Add one white Area light named `Key`, located at **(0, −3, 6)** with XYZ Euler rotation **(30°, 0°, 0°)**. Choose Square shape, Size **5**, Power **1000** and enable Normalize. Keep the light's Exposure at zero where that control is available. Area-light dimensions affect the emitting surface; Normalize keeps total power consistent when its size changes. [Light Objects](https://docs.blender.org/manual/en/latest/render/lights/light_object.html)

Set the World Background colour to a neutral RGB value of **0.05, 0.05, 0.05**, with Strength **1**. This gives the unlit faces some environmental illumination. The light values are starting settings for this scene, so judge their result in a rendered preview.

Look for a clear difference between the front, side and top surfaces. If they merge, move the light sideways and render again. If the floor reflection competes with the columns, increase the floor's roughness before adding another light.

## Render, compare and keep a useful baseline

For a conventional SDR preview, select sRGB display and AgX view, with Exposure **0** and Gamma **1**. Keep these settings consistent when comparing material or light changes. When saving a display-ready PNG from Render Result, enable **Save as Render** so the view transformation is applied. [Displays and Views](https://docs.blender.org/manual/en/latest/render/color_management/displays_views.html)

Use **Render → Render Image** to produce the current frame, then save the Render Result as an RGB PNG. Blender distinguishes a single-frame render from rendering the scene's animation range. [Rendering Introduction](https://docs.blender.org/manual/en/latest/render/introduction.html)

Inspect the preview at its actual pixel size. Check separated silhouettes, grounded contact shadows, legible bevels and visible noise. Raise sampling only after identifying noise as the problem. Render one alternative with a different light position, compare both at the same exposure, and keep the clearer version. Save the accepted scene and its still together. That baseline makes later camera movement, object animation and colour variations easier to evaluate.

## Sources

- [Blender: Apply](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/apply.html)
- [Blender: Bevel Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html)
- [Blender: Principled BSDF](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html)
- [Blender: Cameras](https://docs.blender.org/manual/en/latest/render/cameras.html)
- [Blender: Light Objects](https://docs.blender.org/manual/en/latest/render/lights/light_object.html)
- [Blender: Displays and Views](https://docs.blender.org/manual/en/latest/render/color_management/displays_views.html)
- [Blender: Rendering Introduction](https://docs.blender.org/manual/en/latest/render/introduction.html)

## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Making Seamless Animation Loops](https://github.com/VJsMag/website/wiki/Making-Seamless-Animation-Loops) · [Color and Contrast for Live Visuals](https://github.com/VJsMag/website/wiki/Color-and-Contrast-for-Live-Visuals)
