A projection map lets a VJ aim different parts of one moving image at different parts of a set. For a first rehearsal, use two identical square panels, one projector and a short animation. By the end, a shape should travel across both panels, and you should be able to change clips without lining up the corners again.

## Make a two-panel test card

Place the panels upright, side by side, with a small gap. Angle one panel slightly toward the projector so its four corners have a different outline from its neighbor. Both faces should be fully visible to the lens. Use a fixed projector position and focus the image before opening the mapping controls.

Make a 1200 × 600 image. Give each 600 × 600 half an inset border, a circle and an upward arrow. Label the halves **A** and **B** in different colors. Put a horizontal line through both centers. Each mark answers a question during alignment. The letters identify the source, the arrows reveal an inverted face, the circles reveal stretching on each face when viewed square-on, and the line tests the crossing. Make a second clip at the same dimensions with a white dot moving from the left edge to the right edge on that line.

## Map the still, then perform the crossing

1. **Check the output.** Assign the projector to the mapping software's output. Send the complete card first. Confirm that the projector shows both letters and the operator can still see the controls on the working display.
2. **Select the content.** Create two input regions. Region A takes the left 600 × 600 pixels, starting at x = 0. Region B takes the right 600 × 600, starting at x = 600. Both start at y = 0. In Resolume Arena these regions are called *slices* and their source bounds live in **Input Selection**.
3. **Fit the geometry.** Show A alone. In the output mapping view, move its four corner handles to the matching physical corners of the left panel. Repeat with B on the right. Check the borders on the surfaces themselves. In Arena the four-corner perspective warp lives in **Output Transformation**. [Input Selection](https://resolume.com/support/en/input-selection) · [Output Transformation](https://resolume.com/support/en/output-transformation)
4. **Play the dot.** From the audience position, watch it exit A and enter B at the same relative height. With the small physical gap, the dot will appear to step over that space. If the set calls for a visible pause while the dot crosses the gap, add a gap of the desired width to the source layout and animation, then update the source regions to match. The panels' output corners can stay in place.

## Diagnose one change at a time

| What you see | What to check |
| --- | --- |
| Both panels show A, but the outlines fit. | Solo B and look at its source bounds. The second region may also start at x = 0. |
| B shows the right letter, but its border runs onto the wall. | Recall the alignment card. Check whether the panel or projector moved, then inspect B's output corners. |
| The card lines up, but a new loop cuts off its subject. | Check that clip's aspect ratio, scaling and placement in the source canvas before changing the map. |
| The operator sees both letters, but the projector shows the desktop. | Recheck the destination display selected for the mapping output. |

Save the output preset and the composition, keep the test card with the show media, and photograph the projected card from a repeatable position. Reopen the show and switch between the still and moving dot once more. If the surfaces change at the next venue, the saved card gives you a way to check what needs adjusting before loading a performance clip. For a larger worked example, see [Resolume's input-map tutorial](https://resolume.com/support/en/input-maps).

**Related guides** · [Live Video Output and Black-Screen Troubleshooting](https://github.com/VJsMag/website/wiki/Live-Video-Output-and-Black%E2%80%90Screen-Troubleshooting) · [Wiki home](https://github.com/VJsMag/website/wiki) · [Designing for LED Walls](https://github.com/VJsMag/website/wiki/Designing-for-LED-Walls) · [Preparing a VJ Technical Rider](https://github.com/VJsMag/website/wiki/Preparing-a-VJ-Technical-Rider) · [Projector Placement and Lens Planning](https://github.com/VJsMag/website/wiki/Projector-Placement-and-Lens-Planning) · [Blending Multiple Projectors](https://github.com/VJsMag/website/wiki/Blending-Multiple-Projectors)