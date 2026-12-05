When the laptop shows your loop and the stage stays dark, find the last place someone can see the picture moving. A moving clip in your software’s preview, a moving picture on the switcher input, and a moving picture on the wall each prove a different part of the route.

## Agree on the handoff

Ask the house video operator for the connector and input number, the exact signal format they accept, and the destination your feed serves. Write it as one line you can both use during changeover. For example, “VJ laptop, USB-C adapter to HDMI, house input 3, 1920 × 1080 progressive at 50 Hz, upstage projector.” The numbers in this example are a venue choice. For an LED wall, also request the pixel map showing which parts of that video frame appear on the wall. [Resolume’s guide to LED input maps](https://resolume.com/support/en/input-maps)

## Line-check before doors

1. **Give the audience its own output.** For a laptop’s HDMI or DisplayPort connection, use the operating system’s extended desktop and identify the house display. In your VJ software, assign the composed picture to that display. In Resolume, a single-screen show can use **Output → Fullscreen**. Leave the controls on the laptop. [Resolume output setup](https://resolume.com/support/en/output-setup)
2. **Check the picture together.** During the agreed test window, send a card with an outer border, labeled corners, a circle, and a moving mark. Ask someone at the screen to read the corners and describe the motion. A missing corner suggests cropping, an oval suggests stretching, and a stationary mark can reveal a frozen frame. Resolume’s built-in test card also has a moving diagonal line. [Resolume test card](https://resolume.com/support/en/output-setup#show-test-card)
3. **Check the actual show cue.** Turn the card off, trigger your first look, and watch it reach the same destination. Agree on a fallback with the house operator, such as a still stored on the switcher. Rehearse who takes the still and who calls the return to your feed.

## When the audience screen goes black

If the show is live, ask the house operator to take the agreed fallback before putting a test card or desktop on the route. Then work from the observation that matches the fault.

| What you can see | What to check next |
| --- | --- |
| The clip preview moves. The composition output is black. | Trigger a known-good clip. Check its layer opacity, the master output level, and which side of the crossfader is live. Inspect the final mix before tracing cables. |
| The composition moves. The switcher reports no signal on the assigned input. | Verify the input label, selected external display, and agreed resolution and refresh rate. Test one component at a time with a known-good cable, adapter, or display at the handoff. |
| The switcher input shows your picture. The program view shows black or another source. | The signal has reached the switcher. The program view shows what its main output is sending. Ask its operator to check the on-air selection and fade-to-black state. A picture on preview can still be waiting for a transition. [Blackmagic Design’s ATEM switching guide](https://www.blackmagicdesign.com/products/atemmini/gettingstarted) |
| Program shows your cue. The stage stays dark. | Confirm which physical output feeds that screen. The operator can trace the signal from that output to the processor or projector and check its selected input and blanking state. |
| The wall shows part of the cue, but the title or one panel is missing. | Send a labeled grid in the test window. Compare its position with the processor’s pixel map and inspect the affected slice. |

For example, if the house technician says “I see the orbiting circle on input 3, but program still shows the sponsor slide,” leave the laptop settings alone. Confirm the cue to take input 3. If program changes and the projector still shows the slide, ask which switcher output feeds the projector. An independently routed output may carry a different source.

**Related guides** · [Projection Mapping Rehearsal](https://github.com/VJsMag/website/wiki/Projection-Mapping-Rehearsal) · [Wiki home](https://github.com/VJsMag/website/wiki) · [Sharing Video with Spout Syphon and NDI](https://github.com/VJsMag/website/wiki/Sharing-Video-with-Spout-Syphon-and-NDI) · [Live Cameras in a VJ Set](https://github.com/VJsMag/website/wiki/Live-Cameras-in-a-VJ-Set)