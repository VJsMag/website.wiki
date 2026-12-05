A show archive should let another operator understand what was performed, locate the required material, and reconstruct a working setup. Build it around the exact revision used at the event. Include the recorded result and the information needed to judge a restoration against that result.

Create a folder name such as `2026-12-05_VJsMag_StudioSession_r01`. Use the event date consistently, and record its time zone in the manifest. A later migration becomes `r02`, stored alongside the earlier revision with a note explaining the changes.

## Collect the performed project

Save the project after the final verified setup, then collect its media into the archive. Resolume's **Media Manager → Collect Media** copies media and creates a composition with updated file locations. Its documentation explains that associated output setups, effects, fixtures, and presets require additional collection. Check those dependencies separately. [Resolume Media Manager](https://resolume.com/support/en/media-manager)

Open the collected project and compare it with the performed version. Check the opening cue, one cue from each deck, masks, stills, and custom assets. Record any media that requires a separate retrieval step. Keep the project structure created by the collection tool so the updated paths continue to resolve.

For a show that changed during performance, describe which saved state the archive contains. Add cue notes for improvised transitions and keep a reference capture of the actual sequence. For generative material, record significant seed values, clock settings, and external inputs so later operators understand what controlled the image.

## Save output and control state

Export the named Advanced Output preset and document the physical destination of each output. Resolume stores these presets separately from compositions and supports finding the saved preset through **Reveal in Finder or Explorer**. Include the pixel map used at the venue and a labeled photograph of the screen arrangement. [Resolume Advanced Output guide](https://resolume.com/support/en/advanced-output)

Save the selected MIDI, keyboard, OSC, or DMX shortcut presets, together with the controller model and any custom device configuration. Resolume shortcut presets are transferable XML files. Record the exact preset selected for this performance so a restore loads the intended assignments. [Resolume MIDI shortcuts guide](https://resolume.com/support/en/7/midi-shortcuts)

Write down the controls that matter most during recovery. Include the fallback cue, output mute, master level, and the action that restores normal playback. A short controller photograph with those controls labeled can make the setup much easier to check during a later rehearsal.

## Gather external dependencies

Inventory every external component used by the project, including custom effects, fonts, scripts, lookup tables, and linked subprojects. For each item, record its relative archive path or its exact version and retrieval location. Check a linked file from the archive copy to confirm the reference points to the intended bytes.

In TouchDesigner, components can reference external `.tox` files. The **Save Backup of External** option stores a fallback copy in the `.toe` for components using that mechanism. Collect the referenced component and its external media as part of the restoration exercise, and check how the project behaves when loaded from its archive location. [Derivative external-component settings](https://derivative.ca/UserGuide/Engine_COMP)

For applications and plugins that need activation, record the product, version, responsible operator, and vendor setup link. Resolume documents online, offline, and dongle registration workflows. Keep activation credentials in the team's credential store and put the retrieval reference in the private operating notes. [Resolume registration guide](https://resolume.com/support/en/registering)

## Write a useful manifest

Use a plain-text `README.md` for the restoration instructions and a CSV or JSON inventory for individual files. These examples show the information to capture.

| Field | Example or expected content |
| --- | --- |
| Show and revision | `VJsMag Studio Session`, `r01` |
| Performance time | Local date, start and end time, and `UTC` |
| Project entry point | Relative path to the collected composition or patch |
| Software environment | Exact application builds, OS version, required plugins and drivers |
| Output configuration | Resolution, frame rate, output preset, destination labels |
| Media inventory | Relative path, byte count, SHA-256 digest, role in the show |
| Reference evidence | Recording, screen photographs, cue notes, and known interruptions |
| Restoration result | Date, machine, operator, checks performed, and remaining differences |

Use explicit filenames such as `recordings/2026-12-05_StudioSession_cleanmix_take01.mkv` and `evidence/output-map_r01.png`. Keep descriptive names short enough to read in application dialogs. Put longer explanations in the manifest.

## Preserve playable references and technical metadata

Retain the original capture and create any review copy as a separately named export. Record its container, video codec, frame size, frame rate, audio format, and track layout. Choose a review format that the restoration team can open, and test it on that team's player.

For machine-readable metadata, FFmpeg's `ffprobe` can report container and stream details. From the archive root, this example writes a JSON record for the capture. Create the `evidence` directory first. [FFmpeg ffprobe documentation](https://ffmpeg.org/ffprobe.html)

```bash
ffprobe -v error -show_format -show_streams -of json \
  recordings/2026-12-05_StudioSession_cleanmix_take01.mkv \
  > evidence/cleanmix-metadata.json
```

Review that metadata alongside playback. A restoration check should include the image, audio, cue order, and output mapping that the audience experienced.

## Verify the copied files

Compute a SHA-256 digest for each finalized project, media, preset, and evidence file. Store the relative path and digest in the inventory. Recompute the digests after copying the archive and compare them with the recorded values. A mismatch identifies a file that needs investigation.

For a single file, Python 3.11 or later provides `hashlib.file_digest`. Run the example against the original and restored file, then compare the printed values. [Python hashlib documentation](https://docs.python.org/3.13/library/hashlib.html)

```python
from pathlib import Path
import hashlib

capture = Path("recordings/2026-12-05_StudioSession_cleanmix_take01.mkv")
with capture.open("rb") as source:
    digest = hashlib.file_digest(source, "sha256").hexdigest()
print(digest, capture)
```

## Rehearse a restoration and a migration

Copy the archive to a second location or restoration machine. Open its entry-point project, restore the named presets, and exercise the representative cues with the original working drive disconnected where practical. Verify controller actions and external inputs, then compare the output with the reference recording and photographs.

Document each relink, replacement, and setting adjustment. If a newer application version changes the show, save a migration revision with its own manifest, reference capture, and verification results. Finish by having another operator follow the written restoration steps and record any missing information they encounter.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Preparing a VJ Technical Rider](https://github.com/VJsMag/website/wiki/Preparing-a-VJ-Technical-Rider) · [Recording and Streaming a VJ Performance](https://github.com/VJsMag/website/wiki/Recording-and-Streaming-a-VJ-Performance)