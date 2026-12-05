An LED stage may contain a centre screen, narrow wings and a fascia, all receiving parts of one video signal. Designing for it begins with three measurements. The **transport raster** is the complete image sent through the video connection. The **processor map** identifies the pixels assigned to each surface. The **content canvas** arranges the imagery for the intended audience view. These dimensions can differ. Resolume's input-map examples show how slices connect a stage layout to the processor's required image. [Resolume input maps](https://resolume.com/support/en/input-maps)

## Agree the handoff with the processor operator

Request a dated map and nominate the person responsible for updating it. Record the incoming width, height and frame rate, the assigned input connector, and any scaling or cropping applied downstream. Confirm whether your laptop feeds the processor directly or supplies a picture to a house media server that performs the mapping. Resolume supports both connected display outputs and feeds to another computer, including NDI. The destination is part of the show specification. [Resolume screens](https://resolume.com/support/en/screens)

For every surface, obtain its name, native pixel dimensions, orientation and assigned rectangle in the incoming image. Also request physical dimensions, gaps and pixel pitch if artwork must travel continuously across the stage. Have the operator identify the preset that matches those documents. A screenshot is helpful, but a dimensioned export makes coordinates easier to check. Tessera can export a canvas PNG at the canvas dimensions and a CSV containing fixture data. Brompton recommends using that image as a creation guide because small or rotated fixtures can introduce edge artefacts. [Brompton project data export](https://www.bromptontech.com/online-help/Content/Tessera%20User%20Manual/03.%20Feature%20Topics/08.5%20-%20Project%20Data%20Export.htm)

Ask who will accept the completed alignment test, who controls overall brightness, and where an approved holding image comes from. Put these answers alongside the map so another operator can reproduce the handoff.

## Exercise a three-screen map

This fictional exercise assumes one 1920 × 1080 transport raster, direct laptop-to-processor delivery, square pixels, equal pixel pitch on all surfaces, and agreed pixel-for-pixel mapping without downstream scaling. Use the venue's actual specification when adapting it.

The centre surface is 768 × 384 pixels. Each wing is 192 × 384. A gap equivalent to 192 pixels separates each wing from the centre. The artistic canvas therefore measures 1536 × 384, calculated as 192 + 192 + 768 + 192 + 192 across the stage.

Coordinates below use a top-left origin. Width and height describe the number of pixels in a region. Its right and bottom limits are exclusive.

| Surface | Content origin x, y | Width × height | Transport origin x, y |
| --- | --- | --- | --- |
| Left wing | 0, 0 | 192 × 384 | 768, 0 |
| Centre | 384, 0 | 768 × 384 | 0, 0 |
| Right wing | 1344, 0 | 192 × 384 | 960, 0 |

The transport regions occupy x = 0 through 1151 and y = 0 through 383. Their combined area is 768 × 384 + 2 × 192 × 384 = **442,368 pixels**. Each region fits inside the transport raster, and the three regions have no overlap. The remaining transport area is black. In the content canvas, the two gaps occupy x = 192–383 and 1152–1343.

Create one slice per surface and select its source rectangle using the content coordinates. Arena's Input Selection supports numeric size and position adjustments. If a position control uses the rectangle's centre, calculate that coordinate as origin plus half the dimension. For example, the centre surface's transport centre is 384, 192. [Resolume input selection](https://resolume.com/support/en/input-selection)

Place the output regions at the transport coordinates. Arena's Output Transformation controls where the selected image regions appear in the outgoing raster. Keep the output region sizes exact for this exercise. [Resolume output transformation](https://resolume.com/support/en/output-transformation)

## Verify the map on the actual walls

Build a test image with surface names, upward arrows, distinct colours and inset borders. Solo each region and ask the processor operator to identify its physical destination. Display all three together, then move a vertical bar slowly across the content canvas. The bar should disappear through each designed gap and reappear on the next surface. That behaviour tests both routing and the spatial relationship in the artwork.

Capture the approved outgoing raster and a photograph of the wall. Save them with the map version and processor preset name. If a wing is swapped or rotated, resolve which mapping stage owns that correction before altering multiple stages.

## Test titles from audience positions

Make a typography card using the longest actual artist name and several representative titles. Try three candidate sizes and at least two stroke weights. Keep each title inside one continuous surface first. View it from the front, middle and farthest intended audience positions at the agreed show brightness. Ask someone unfamiliar with the text to read it aloud.

Repeat over a quiet background and the busiest visual intended beneath a title. Record the smallest successful size, the required quiet area, and the necessary hold time. Check narrow strokes and counters such as the interior of an “e”. A design that reads clearly on a laptop still needs this wall test. Use the results to make reusable title templates.

## Extend to irregular layouts

For staircases, strips and rotated cabinets, build a content guide that includes the physical relationships the animation needs. Test both a whole-stage movement and an independent composition per surface. Mixed pixel pitches require deliberate scaling if objects should appear the same physical size across surfaces.

Record each slice's input source. In Arena, routing a layer directly to a slice applies its clip and layer effects while bypassing composition processing. The slice also has controls governing input opacity and bypass/solo behaviour. Rehearse the title, fade and blackout controls through the selected route before saving the show preset. [Resolume slice routing](https://resolume.com/support/en/slice-routing)


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Projection Mapping Rehearsal](https://github.com/VJsMag/website/wiki/Projection-Mapping-Rehearsal) · [Preparing a VJ Technical Rider](https://github.com/VJsMag/website/wiki/Preparing-a-VJ-Technical-Rider) · [Designing Typography for Live Visuals](https://github.com/VJsMag/website/wiki/Designing-Typography-for-Live-Visuals) · [Pixel Mapping for Lighting Fixtures](https://github.com/VJsMag/website/wiki/Pixel-Mapping-for-Lighting-Fixtures)