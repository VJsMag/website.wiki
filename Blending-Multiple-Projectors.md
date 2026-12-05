Blending joins overlapping projected images into a continuous picture. A useful rehearsal tests three things in order. The projectors must show the same content at the same physical points in the overlap, their brightness and colour must transition smoothly, and moving objects must cross the join coherently. Save a checkpoint after each stage so a later adjustment can be traced to its cause.

## Specify a two-projector rehearsal

This example assumes two 1920 × 1080 projectors, a flat screen, equal projected image sizes, matching input formats and one Resolume Arena composition. It uses a 320-pixel horizontal overlap. The measurements are a worked planning example and need confirmation with the actual lenses and surface.

The unique canvas width is **1920 + 1920 − 320 = 3520 pixels**. Its height is 1080. The overlap occupies 320 / 1920, or about **16.7% of either projector's width**.

| Image region | Source origin x, y | Source size | Local output |
| --- | --- | --- | --- |
| Left projector | 0, 0 | 1920 × 1080 | Full 1920 × 1080 raster |
| Right projector | 1600, 0 | 1920 × 1080 | Full 1920 × 1080 raster |

Coordinates use a top-left origin. The common source columns are 1600 through 1919 inclusive. If each image measures 3.60 metres wide, the planned physical overlap is **3.60 × 320 / 1920 = 0.60 metres**. The combined width is **3.60 + 3.60 − 0.60 = 6.60 metres**. Both images are 2.025 metres high at 16∶9.

Create the 3520 × 1080 composition and assign an Arena screen to each physical output. Confirm the operating system recognises both destinations, then record their exact resolution and refresh rate. Arena's Screens guide explains these output assignments and the importance of matching playback formats. [Resolume screens](https://resolume.com/support/en/screens)

## Assign responsibility for the fade

For this exercise, Arena generates the overlap fades. Record the projector's internal blending controls in their neutral state. A venue using projector-generated blending can follow its manufacturer's process instead. Epson's tiling workflow includes blend start, blend range and blend curve controls, followed by black-level and colour adjustments. Agree which controls own the calibration before the rehearsal begins. [Epson projector tiling workflow](https://files.support.epson.com/docid/cpd6/cpd65465/EN/Adjustments/Tasks/multi_projection_tiling_menu.html)

## Align the content and geometry

Make a composition-sized test card with numbered grid intersections, a horizontal centre line, circles and the two overlap boundaries. Create one source slice for each row of the table. Confirm the slice selects the entire composition as its input. Where a numeric control uses a rectangle's centre, convert from the listed origin by adding half its width and height.

Show the left image alone and establish its optical focus and framing. Repeat for the right image, then show both. Adjust their mapped geometry until matching grid intersections coincide throughout the overlap. Arena's four large corner handles apply perspective warping. Inspect the middle as well as the top and bottom before saving an alignment preset. [Resolume output transformation](https://resolume.com/support/en/output-transformation)

Arena derives the blend from slices sharing part of the composition. Make that source overlap correspond to the physical overlap, then enable edge blending on both slices. Its controls include RGB gamma, overall gamma, Power and Luminance for refining the transition. Its guide recommends at least 15% overlap as a starting point. The example's 16.7% is a rehearsal choice, with the final width determined by the actual installation. [Resolume edge blending](https://resolume.com/support/en/edge-blending)

## Match the whole images, then refine the transition

Display identical grey fields on both projectors at the agreed show operating settings. Compare the portions outside the overlap first. Work through dark, middle and light grey, then the primary colours. Record differences in tint, brightness and detail. Use the equipment's matching controls to bring the two images into a comparable range. Epson's manual demonstrates separate brightness and RGB adjustments at multiple levels from black to white. [Epson manual screen matching](https://files.support.epson.com/docid/cpd6/cpd61935/source/adjustments/tasks/multi_projector_tasks/multi_projector_matching_colors_manually.html)

Now inspect the join on several grey levels. Change one blend control at a time and compare with the saved state. A seam that improves at one level may become visible at another, so cycle through the same test sequence after each change. Include slow gradients and actual imagery before accepting the transition.

Projector black contains residual light. In an overlap, the combined residual light can make dark imagery visibly brighter. Black-level compensation lifts the surrounding areas to bring their appearance closer together. Arena provides this on the output tab. This adjustment trades some available contrast for a more even dark field.

Use a black image and several near-black images supplied through the show path to assess the result. Epson documents adjustments to the brightness and tone outside the overlap, along with model-specific restrictions and settings that reset the correction. Use the applicable procedure if compensation is owned by the projector. [Epson black-level adjustment](https://files.support.epson.com/docid/cpd6/cpd64101/source/adjustments/tasks/multi_projector_tasks/multi_projector_black_level_pl1000u_1505u.html)

## Test motion across the join

Run a vertical bar and diagonal line across the complete canvas at several speeds. Watch for a jump, duplicated edge or temporal split in the overlap. Frame synchronization concerns the timing of display updates as well as the nominal refresh rate. Resolume notes that separate outputs can update at different times even on one GPU, and that synchronising clip playheads across computers has separate timing implications. Confirm the synchronization facilities of the actual output chain. [Resolume multiple-output timing](https://resolume.com/support/en/lots-of-outputs)

Finish with a slow pan, detailed footage, a dark scene and a title spanning the join. Review from the main audience area and the intended side positions. Save the composition, output preset, projector settings, overlap measurements and test photographs. Record any remaining seam, its viewing conditions and the agreed acceptance decision so the next operator knows exactly what was achieved.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Projector Placement and Lens Planning](https://github.com/VJsMag/website/wiki/Projector-Placement-and-Lens-Planning) · [Color and Contrast for Live Visuals](https://github.com/VJsMag/website/wiki/Color-and-Contrast-for-Live-Visuals)