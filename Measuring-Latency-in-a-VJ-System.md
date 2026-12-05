Latency is the time between an event and its visible response. A show can maintain a steady frame rate while still displaying actions noticeably late. Begin by naming the two events being compared, then measure them through the route used during the performance.

## Choose the measurement boundary

| Question | Starting event | Ending event | What the result includes |
| --- | --- | --- | --- |
| How delayed is the live camera? | Physical movement in front of the camera | That movement on the audience screen | Camera, capture, processing, transport and display |
| Do two outputs match? | A marker appearing on reference output A | The same marker on output B | The difference between the two routes |
| How responsive is the controller? | A verified electrical or logged input event | The resulting visible change | Input handling through display, depending on the reference |
| Does the picture align with the music? | Audible marker at the listening position | Corresponding visible marker | Relative audio and video arrival at that position |

A filmed finger touching a pad does not establish the exact instant its switch registers. Similarly, a laptop preview already has its own display delay. Label a result according to the boundary actually observed.

NVIDIA's explanation of system latency separates peripheral, computer and display contributions. Its software measurement facilities require supported integration; an application FPS counter is not automatically a measurement of the complete route. [Understanding and measuring PC latency](https://developer.nvidia.com/blog/understanding-and-measuring-pc-latency/)

## Build a simple camera-to-screen test

Use a large card with a clearly different appearance on each side. Place it in the live camera's view. Position a second recording camera so its image contains both the physical card and the card's image on the final display. Flip the card slowly enough to identify each change, leaving several seconds between repetitions.

Record at the highest reliable capture frame rate available, with enough light and a short enough exposure to identify the transition. Verify the actual capture rate. A phone may capture at 240 frames per second and save a slow-motion presentation that plays at 30; the timing calculation must use the capture intervals represented by the original frames.

Choose a consistent landmark, such as the first frame where the center of the card changes color. Identify that landmark on the physical card and the screen image. Place both sampled regions at roughly the same height in the recording to reduce differences from the recording camera's rolling readout. This remains a practical estimate: shutter exposure, rolling shutter, display scanning and ambiguous transition frames limit precision.

Repeat ten times with the full show running. Keep the original recording and the frame counts so another person can inspect the result.

## Convert frames into time

For evenly spaced captured frames:

`delay in milliseconds = frame difference × 1000 / capture frames per second`

For a fictional 240 fps recording, a 19-frame difference is about 79 milliseconds. Suppose ten observations give:

`18, 19, 19, 20, 18, 19, 21, 19, 20, 19 frames`

The median is 19 frames, and the observed range is 18–21 frames, or 75–87.5 milliseconds. Report the sample count and range alongside the median. The recording interval is approximately 4.17 milliseconds; additional capture uncertainty remains. Writing “79.1667 ms” would imply more confidence than this method supports.

If the recording has variable frame intervals, use trustworthy timestamps for the original captured frames or repeat with a verified constant-rate mode. Dividing a frame count by a nominal average rate can give a misleading result.

At 60 fps, one frame interval is about 16.7 milliseconds. That describes a sampling interval, not a guarantee that the whole system responds in one frame.

## Compare routes while changing one thing

First record the complete camera-to-screen route. Then make one controlled change, such as bypassing an optional effect or comparing a supported direct camera feed with the processed path. Keep the camera format, display mode and measurement procedure consistent.

Resolume documents that capture latency depends on format, interface, device and computer, and that supported native capture paths can avoid additional processing. Use those capabilities as candidates to measure on the actual setup. Published ballpark figures cannot establish the result for a different chain. [Resolume live inputs](https://resolume.com/support/en/live-inputs)

| Test | Change | Median and range | Picture or reliability change |
| --- | --- | --- | --- |
| Baseline | Full show | Record ten observations | Describe visible quality |
| A | Bypass one effect | Repeat the same method | Note any lost look |
| B | Restore effect; change one capture option | Repeat | Note stability and compatibility |
| Return | Restore baseline | Repeat a short check | Check whether conditions drifted |

For two displays, feed both the same numbered marker and film them together. The difference measures relative arrival. It does not reveal either display's absolute delay from the original event.

## Separate delay, variation and drift

A mostly constant offset suggests a candidate for compensation. A wide spread between repeated events calls for investigation of buffering, workload or transport stability. An offset that grows during a long run needs a timing or clock investigation. Record observations at the beginning and later in the same rehearsal before selecting a remedy.

NDI's separately supplied Windows command-line Analysis tool reports received-frame size and timing. That can help investigate the network portion of a route, but it does not see the light emitted by the final screen. Keep transport diagnostics alongside the filmed output measurement. [NDI Analysis tool](https://docs.ndi.video/all/faq/ndi-tools/where-is-the-ndi-analysis-tool)

## Apply compensation to the route that arrives early

If two outputs differ consistently, adding delay to the earlier one can align them. Resolume documents a per-screen delay of 0–100 milliseconds. Confirm that the required correction fits the available control and remeasure after changing it. [Resolume screen adjustments](https://resolume.com/support/en/screens)

OBS's Render Delay filter delays a source image. Use it when that picture needs to arrive later relative to the other program elements. It cannot make a delayed camera react sooner. [OBS Render Delay](https://obsproject.com/kb/render-delay-filter)

For audiovisual alignment, work with the audio operator and check the representative audience position. A recorder can introduce its own audiovisual offset, so calibrate the recording method before treating a recorded click-to-picture difference as precise. Recheck the actual performance after compensation, including the busiest scene and any alternate output route.

## Sources

- [NVIDIA: Understanding and Measuring PC Latency](https://developer.nvidia.com/blog/understanding-and-measuring-pc-latency/)
- [Resolume: live inputs](https://resolume.com/support/en/live-inputs) and [screens](https://resolume.com/support/en/screens)
- [NDI: Analysis tool](https://docs.ndi.video/all/faq/ndi-tools/where-is-the-ndi-analysis-tool)
- [OBS: Render Delay filter](https://obsproject.com/kb/render-delay-filter)

## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Live Cameras in a VJ Set](https://github.com/VJsMag/website/wiki/Live-Cameras-in-a-VJ-Set) · [Testing VJ Hardware Performance](https://github.com/VJsMag/website/wiki/Testing-VJ-Hardware-Performance)
