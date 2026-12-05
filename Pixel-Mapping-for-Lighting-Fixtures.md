Pixel mapping turns positions in an image into values for individual lighting pixels. A moving band in the composition can travel along a row of tubes, while a color field can connect those tubes visually with the main screen. Begin with a patch that identifies every controlled pixel, its channel order, and the operator responsible for its output.

An LED video wall usually receives a video frame through a processor, which distributes regions of that frame to its panels. A DMX pixel fixture receives channel values assigned to its emitters. Ask the supplier which interface the equipment exposes before preparing the map. [Resolume input maps](https://resolume.com/support/en/input-maps)

## Read the selected fixture mode

Obtain the channel table for the exact fixture mode. Record pixel count, color order, bit depth, master controls, and the direction in which pixels are numbered. A fixture with 40 visible pixels may expose one combined color control in one mode and individual pixel control in another.

A pure 8-bit RGB pixel needs three slots, with one value for each color. RGBW adds a white slot. Additional dimmer, shutter, macro, or control channels increase the complete fixture footprint. Resolume's Fixture Editor supports channel parameters, color formats, and grid distribution, including RGBW. Its current documentation describes 8-bit color formats, so verify another mapping method when a fixture requires a different encoding. [Resolume Fixture Editor](https://resolume.com/support/en/fixture-editor)

Label a test pixel and send red, green, and blue individually at a modest agreed level. If the observed color differs, compare the selected mode and channel order before changing the artwork. For RGBW, also test the white contribution and compare mixed colors against the intended palette.

## Calculate the universe boundary

A DMX universe has 512 slots. For pure 8-bit color data, divide 512 by the number of slots per pixel and round down. ENTTEC documents the resulting capacities. [ENTTEC pixel capacity guide](https://pixeldesigner.enttec.com/pixels-per-universe-calculator)

| Pixel format | Slots per pixel | Whole pixels per universe | Slots used |
| --- | --- | --- | --- |
| RGB, 8-bit | 3 | 170 | 510 |
| RGBW, 8-bit | 4 | 128 | 512 |

With RGB starting at slot 1, pixel 170 occupies slots 508–510. Pixel 171 would require slots 511–513, so a whole-pixel patch places it in the next universe. With RGBW, pixel 128 occupies slots 509–512. These calculations assume the universe contains only those pixel channels. Include the complete fixture footprint when adding other controls.

## Work through a five-bar patch

Suppose five vertical bars each expose 40 independently controlled RGB pixels in an 8-bit mode containing only color data. Each bar uses `40 × 3 = 120` slots. This example keeps every bar within one universe.

| Fixture | Patch universe | Start slot | Last slot |
| --- | --- | --- | --- |
| Bar A | Pixel 1 | 1 | 120 |
| Bar B | Pixel 1 | 121 | 240 |
| Bar C | Pixel 1 | 241 | 360 |
| Bar D | Pixel 1 | 361 | 480 |
| Bar E | Pixel 2 | 1 | 120 |

The first universe contains 160 pixels and leaves 32 slots unused. The fifth complete bar requires another universe. A controller that supports spanning can use a different allocation, provided its boundary handling and the sender's map agree.

For this patch, assign Art-Net Port-Addresses 1 and 2, recorded as Net 0, Sub-Net 0, Universe 1 and 2. Art-Net's Sub-Net field groups universes. The IP subnet mask determines network addressing. Record both fields distinctly. The current Art-Net specification deprecates Port-Address 0. [Art-Net 4 specification](https://art-net.org.uk/downloads/art-net.pdf)

## Build the map in Resolume Arena

In **Advanced Output**, add a **DMX Lumiverse** through the plus menu. Select the matching fixture preset, arrange its input region over the composition, and set its start channel in **DMX Output**. Duplicate and label the remaining bars. Assign the Lumiverse to the intended Art-Net node and verify its universe settings. DMX output is an Arena feature. [Resolume DMX output](https://resolume.com/support/en/dmx)

Arrange the five input regions as the bars appear from the audience, then preview a slow horizontal sweep. Check that A through E respond in the intended order. Use a vertical sweep to identify each bar's first and last pixel. A bar installed in the opposite orientation needs its sampling direction matched to that position.

Arena's **Auto Span** can expand a Lumiverse across successive universes. **Align Output** keeps individual pixels together at boundaries. Check both against the controller's patch, especially where a run crosses into the second universe. [Resolume DMX output](https://resolume.com/support/en/dmx)

## Give the lighting console clear ownership

For a first implementation, allocate dedicated universes to the VJ's color-only pixels and keep the console's fixtures on their assigned universes. Record the owner beside each destination. This makes the permitted control path explicit.

If a multiparameter fixture combines pixel colors with movement, shutter, or strobe controls, have the lighting operator configure a supported console or merging system that accepts only the intended pixel channels and supplies the remaining controls. Keep that fixture under console control until this route is verified. A dummy channel in Resolume sends its configured default value, so adding one changes transmitted data. [Resolume Fixture Editor](https://resolume.com/support/en/fixture-editor)

During rehearsal, start and stop the VJ application while the lighting operator checks the protected controls. Test a blank composition, full color, and restoration after a connection interruption. Confirm that motion, strobe, and shutter commands continue to follow the console throughout.

## Verify the patch with simple imagery

Use a single moving block, a slow gradient, and one illuminated pixel at a time. Inspect the last pixel of each universe and the first of the next. Record any reversed order, color mismatch, or unexpected grouping before introducing complex footage.

Select the intended receiver explicitly for output. The current Art-Net 4 specification requires ArtDmx to use unicast delivery to subscribed receivers. Verify the actual destination and packet behavior with the lighting or network operator. [Art-Net 4 specification](https://art-net.org.uk/downloads/art-net.pdf)

Save the fixture mode, address table, universe fields, controller configuration, output preset, and photographs of the test patterns. Reopen the project and repeat the boundary test before calling the patch ready.

## Sources

- [Resolume input maps](https://resolume.com/support/en/input-maps)
- [Resolume Fixture Editor](https://resolume.com/support/en/fixture-editor)
- [ENTTEC pixel capacity guide](https://pixeldesigner.enttec.com/pixels-per-universe-calculator)
- [Resolume DMX output](https://resolume.com/support/en/dmx)
- [Art-Net 4 specification](https://art-net.org.uk/downloads/art-net.pdf)

## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Designing for LED Walls](https://github.com/VJsMag/website/wiki/Designing-for-LED-Walls) · [Managing a VJ Show Network](https://github.com/VJsMag/website/wiki/Managing-a-VJ-Show-Network)
