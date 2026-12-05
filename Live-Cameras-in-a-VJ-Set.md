A live camera can make a visual set respond to the people and objects in the room. Hands on an instrument, a dancer's silhouette, and a small tabletop scene each provide different material. Decide what the camera contributes before placing it. A close view of playing technique needs readable detail, while an abstract texture can tolerate heavier processing and more delay.

## Build the capture route

An HDMI camera feeds the **input of a capture device**, which presents video to the computer through USB, Thunderbolt, or an internal connection. The VJ application then treats that captured picture as a source. In Resolume, drag a device from **Sources** into a clip slot and trigger it. The resulting live clip can receive effects and mix with other layers. [Resolume Live Inputs](https://resolume.com/support/en/live-inputs)

Write the route in your camera notes, for example “overhead camera, HDMI output, capture device input 1, USB connection, mixer layer 3.” Name the software source `Hands Camera`. Label its cable at the capture end, especially when several cameras use identical adapters.

Check whether the camera offers **clean HDMI**, which removes status graphics from its output. Confirm this on the captured image, including focus boxes and recording indicators. Test continuous operation, the intended power arrangement, and any automatic shutdown setting for the required duration. Elgato's camera compatibility guidance highlights clean output and sustained operation as requirements for its Cam Link workflow. [Elgato camera compatibility guidance](https://help.elgato.com/hc/en-us/articles/360041358791-Cam-Link-4K-Video-Conferencing)

## Match the signal at every stage

Write down the camera's HDMI output mode separately from its internal recording mode. Resolution describes the image dimensions, while frame rate describes how often new images arrive. A display's refresh setting belongs to the later output stage. For example, 1920 × 1080 at 50 progressive frames per second gives the capture system a specific mode to accept. Confirm that mode in the camera, capture utility, and application, including fractional rates such as 59.94 when required.

Read the specifications for the exact capture model and revision. Elgato's current Cam Link 4K documentation illustrates why this matters. It lists 2160p30 for the established model and adds 2160p60 support, using MJPEG above 30 fps, for the latest model. Similar product names can therefore cover different capture capabilities. [Elgato supported video sources](https://help.elgato.com/hc/en-us/articles/360028240951-Cam-Link-4K-Supported-Video-Sources)

If using OBS to check a device, its Video Capture source exposes resolution, frame rate, and format options. An unsupported mode can produce a blank source. Prove one supported mode first, then change one setting at a time. Buffering can improve unstable playback while adding delay, so test its effect against your performance needs. [OBS Video Capture Sources](https://obsproject.com/kb/video-capture-sources)

## Establish a repeatable camera look

Begin with a fixed subject position and representative show lighting. Choose the aperture for the required depth of field, then set shutter speed and ISO deliberately. Check whether ISO remains automatic even in manual exposure mode. Sony's α7 IV guide explicitly allows Auto ISO in that mode, which means brightness can still change as the lighting changes. [Sony manual exposure guide](https://helpguide.sony.net/ilc/2110/v1/en/contents/TP1000640136.html)

For a locked tabletop composition, try manual focus and rehearse hands moving through the working area. For a moving performer, test the camera's tracking with the actual costume and background. Use the captured picture to judge the result. Match white balance between cameras if cuts should feel continuous, or establish an intentional color difference that supports the set.

LED fixtures and screens can produce bands or flicker that depend on their drive settings and the camera's exposure timing. Where supported, variable-shutter controls permit finer adjustments. Sony's ZV-E10 II documentation says this can reduce flicker and also describes situations where it cannot eliminate it. Test bright and dim lighting cues, then examine the captured result. Treat settings such as 1/50 or 1/100 second as trials where the chosen frame rate permits them, and adjust while checking motion blur and exposure. [Sony variable-shutter guidance](https://helpguide.sony.net/ilc/2430/v1/en/contents/201h_anti_flicker_setting.html)

## Measure the delay that the performer sees

Rehearse a visible gesture while looking at the intended audience screen. To estimate total delay, record the real hand and its screen image together at a known recording frame rate, then count the gap between matching gestures. At 120 recorded frames per second, a gap of 12 frames represents approximately 100 ms. Repeat the measurement because exposure and display timing limit its precision.

Repeat with effects bypassed and then active. A cue designed around live playing may need a simpler route, while an abstract echo can use delay deliberately. Agree with the performer on the version that feels usable. Save that configuration and test it again after changing resolution or output hardware.

## Give audio one intended route

Resolume's Live Inputs documentation currently states that audio capture is unsupported. Arrange any camera sound or concert soundtrack through the audio system or recording application chosen for the production. [Resolume Live Inputs](https://resolume.com/support/en/live-inputs)

In an OBS recording setup, decide whether the recording uses the house mix, a camera microphone, or a deliberate blend. Check both input monitoring and the resulting file. OBS's mixer guide recommends listening at the source and within OBS, then recording and reviewing a representative session. [OBS Audio Mixer Guide](https://obsproject.com/kb/audio-mixer-guide)

During that check, mute sources individually to identify what each contributes. Inspect whether the same feed enters through capture audio and another input, or through a monitored output that is also being recorded. Keep the intended route and listen again for echoes. A moving meter establishes activity. Playback establishes what reached the recording.

## Creative exercise and acceptance test

Frame a performer's hands or a small object against a simple background. Build three cues from the camera. Begin with an untreated image, introduce a cropped monochrome view, then blend a distorted version with a prepared loop. Keep a local clip ready for the transition back to prerecorded content.

Run the sequence for the expected set duration with the final effects and outputs active. Check focus after movement, highlights during the brightest cue, flicker during dimming, and whether the camera stays active. In rehearsal, disconnect and reconnect the capture source while the local clip plays. Record the steps required to restore it. If capture fails, first test the manufacturer's utility, then close other applications that may hold the device before reopening the VJ source. [Resolume capture troubleshooting](https://resolume.com/support/en/live-inputs)


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Sharing Video with Spout Syphon and NDI](https://github.com/VJsMag/website/wiki/Sharing-Video-with-Spout-Syphon-and-NDI) · [Preparing a VJ Technical Rider](https://github.com/VJsMag/website/wiki/Preparing-a-VJ-Technical-Rider) · [Measuring Latency in a VJ System](https://github.com/VJsMag/website/wiki/Measuring-Latency-in-a-VJ-System)