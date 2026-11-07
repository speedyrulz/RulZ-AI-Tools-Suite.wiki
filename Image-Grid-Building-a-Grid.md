# Building a Grid

![The main window: toolbar, grid and side panel](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/image-grid/screenshots/02-light.jpg)

## Adding pictures

- **Add Images…** (Ctrl+O) picks files.
- **Drag and drop** files or folders onto the window. Over the grid, a red outline shows the spot they'll go in;
  dropped anywhere else, they go at the end.
- A folder's pictures are added in file-name order, the way people count: `img2` comes before `img10`.
- Big batches load several pictures at once, and the bar at the bottom counts them in ("Loading images… 37 of 500").
- Supported: JPG, PNG, BMP, GIF, TIFF, WebP, ICO and JFIF. HEIC/HEIF work when the Windows HEIF extension is
  installed. Photos taken sideways are turned the right way up automatically.

If some files can't be opened, the app lists them and adds the rest.

## Arranging them

- **Drag a picture** to a new place in the grid. Press **Esc** while dragging to cancel.
- **Sort A–Z** puts them in file-name order, the way people count: `img2` comes before `img10`.
- Click a picture to select it. The bar at the bottom shows its name, size and where it is on your PC.
- **Remove** (or **Delete**) takes the selected picture out of the grid. **Right-click** a picture for
  *Remove from grid* and *Show in File Explorer*.
- **Clear All** empties the grid (it asks first).

Removing a picture only takes it out of the grid. Your files are never changed or deleted.

## Zoom

The **Zoom** slider in the toolbar changes how big the grid looks on screen; it doesn't change the exported image.
**Fit** shows the whole grid, **100%** shows it at full size, and **Ctrl + mouse wheel** zooms too.

To stay quick with hundreds of pictures, the app keeps a small copy of each one. When you zoom in, the pictures on
screen load a sharper copy in the background, so they may look soft for a moment before the full detail appears.

## The side panel

### Grid

| Setting | What it does |
| --- | --- |
| Columns | How many pictures across. The rows follow from how many pictures there are. |
| Padding (px) | The space between pictures and around the edge. |
| Background | White, Light gray, Dark gray, Black, or Transparent (PNG only). |
| Text color | **Auto** picks black or white to stand out on the background, or choose Black, White or Gray. |
| Enlarge smaller images to fill tiles | Every tile is as big as the largest picture. On: smaller pictures are scaled up to fill it. Off: they stay at their own size, centered. |

### File names

**Show file name under each image** shows the name without its extension (`portrait_01.png` shows as
`portrait_01`). **File name size (px)** sets the text size.

### Row & column labels

- Turn them on with **Show column labels** and **Show row labels**.
- Type them in the boxes, **one per line**: column labels go left to right, row labels top to bottom.
- Or **double-click a header** on the grid to type its label there.
- **Label size (px)** sets the text size.
- Labels you leave empty take **no space in the saved image**. Until you type some, the grid shows faint
  *Column 1* / *Row 1* placeholders that are only there to click on; they aren't saved.

### Auto-size text & padding

Picks text sizes and padding that suit the size of your pictures. Handy when the pictures are very large or very
small and the defaults look wrong.

### Output

Shows the tile size and the size of the saved image at 100%, in pixels.

> Sizes (padding and text) are in pixels of the **exported** image at 100%. On screen you usually see the grid
> scaled down, so the text may look smaller than it will be in the file.

Next: [Exporting](Image-Grid-Exporting).
