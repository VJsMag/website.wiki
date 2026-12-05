A performance test tells you which combination of media, effects, inputs and outputs your machine can sustain. Use a short passage from the real show as the test scene. A laptop that plays one loop smoothly still needs to demonstrate the transition where a camera, two layers and a generative patch appear together.

## Define the target before measuring

Write down the composition dimensions, frame rate, connected outputs, media formats and any recording or streaming process. Include the application version, machine, graphics processor, media drive and power mode. These details make the result useful when a later change affects playback.

At a given rendering rate, each frame has a time budget. Divide 1,000 milliseconds by the frames per second.

| Rendering target | Time available per frame |
| --- | --- |
| 30 fps | About 33.33 ms |
| 50 fps | 20 ms |
| 60 fps | About 16.67 ms |

A 60 Hz display setting describes the output refresh. Check the application's rendering rate and the movement on the audience screen as well. A slow clip can repeat frames while the rest of the composition renders normally. For a show targeting 60 fps, sustained rendering at 40 fps already misses the chosen target.

Resolume introduced **View → Show FPS & Stats** in version 7.20, displaying frame rate and hardware statistics together. Record the location and available readings in your installed version. The release notes document this menu change. [Resolume 7.20 hardware statistics](https://resolume.com/blog/24094)

## Build up the real workload

Start with one moving test image at the final output dimensions. Watch a clear diagonal line or steadily moving object. Then add the show components in the order below, recording the point where playback changes.

| Pass | Workload | What to record |
| --- | --- | --- |
| Base | One representative clip, final output connected | Render rate and visible motion |
| Mix | All layers used in the busiest cue | Rate during clip launches and crossfades |
| Effects | The actual effects chain and output mapping | Which activation produces a change |
| Inputs | Camera, generative app or network feed | New delay, stalled input or render slowdown |
| Capture | The intended recording or streaming process | Storage activity, render rate and recorded result |
| Sustained run | Repeat the complete passage with normal controls | Heat-related changes, memory growth and intermittent stalls |

Try an initial twenty-minute run to expose obvious changes over time. A final rehearsal should cover the expected set duration and its busiest transitions. Duration alone does not reproduce every failure, so include reopening the show and reconnecting the actual inputs before calling the setup ready.

## Change one part of a failing cue

Save a copy of the show for diagnosis. Repeat the same passage after each change and record the result. The observations below suggest experiments that can narrow the cause.

| Observation | Next experiment | What the result can tell you |
| --- | --- | --- |
| Playback slows when an effect is enabled | Bypass that effect, keeping the clips and output fixed | Recovery makes the effect or its interaction with the chain a candidate |
| One clip behaves worse than similar clips | Compare a supported performance-format export of the same source | Improvement suggests the decoding or file path deserves further examination |
| Stalls appear when many clips start together | Repeat with media on the intended local drive and inspect drive activity | A changed result helps identify storage or loading pressure |
| The app's rate is steady but the camera feels late | Compare direct camera monitoring with the processed feed | The capture or display route may be adding delay |
| Performance declines after several minutes | Record temperature, clock behavior and memory readings while the scene repeats | Time-dependent change warrants a sustained test of that component |

DXV is a format to test for Resolume playback because Resolume can decompress it on the graphics processor. Rendering an additional copy also changes file size and storage demand, so compare the complete cue on the intended media drive. [DXV rendering and playback](https://resolume.com/support/en/rendering-to-dxv)

## Investigate a generative patch

For TouchDesigner, the **Performance Monitor** helps identify operator cooking and CPU-side delays. Read those measurements alongside GPU information. An inexpensive CPU call can enqueue substantial image processing on the graphics processor. Use a short capture around the slow passage, then return to normal playback to check whether the change helped. [Performance Monitor](https://derivative.ca/UserGuide/Performance_Monitor)

Derivative's **Probe** component visualizes CPU and GPU timing and memory. Use it to inspect the part of the network that becomes active during the problem cue. Try reducing the dimensions of an expensive intermediate image while keeping the final output dimensions fixed, then compare the visible result and the measurement. [Probe](https://derivative.ca/UserGuide/Palette%3Aprobe)

A 3840 × 2160 image contains four times as many pixels as a 1920 × 1080 image. Lowering an intermediate resolution can therefore reduce the work of image effects. The actual speed change depends on the operators, memory transfers and other costs in that patch. Keep the reduction only if the projected image still serves the cue.

## Record a result another operator can repeat

Use a compact log with the machine and application version, test scene, outputs, lowest sustained rendering rate, visible defects and the change that resolved them. Label a result as observed only after running the test. Preserve both the scene and its media so a replacement machine can perform the same exercise.

Choose one simpler fallback look and give it a reachable control. During rehearsal, switch to it from the busiest cue and back again. This confirms that the fallback itself loads and that the operator can recover the show without searching through decks.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Building a VJ Loop Library](https://github.com/VJsMag/website/wiki/Building-a-VJ-Loop-Library) · [Sharing Video with Spout Syphon and NDI](https://github.com/VJsMag/website/wiki/Sharing-Video-with-Spout-Syphon-and-NDI)