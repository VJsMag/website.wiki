Synchronization becomes easier to troubleshoot when you name the relationship you want. A loop may need to complete one revolution every four beats. A pre-rendered introduction may need to show a particular frame twelve seconds into a track. Both performances also need the visible action to arrive at the audience at the intended moment. Each requirement has a different test.

## Identify the timing requirement

| Requirement | What you need to establish | Useful rehearsal observation |
| --- | --- | --- |
| Tempo | The rate of the musical pulse | Does the visual gradually gain or lose ground? |
| Phase | Where the visual cycle sits against that pulse | Does it repeat at the right rate with a consistent offset? |
| Shared musical timing | A common beat grid between applications | Do connected applications follow a tempo change together? |
| Show position | The location within a prepared sequence | After jumping forward, does the intended scene appear? |
| Audience alignment | The arrival of the image and sound | Does the visible marker coincide with its audible marker? |

Begin by agreeing who can change tempo, who launches the visual cue, and what should happen when the musician stops. Write those decisions beside the opening cue. This gives the rehearsal a definite expected outcome.

## Establish tempo and phase

Resolume allows direct BPM entry and tap tempo. With Link disabled, **Resync** resets BPM-synchronized material to the beginning of its rhythmic cycle. **Nudge Up** and **Nudge Down** temporarily change the tempo while held, allowing a gradual phase correction. A steadily growing discrepancy suggests that the rates differ. A stable offset is a reason to inspect the starting alignment. [Resolume BPM](https://resolume.com/support/en/bpm)

For an exercise, prepare a loop with one clearly recognizable event at its beginning, such as a dot reaching the top of a circle. Set its transport to **BPM Sync** and specify **four beats** for the cycle. Resolume uses its global BPM and the clip’s assigned beat count to determine playback speed. Check the assigned count explicitly. [Resolume video transport](https://resolume.com/support/en/video)

At 120 BPM, four beats occupy two seconds. Play a 120 BPM metronome with an accent every four beats and compare the accent with the dot. Deliberately start out of phase, then correct it. Next, change only the metronome to 121 BPM. Over a minute, it accumulates one extra beat against the 120 BPM visual. Restore the same tempo before correcting the phase again.

For a repeatable entrance, set **Beat Snap** to the next bar and trigger during the preceding bar. Resolume queues the launch to the chosen boundary. Repeat the launch several times and record whether the dot’s first arrival matches the accent. [Resolume clip triggering](https://resolume.com/support/en/clips)

## Share the musical clock with Link

Ableton Link shares musical beat, tempo and phase between participating applications. Transport features depend on the application and version. Ableton documents shared start and stop as an additional feature in Live 10 and later. Agree on cue launching separately and test the controls exposed by each application. [Ableton Link features](https://help.ableton.com/hc/en-us/articles/209776125-Link-features-and-functions-FAQ)

In Resolume, expose Link through **View > Show Ableton Link**, enable it and check the peer count. Its integration synchronizes BPM and position within the measure. While Link is active, Resolume disables BPM **Resync** and **Pause**. Tempo changes made in Resolume affect the other peers, including a sudden tempo doubling. [Resolume Link](https://resolume.com/support/en/link)

Repeat the four-beat exercise with a second Link-enabled application. Ask the designated operator to move from 120 to 123 BPM. Observe the transition together, then rehearse one peer leaving and returning. Record the software versions and the controls used. Give the musical operator ownership of shared tempo changes during the actual performance.

## Follow a prepared timeline with timecode

Resolume Arena supports two simultaneous SMPTE inputs. Feed the audio timecode signal into a designated audio input and choose its input and incoming frame rate in Audio preferences. Use a video clip with no audio track. Choose **SMPTE 1** or **SMPTE 2** as its transport and set its start **Offset**. Activate the clip in a layer separately. Arena follows its playhead from timecode while the clip is active. The documented delay compensation operates in frames. Route the timecode channel to its designated input and the musical program to the sound system. [Resolume SMPTE](https://resolume.com/support/en/smpte)

Build a thirty-second test sequence with elapsed seconds printed on the image and a distinctive scene at twelve seconds. Use matching 25 fps media and timecode for this exercise, beginning at `01:00:00:00`, with the clip offset set to that start. Jump the sender to `01:00:12:00` and check the twelve-second scene. Repeat from the beginning and from a later position.

During rehearsal, stop the timecode source, restart it and disconnect its feed briefly. Observe the actual behavior of the installed version. Choose a manually available holding image and practice reaching it. Add the recovery action to the cue sheet so another operator can repeat it.

## Check arrival at the audience

Synchronized applications can still produce a playback offset because their playback latency differs. Ableton documents adjusting an available compensation control to account for this. Measure the relationship at the output before deciding which control to change. [Ableton guidance on adjusting Link sync](https://help.ableton.com/hc/en-us/articles/360003280139-How-to-adjust-sync-when-using-Link)

Create a test passage with a visible marker and short audible click intended to coincide every two seconds. Record several repetitions from a representative audience position. In a constant-frame-rate 60 fps recording, four frames between click and marker represent approximately 67 milliseconds. Treat the recording as an estimate because the recorder can introduce its own audiovisual offset. Repeat with a checked recording setup and compare several events.

Change one documented compensation control at a time, write down the value and repeat from the same position. Then test the real content through the full display and audio paths. Keep the final timing notes with the show files, including the receiving input, timecode rate, cue offset, compensation value and observed recovery behavior.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [MIDI and OSC Performance Controls](https://github.com/VJsMag/website/wiki/MIDI-and-OSC-Performance-Controls) · [Preparing a VJ Technical Rider](https://github.com/VJsMag/website/wiki/Preparing-a-VJ-Technical-Rider)