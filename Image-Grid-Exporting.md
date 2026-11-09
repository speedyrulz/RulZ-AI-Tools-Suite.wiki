# Exporting

Click **Export Image…** (Ctrl+E) to save the grid as one picture.

![The Export window with its size, format and preview](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/image-grid/screenshots/03-export-dark.jpg)

## Size

- **Full resolution (100%)** is the size where every picture keeps its original resolution (each tile is as big as
  the largest picture).
- **Scale (% of original)** goes from 1% to 200%. The slider covers 1% to 100%; to go higher, type the number
  (up to 200) in the box next to it. The **100%**, **75%**, **50%**, **25%** and **10%** buttons jump straight to
  those sizes. The **Output resolution** box shows the exact width and height in pixels of the file you'll get.
- Above 100% the pictures are enlarged, so they'll look softer.
- Under the size, the box shows roughly how much memory saving will need, about twice the size of the image itself.

## Format

| Format | When to use it |
| --- | --- |
| **PNG (lossless)** | The default. Best quality, and the only one that keeps a transparent background. Bigger files. |
| **JPG (smaller file)** | Much smaller files. Set **JPG quality** with its slider, from 10 to 100 (92 at the start). A transparent background turns white. JPG can't be more than 65,535 pixels wide or tall. |

## Preview and saving

The preview on the right shows the result. For a large grid it's shrunk to fit, and the note under it says the real
size of the saved file.

Click **Save…** (or press **Enter**) and choose where to save it; the suggested name is `RulZ Image Grid.png` (or
`.jpg`). **Cancel** (or **Esc**) closes the window without saving. While it saves, the window shows its progress, and the size, format
and quality controls are locked. The window can't be closed until the save finishes. When it's done, the bar at the
bottom of the main window says where the file went.

Saving over an existing file only replaces it once the new one is complete, so if a save fails, the old file is
still there.

## Warnings

The Export window warns you before you save when:

- the image would be **too large to make** at all (over 500 million pixels): lower the scale;
- it's **very large** (over 150 million pixels), so saving may take a while and use a lot of memory;
- a **JPG** would be too wide or tall, or would lose the **transparent** background;
- the scale is **above 100%**, so the pictures will look softer.

For an image that's too large, or a JPG that's too wide or tall, **Save…** is greyed out until you lower the scale
(or switch to PNG).

If saving fails because the PC ran out of memory, try a lower scale.
