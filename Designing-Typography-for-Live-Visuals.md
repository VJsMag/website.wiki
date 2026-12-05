Decide what the audience must read, then give that reading a clear place in the performance. A title, a lyric fragment and a caption can use similar lettering while doing different jobs. This guide develops a small text system that can be checked, edited and rehearsed. Its sizes and timings are exercise choices to evaluate on your actual screen.

## Decide what the words do

| Text role | Content decision | Performance decision |
| --- | --- | --- |
| Artist or track title | Use the approved spelling and hierarchy | Provide a stable introduction and a deliberate exit |
| Expressive lyric treatment | Agree which words may be selected, repeated or abstracted | Decide when reading gives way to texture |
| Captions | Convey the relevant speech and audio information accurately | Preserve synchronization and a dependable reading area |

W3C distinguishes captions from a transcription of dialogue alone. Captions include the speech and meaningful non-speech audio needed to understand the content, synchronized with the sound. A selection of animated lyric fragments should therefore have its own purpose, separate from any caption provision the event has agreed. [W3C captions guidance](https://www.w3.org/WAI/media/av/captions/)

Ask who approves names, translations and last-minute corrections. For captions, agree who supplies and checks the text, and how it reaches the screen. An artistic text effect should not silently become the event's entire caption workflow.

## Design one dependable layout

Begin with the longest expected title, a short title and a two-line phrase. Give them the same alignment, generous surrounding space and a consistent location. Compare a regular and a heavier weight using the actual words. Check similar forms such as `I`, `l` and `1`, punctuation, and the interior spaces in letters.

Choose line breaks that preserve the phrase's meaning. Review the longest line at the final output dimensions. If it does not fit, reconsider the wording with its owner or use an agreed second line. Avoid allowing every title to acquire a different apparent size through automatic shrinking.

Pixels describe the image, while the audience sees a physical installation. A measured letter height of 60 pixels in a 720-pixel-high image occupies 8.3% of its height. On a uniformly filled, 2.4-metre-high screen, that is about 20 cm. Cropping and mapping can change the result. The number entered in a font-size field is also distinct from a measured visible letter height.

Use that calculation to describe the setup, then test it from the actual viewing positions. It supplies no universal readable distance.

## Give motion a readable phase

For a title exercise, make a short entrance, a stationary hold and an exit. Try a quarter-second entrance, a four-second hold and a quarter-second exit as the first comparison. Ask someone unfamiliar with the wording to read it back. Adjust after observing where they hesitate.

Next, add one motion variable, such as slow horizontal movement. Keep scale, opacity and background unchanged during that comparison. If the reading becomes uncertain, restore the stationary hold or move the animation to the surrounding image. For expressive lyrics, decide whether the viewer needs to recover every word before approving distortion. Captions need a separate timing review against the actual speech.

## Protect text against changing footage

Check the text over the brightest, darkest and busiest moments of the intended background. A color pairing that works on one frame may disappear on another. Try a backing plate, a quieter region of the image or a controlled reduction of detail behind the words. Evaluate the combined result through transitions too.

W3C's contrast guidance evaluates light-dark contrast between text and its background. Its web-content criteria can inform a design review, but a numerical web contrast result alone does not establish readability across a venue with different screen sizes, viewing angles and ambient light. [W3C contrast explanation](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

## Preserve the supplied characters

Keep an approved text master and copy from it. Retain accents, punctuation and the original script. Test actual names such as `İpek` or `Zoë` rather than replacing all difficult examples with plain ASCII.

Unicode distinguishes missing-font symptoms from shaping and encoding problems. Boxes can indicate missing character support; visible characters can still have incorrect joining or misplaced marks. Check the chosen font and renderer, and ask a fluent reader to review unfamiliar scripts. Changing the spelling is not a reliable repair for a rendering problem. [Unicode display troubleshooting](https://www.unicode.org/help/display_problems.html)

## Build a small TouchDesigner title card

This exercise uses an opaque card so the typography can be judged before adding footage.

1. Create Text DATs named `draft` and `live` inside `/project1`. Put the approved short title in each.
2. Create a Text TOP. On its Text page, set **DAT** to `live`.
3. On Common, choose **Custom Resolution**, 1280 × 720, and **Output Aspect → Resolution**. Disable **Use Global Res Multiplier** for this fixed-size exercise.
4. On Font, choose an available font, **Character Set → Unicode**, **No Auto-Fit**, **Font Size X Unit → Pixels**, size 96 and **Keep Font Ratio** on. Set both alignments to **Center**. Leave Word Wrap off for the first short title.
5. Set Font Color to white, Font Alpha to 1, Background Color to black and Background Alpha to 1.
6. Duplicate the Text TOP as a private preview, change its DAT to `draft`, and keep it off the audience output.

These settings use the documented Text TOP controls. Inspect the resulting image before deciding whether 96 suits the title. [Text TOP reference](https://derivative.ca/UserGuide/Text_TOP)

Edit `draft` while `live` remains the approved version. After checking the private preview, deliberately run this in the Textport to publish the replacement locally:

```python
op('/project1/live').text = op('/project1/draft').text
```

The DAT `text` member gets or sets its contents. Use Text DATs here; table content has additional row and column formatting behavior. Keep the previous approved wording available for recovery. [DAT class reference](https://derivative.ca/UserGuide/DAT_Class)

## Rehearse the edit and viewing test

Display the longest title, the shortest title and every required script. Visit the rear and side viewing positions. Check whether stage equipment or performers cover the words. Repeat with the intended lighting and backgrounds.

Have the operator correct one deliberately misspelled rehearsal title, check it privately and replace the live version. Confirm that unfinished edits never appear. Save, reopen and repeat one replacement. Record the font, dimensions, wording, hold duration and viewing positions that were actually checked. The documentation above verifies the controls; this exercise still needs testing in your TouchDesigner build and venue.

## Sources

- [Derivative — Text TOP](https://derivative.ca/UserGuide/Text_TOP)
- [Derivative — DAT class](https://derivative.ca/UserGuide/DAT_Class)
- [W3C WAI — Captions/Subtitles](https://www.w3.org/WAI/media/av/captions/)
- [W3C WAI — Understanding Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [Unicode — Display Problems](https://www.unicode.org/help/display_problems.html)

## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Designing for LED Walls](https://github.com/VJsMag/website/wiki/Designing-for-LED-Walls) · [Compositing with Alpha Masks and Blend Modes](https://github.com/VJsMag/website/wiki/Compositing-with-Alpha-Masks-and-Blend-Modes)
