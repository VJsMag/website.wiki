Video sharing lets a generative patch, a live mixer, and a mapping application contribute to one performance. Give each application a clear job and each feed a recognizable name. A route such as “particle patch into the VJ mixer, then mixer into the mapping application” is easy to rehearse and diagnose.

## Choose a route that fits the computers

Spout shares video between compatible applications on one Windows computer through the graphics hardware. A practical use is feeding an interactive sketch into a mixer while keeping the sketch's controls available to its operator. Check that both applications support Spout, either directly or through a compatible plugin. [Spout project](https://spout.zeal.co/)

Syphon provides local image sharing between compatible macOS applications. Its framework supports alpha channels and arbitrary frame rates, while actual performance depends on the applications and computer. For a first test, send a simple moving image at the resolution you intend to use during the show. [Syphon project](https://syphon.info/)

NDI carries video between applications and computers over an IP network, including routes between macOS and Windows. It suits a second operator supplying imagery or another machine receiving the finished mix. Record the sender name, receiving application, resolution, and intended frame rate in your show notes. [Resolume NDI documentation](https://resolume.com/support/en/NDI_inputs_and_outputs)

## Build a local patch

Start with the source application open and its sharing output active. Name that feed after its purpose, such as `Particles`, so it stays recognizable when another application starts broadcasting. In Resolume, active Syphon or Spout sources appear in the **Sources** tab. Drag the chosen source into a clip slot, trigger it, and check the composition. Resolume can also share its own composition from the **Output** menu. In Arena, an Advanced Output screen can supply a selected or transformed part of the image. [Resolume Syphon and Spout guide](https://resolume.com/support/en/syphonspout)

Keep a small patch table beside the project. For example, `Particles` comes from the sketch and enters layer 2, while `Mapped Mix` leaves the mixer for the mapping application. If both applications can send and receive, select the intended source explicitly. Receiving the downstream application's output back into the upstream mix can create a recursive image. Rehearse deliberate feedback as its own cue so you can control its brightness and cut it cleanly.

## Set up an NDI contribution

For an initial two-computer test, connect both machines by wired Ethernet to the production network and confirm the network operator's addressing arrangement. Default NDI discovery uses mDNS within the local subnet. A managed network can restrict that discovery traffic, so ask its operator to check the permitted route when the source list stays empty. [NDI discovery documentation](https://docs.ndi.video/all/getting-started/white-paper/discovery-and-registration/mdns)

Enable the sender's NDI output and choose that named feed in the receiving application. In Resolume, NDI sources appear under **Sources**, and enabling NDI in **Output** sends the composition. Arena can publish individual Advanced Output screens as separate sources. Test the exact application versions you plan to take to the venue. [Resolume NDI documentation](https://resolume.com/support/en/NDI_inputs_and_outputs)

Ask the contributing operator to display a source name, moving counter, and labeled frame edges during setup. Confirm those features at the receiver before adding effects. Save the receiver selection, then stop and restart the sender during rehearsal to learn whether the receiver reconnects and what the audience would see during the interruption.

## Budget bandwidth at the busiest link

NDI's bandwidth guidance gives up to roughly 150 Mb/s for a typical 1080p60 stream in the high-bandwidth workflow it describes. Treat this as a planning reference for that workflow. NDI variants, content, formats, and implementations can produce different traffic. [NDI bandwidth guidance](https://docs.ndi.video/all/getting-started/white-paper/bandwidth)

Using that reference, three such feeds arriving at one receiver total approximately `3 × 150 = 450 Mb/s`. On a nominal 1 Gb/s receiver link, that is 45% of its headline rate before allowing for overhead and other traffic. This calculation identifies a link to measure. It cannot establish the number of streams a whole system will sustain. Exercise every feed together with the actual show content, observe utilization and dropped frames, and preserve headroom for peaks. Count additional receiver traffic according to the transport configuration used at the venue.

## Check transparency and motion

Send a translucent shape over a transparent background, then composite it over a checkerboard at the receiver. In TouchDesigner, **NDI Out TOP** has an **Include Alpha** option, an output frame-rate setting, and diagnostics for skipped frames. Enable alpha when the receiving composition requires it and verify the receiving application preserves it. A 60 fps output setting also needs a source patch that can produce frames consistently. [Derivative NDI Out TOP documentation](https://derivative.ca/UserGuide/NDI_Out_TOP)

Use a rotating line to examine motion with the full effects stack running. Compare the generator's own viewer, the received feed, and the final display. Record any delay that matters to a performer using the image as feedback. The result belongs to that complete setup, including rendering, receiving, processing, and display settings.

## Troubleshoot the connection you can observe

| Symptom | Next test |
| --- | --- |
| A local source is missing | Confirm its sharing output is active, then check the exact application and sender name. Restart the source during rehearsal and watch the receiver list. |
| An NDI name appears but the picture stays offline | Check reachable addressing, the chosen network path, and application permissions with the network operator. Discovery and delivery can fail independently. |
| The picture arrives but stutters | Compare the source frame rate with the received motion. Test a simpler patch and one feed at a time, then restore the full workload. |
| Transparent areas become solid | Inspect the source alpha, the sender's alpha setting, and the receiver's compositing mode with the checkerboard test. |

For Resolume network failures, also check its local-network permission on macOS and the application's firewall allowance. Make changes within the venue's network configuration. [Resolume NDI troubleshooting](https://resolume.com/support/en/NDI_inputs_and_outputs)

## Rehearsal exercise

Build a two-minute cue using one external generator. Start with a local clip, bring in the shared image, return to the clip, and restart the generator while the clip plays. Repeat at the show's resolution with all outputs active. Save the patch names, observed frame rate, and recovery action alongside the composition so the second operator can reproduce the route.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Live Cameras in a VJ Set](https://github.com/VJsMag/website/wiki/Live-Cameras-in-a-VJ-Set) · [Testing VJ Hardware Performance](https://github.com/VJsMag/website/wiki/Testing-VJ-Hardware-Performance) · [Managing a VJ Show Network](https://github.com/VJsMag/website/wiki/Managing-a-VJ-Show-Network)