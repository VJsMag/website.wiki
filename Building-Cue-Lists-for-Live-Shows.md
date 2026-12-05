A cue list turns a visual plan into actions an operator can repeat. Each cue needs a recognizable trigger, a defined picture and a way to recover when the performance changes. This guide builds a small show with manual musical entrances, a timed passage and an independently reachable holding image.

## Describe the state each cue establishes

Give cues stable identifiers before arranging the controls. A label such as `30 — Wide chorus` is easier to discuss in rehearsal than “the third blue button.” Leave room between numbers for additions, and keep the same identifier in the show file and printed notes.

Write down the resulting state: active sources, their visible levels, effects that matter, motion behavior and destination. Include the outgoing source's fate. A command that only increases an effect depends on whatever value was left by the previous action. A cue that explicitly sets the intended amount is easier to enter after a jump.

| Cue | Trigger | Resulting picture | Exit or recovery |
| --- | --- | --- | --- |
| 10 — Opening hold | Operator prepares the show | Still image; camera and title hidden | Remains until cue 20 |
| 20 — Verse | Singer's agreed entrance | Slow texture at its rehearsed level; title hidden | Loop through an extended verse |
| 30 — Wide chorus | Musician's visible signal | Wide moving scene; texture reduced; title hidden | If missed, stay in 20 until the next agreed entrance |
| 40 — Name card | Called introduction | Approved name over a restrained background | Remove text after the introduction |
| 90 — Ending hold | Final musical gesture | Final still; other sources hidden | House operator takes the next source |
| HOLD — Neutral picture | Operator recovery control | Rehearsed holding image | Resume only on an agreed cue |

These are design specifications. Implement the necessary starts, stops, levels and transitions in the chosen application, then compare its audience output with the table.

## Choose a sequence and an improvisation area

Use a linear list for the expected order and a separate set of directly reachable controls for variations. In QLab, cue lists have a playhead that advances after GO. A cue can continue playing while later cues begin; account for the active sources when programming the next picture. [QLab cue lists](https://qlab.app/docs/v5/fundamentals/cue-lists/)

QLab cue carts provide an unordered grid. They have no playhead and do not directly support auto-follow or auto-continue sequences. A Start cue in a cart can launch a sequence stored in a separate list. This makes a cart useful for independent accents or a holding-image action, provided its interaction with the main list has been rehearsed. [QLab cue carts](https://qlab.app/docs/v5/fundamentals/cue-carts/)

For this example, keep cues 10–90 in the planned sequence and place HOLD on a dedicated control. Make its meaning specific: establish the neutral picture and prevent any pending automated entrance from replacing it. Merely drawing another layer on top may leave the underlying sequence running.

## Test the difference between start timing and completion timing

In QLab, **auto-continue** schedules the next cue from the current cue's start using its post-wait. **Auto-follow** waits for the current cue to complete. These choices can produce very different pictures. [QLab cue sequences](https://qlab.app/docs/v5/fundamentals/cue-sequences/)

Create an isolated rehearsal with two cues. Give the first a four-second duration and no pre-wait. With auto-continue and a 1.5-second post-wait, the second begins 1.5 seconds after the first starts. For the comparison, remove waits and select auto-follow: the second begins when the four-second cue completes. Replace the first with an eight-second version and repeat. The exercise reveals which transition depends on media length.

Keep the entry into a musician-led section manual when its duration can change. Inside a fixed visual passage, automation can handle a rehearsed series of events. Write the point where control returns to the operator beside that passage.

## Make Resolume column behavior explicit

In a column-based setup, build one column for each principal picture. Resolume's **Ignore Column Trigger** allows a layer to retain its current clip when a new column is launched; individual clips can override the layer setting. Inspect this deliberately for persistent backgrounds, cameras and text. A retained title can survive a scene change that appears complete in the cue notes. [Resolume layers](https://resolume.com/support/en/layers)

If using Autopilot, record the duration rule and the level at which it is configured. Its timing can follow seconds, beats, clip transport or a chosen clip in a column. Composition and group automation can also follow a master layer. Use one clear timing owner for the rehearsal and check its stopping condition. Changing a clip's duration can change an automated passage. [Resolume Autopilot](https://resolume.com/support/en/autopilot)

Run every main column after HOLD as well as after its expected predecessor. Check retained clips, opacity, blend mode, effect bypass and text. Also test what happens when the same cue is triggered twice: restarting an animation may be intentional, while duplicating a timed action may not be.

## Rehearse operator errors and interrupted passages

In a rehearsal copy, try a premature GO, a duplicate GO and a missed entrance. Then stop halfway through an automated passage and resume at cue 30. The audience image and the next armed cue should both be identifiable.

QLab offers a minimum interval between GO commands and a keyboard key-up requirement. Its GO interval protection does not cover every trigger route: individual cue triggers and AppleScript GOs are excluded. Test the actual controller path. Escape invokes Panic; a second press during the fade hard-stops the affected playback. Set and rehearse the workspace's panic duration. [QLab workspace settings](https://qlab.app/docs/v5/fundamentals/workspace-settings/)

A stop command can remove the picture that was covering another source. Observe the final output after stopping, and distinguish the application's stop action from the house operator taking a fallback feed.

## Finish with a handover exercise

Ask a second operator to run the sequence from its cue notes. Have the musician extend the verse, skip the introduction and request the ending early. Record each ambiguous instruction, then revise the cue state or trigger description. Save the approved show revision with the cue sheet and a picture of each principal look.

## Sources

- [QLab 5: cue lists](https://qlab.app/docs/v5/fundamentals/cue-lists/), [cue carts](https://qlab.app/docs/v5/fundamentals/cue-carts/) and [cue sequences](https://qlab.app/docs/v5/fundamentals/cue-sequences/)
- [QLab 5: workspace settings](https://qlab.app/docs/v5/fundamentals/workspace-settings/)
- [Resolume: layers](https://resolume.com/support/en/layers) and [Autopilot](https://resolume.com/support/en/autopilot)

## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Planning Visuals with a Musician](https://github.com/VJsMag/website/wiki/Planning-Visuals-with-a-Musician) · [Tempo Sync and Timecode](https://github.com/VJsMag/website/wiki/Tempo-Sync-and-Timecode)
