A transparent title, a smoke texture and a camera image each need a deliberate relationship with the picture underneath. Start with a few controlled images and learn what happens at their edges. That small test makes it easier to choose blend modes during a performance and to diagnose a file that looks correct in one application but develops a fringe in another.

## Know how the foreground stores transparency

An alpha value of zero means transparent and one means opaque. With **straight alpha**, RGB retains the foreground color independently of alpha. With **premultiplied alpha**, the stored RGB contribution is associated with transparency. In the usual black-associated mathematical representation, `p = a × C`, where `C` is straight RGB and `a` is alpha. A red pixel with `C = (1, 0, 0)` and `a = 0.25` therefore has premultiplied RGB `(0.25, 0, 0)`.

Import interpretation matters at partially transparent edges. Treating black-matted footage as straight can leave a dark fringe. An export matted against another color requires that color during interpretation. After Effects exposes these choices through **Interpret Footage > Main**. Match the export convention and inspect the edge over several backgrounds. [Adobe footage interpretation](https://helpx.adobe.com/after-effects/desktop/work-with-footage-items/import-and-interpret-footage-items/importing-interpreting-footage-items.html)

## Establish the calculation space

The reference calculations here use **linear-light RGB in a common color space**, with values from zero to one for the SDR examples. Have the application interpret the input colors and alpha correctly, perform the blend in that working space, and apply the intended output transform. Arithmetic on encoded display values produces a different result. After Effects offers **Linearize working color space** and **Blend colors using 1.0 gamma**, with different scopes of operation. Set up the project deliberately before producing the assets. [Adobe color management](https://helpx.adobe.com/after-effects/desktop/adjust-colors/color-management/color-management.html)

## Calculate a foreground over a background

For source `s`, background `b` and premultiplied linear RGB `p`, source-over gives

```text
p_out = p_s + (1 − a_s) × p_b
a_out = a_s + (1 − a_s) × a_b
C_out = p_out / a_out     when a_out > 0
```

Use zero RGB at zero alpha. Alpha is coverage/opacity, without a color transfer curve. [W3C compositing reference](https://www.w3.org/TR/compositing-1/)

Try a foreground with linear RGB `(0.8, 0.2, 0)`, alpha `0.25`, and an opaque background `(0, 0.2, 0.6)`. Its premultiplied contribution is `(0.2, 0.05, 0)`. The background contributes `(0, 0.15, 0.45)`. Adding them gives `(0.2, 0.2, 0.45)` with alpha one. These are working-space values. Read them before the display transform when checking the calculation numerically.

## Choose the interaction between colors

These reference functions apply per channel to opaque, straight linear-light RGB in `[0,1]`. Examples use `s = 0.4` and `b = 0.6`.

| Operation | Reference result | Example |
| --- | --- | --- |
| Source over | `s` when source alpha is one | 0.4 |
| Add, with SDR clipping | `min(1, s + b)` | 1.0 |
| Screen | `1 − (1 − s) × (1 − b)` | 0.76 |
| Multiply | `s × b` | 0.24 |

Screen and Multiply also require a compositing rule when transparency is present. For the reference blend function `B` combined with source-over, the premultiplied color is `a_s(1−a_b)C_s + a_s a_b B(C_b,C_s) + (1−a_s)a_b C_b`. Output alpha follows the source-over equation above. [W3C blending formulas](https://www.w3.org/TR/compositing-1/)

Application modes also define how layer opacity, alpha and working precision interact. Resolume documents **Alpha**, **Add**, **Screen** and **Multiply**, including implementation-specific alpha behavior. Use the table to predict simple opaque tests, then check translucent footage in the actual application. A floating-point Add operation can retain values above one until a later output stage. [Resolume blend modes](https://resolume.com/support/en/blend-modes)

## Build transparency with a mask or a key

A mask or matte supplies a spatial transparency pattern. In a multiplicative mask operation with value `m`, apply `a_new = m × a` and `p_new = m × p` to premultiplied content. A soft circular mask can reveal a moving texture while keeping the reveal shape stable. Adobe’s mask and matte tools provide several ways to define that pattern. [Adobe alpha channels and masks](https://helpx.adobe.com/after-effects/desktop/work-with-transparency-and-compositing/work-with-alpha-channels-and-masks/alpha-channels-masks-mattes.html)

A key derives transparency from image values, such as a selected color or brightness range. A luminance key on smoke changes as the smoke brightens. Inspect the resulting alpha channel while adjusting the key. Watch both the fine edge and any interior detail you want to preserve. [Adobe keying](https://helpx.adobe.com/after-effects/desktop/animate-in-after-effects/keying/keying.html)

## Rehearse a composite that exposes mistakes

Create a short animation containing a solid colored disc, a soft edge, a thin line and a translucent trail. Export with alpha and record the chosen convention. In Resolume, expand the clip’s video properties and set **Alpha Type** accordingly. A clip-level blend setting can override its layer’s blend while playing, so include that setting in the check. [Resolume clip properties](https://resolume.com/support/en/clips)

Place the animation over black, white, a saturated color and a checkerboard. Pause on the same frame for every comparison. First inspect it at its native size, then at the scale you plan to use on stage. Keep a reference export from the authoring application beside the live result.

Next, compare Alpha, Screen and Add on the translucent trail. Ask whether you want the trail to cover the background, brighten it gently or accumulate a stronger highlight. Put the disc through the same modes and note when its silhouette loses definition. Save the combinations you would actually perform.

If a fringe appears, check alpha interpretation first, then the matte color, color conversion and effects applied around the edge. If it appears only after resizing, inspect filtering and the source’s edge pixels. Repair one stage at a time and repeat the four-background comparison. Keep the corrected file, its alpha convention and the intended blend together in your media notes.


## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Building a VJ Loop Library](https://github.com/VJsMag/website/wiki/Building-a-VJ-Loop-Library) · [Color and Contrast for Live Visuals](https://github.com/VJsMag/website/wiki/Color-and-Contrast-for-Live-Visuals)