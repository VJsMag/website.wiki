A recording preserves the visual performance for review, editing, and release. A stream also has to reach viewers continuously through a particular service and connection. Plan both outputs before the show so the capture machine, audio operator, and VJ know what picture and sound each destination receives.

Start by naming the intended recording. A clean composition capture preserves the generated image, while a camera view documents how the projection or LED wall looked in the room. If both matter, arrange both feeds and label their files clearly. Write down the opening cue, closing cue, and person responsible for starting and stopping capture.

## Bring the intended picture into OBS

Build and test the capture route with the exact software versions used for the show. Resolume documents sending its composition to OBS over NDI using an OBS receiver plugin, and sharing through Syphon on macOS. Confirm the receiver or plugin is available and compatible in your installed OBS version before relying on the route. [Resolume streaming guide](https://resolume.com/support/en/streaming)

Name the source `VJ Clean Mix` and test a moving image with labeled corners. Check that the recording sees the full intended composition. For a projection-mapped show, decide whether to capture the creative canvas, the transformed projector feed, or both. A transformed feed may look unusual on a normal rectangular screen because its geometry serves the physical installation.

## Set canvas, output dimensions, and frame rate

In OBS, **Base (Canvas) Resolution** defines the workspace containing your sources. **Output (Scaled) Resolution** defines the scaled video dimensions used by the output, subject to any additional output settings. **Common FPS Values** sets the output frame rate. Changing the canvas can require repositioning sources, so establish it before arranging the scene. [OBS overview guide](https://obsproject.com/kb/obs-studio-overview)

For example, a 1920 × 1080 composition can occupy a matching OBS canvas and recording frame. Choose a supported frame rate that captures the motion you need, then test the whole route. If the delivery is a different aspect ratio, prepare that composition deliberately and inspect text, masks, and frame edges. Log the actual recorded dimensions and cadence during the test.

## Configure a local recording and a stream

Choose the recording destination and make a short recording before configuring the public transmission. OBS supports recording while streaming. Its recording settings allow quality and encoder choices, and a recording quality setting beyond **Same as stream** consumes additional resources. Choose a quality setting suited to the local master, then exercise recording and streaming together. [OBS standard recording guide](https://obsproject.com/kb/standard-recording-output-guide)

Set streaming parameters against the destination service's current requirements and the usable upload capacity at the venue. Dense particles, fine noise, and rapid cuts deserve particular attention in the test because they can expose visible compression. Review a received stream on a second device and compare it with the local recording. Select settings from those results and the delivery requirements.

## Select the exact recording format

MKV is a practical capture option because OBS recommends it for resilience when recording stops unexpectedly. After a normal stop, OBS can remux a compatible recording to MP4 through **File → Remux Recordings**. Test the resulting file in the intended editor. [OBS standard recording guide](https://obsproject.com/kb/standard-recording-output-guide)

Current OBS documentation also describes **Hybrid MP4**, introduced in OBS 30.2, and **Hybrid MOV**, introduced in OBS 32.0. They write fragmented data and finalize it for broad compatibility after recording. OBS describes these formats as recoverable after an interrupted write. Their supported codecs differ, so check the chosen video and audio combination. [OBS Hybrid MP4 and Hybrid MOV guide](https://obsproject.com/kb/hybrid-mp4)

Traditional MP4 and MOV depend on finalization and can become unusable after an interrupted recording. Check the full format name in OBS and include it in the capture notes. Recovery depends on the recorded data that reached storage, so verify a completed file before leaving the venue. [OBS audio and video formats guide](https://obsproject.com/kb/audio-video-formats-guide)

## Route the house mix explicitly

Agree with the audio operator on the feed for the recording. Note the source bus, physical connection or network route, receiving interface channels, and expected channel layout. In OBS, select that device explicitly as the intended audio input. A source added to a scene can duplicate a device also enabled globally in **Settings → Audio**, creating an echo. Check both places. [OBS audio sources guide](https://obsproject.com/kb/audio-sources/)

During rehearsal, speak or play a recognizable sound through the agreed feed, then listen to the saved test file. Verify left and right channels, level, and any separate tracks required for editing. If a room microphone is included, label it and set its contribution deliberately. Recheck after the house operator changes routing.

## Test sync and the heaviest cue

Record a short sequence containing a visible cut or flash paired with an intentional audio click. Use a test generated from a common timeline where possible. Inspect the saved file frame by frame and listen for alignment. For a live camera, record a clap that reaches both the camera and the intended audio route. Check sync again near the end of a longer rehearsal to look for drift.

Run the busiest visual cue while recording and streaming together. OBS's performance guidance recommends reducing output resolution or frame rate when the system cannot sustain the workload. A hardware encoder still shares a machine with rendering, capture, effects, and other tasks. Watch for render or encoder overload, adjust the workload, and repeat the same test. [OBS encoding performance guide](https://obsproject.com/kb/encoding-performance-troubleshooting)

## Finish with a verified file

Allow the closing cue and intended audio tail to finish, stop recording cleanly, and wait for file writing to complete. Open the saved recording in a player, inspect the beginning, middle, and ending, and verify duration, image, and audio. Import a short section into the editor used for delivery.

Record any dropped sections or show interruptions in the notes. Copy the verified capture and its settings into the show archive, then compare the copied file with the source using the archive's verification procedure. The capture record should identify which output was recorded, the audio route, format, encoder settings, software versions, and the result of the playback check.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Sharing Video with Spout Syphon and NDI](https://github.com/VJsMag/website/wiki/Sharing-Video-with-Spout-Syphon-and-NDI) · [Preparing a VJ Show Archive](https://github.com/VJsMag/website/wiki/Preparing-a-VJ-Show-Archive)