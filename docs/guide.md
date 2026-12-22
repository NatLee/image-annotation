[Back to the README](../README.md)

# User guide

![The editor: the image list with progress on the left, colour-coded boxes on the canvas, classes and boxes on the right](images/editor.jpg)

## What it does

- **Draw** a box by dragging on the image. Move it, resize it from eight handles, nudge it with the arrow keys.
- **Classes** with colours. Press <kbd>1</kbd>–<kbd>9</kbd> to pick one; it relabels the selected box too.
- **Zoom** at the cursor with the mouse wheel, pan with <kbd>Space</kbd>+drag, press <kbd>0</kbd> to fit.
- **Undo and redo** every edit, separately for each image.
- **Work through a list**: thumbnails, status and a progress bar. Open files, a whole folder, or drop them anywhere on the page.
- **Import and export** JSON, COCO, YOLO and Pascal VOC.
- **Random anime pictures** from [nekos.best](https://nekos.best), or from [Danbooru](https://danbooru.donmai.us) (general-audience `rating:g` posts only) if you pick it; press <kbd>R</kbd>. Each one is credited on the canvas: artist, a link to the post and the original source.
- From the original app: the leaderboard, the 10 × 10 grid on <kbd>D</kbd>, and a default box on every new image.

![Drawing three boxes, zooming in, and submitting with Enter](images/workflow.gif)

## Annotating, step by step

1. Type your name in the top bar. It is stored with every image you submit and shows up on the leaderboard.
2. Pick images. The app opens a random nekos.best picture to start with; six sample pictures sit in the list too and take over when you are offline. Add your own with the buttons above the list, or drop files or folders on the page. The menu above the list switches random pictures between nekos.best and Danbooru.
3. Drag on the image to draw a box. Every new image starts with one default box (a square of 25% of the short side, in the middle), like the original app: adjust it or press <kbd>Del</kbd>.
4. Press <kbd>Enter</kbd> to submit. After an online picture you get another one; after your own files or the samples, the next image in the list that still needs work.
5. Export when you are finished. Submitted work survives a page reload; unsubmitted boxes are kept while the tab is open, and the browser warns you before you close it.

The house rule, kept from the original app: **框頭，整顆頭！** Box the head, the whole head.

## Keyboard shortcuts

Press <kbd>?</kbd> in the app to see the same list.

| Keys | Action |
| --- | --- |
| Drag on the image | Draw a box on an empty part of the image |
| Drag a box / handle | Move it, or resize it |
| <kbd>N</kbd> | Add a box (centred, or next to the last one) |
| <kbd>Del</kbd> / <kbd>Backspace</kbd> | Delete the selected box (or the last one) |
| <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> | Select the next / previous box |
| <kbd>Esc</kbd> | Deselect |
| <kbd>←</kbd> <kbd>↑</kbd> <kbd>→</kbd> <kbd>↓</kbd> | Move the selected box by 1 px |
| <kbd>Shift</kbd>+arrows | Move the selected box by 10 px |
| <kbd>1</kbd> … <kbd>9</kbd> | Pick a class (relabels the selected box) |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> | Undo |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Redo |
| <kbd>Enter</kbd> | Submit and go to the next image |
| <kbd>]</kbd> / <kbd>PgDn</kbd> | Next image |
| <kbd>[</kbd> / <kbd>PgUp</kbd> | Previous image |
| <kbd>R</kbd> | Fetch a random online image |
| <kbd>O</kbd> | Open image files |
| Mouse wheel | Zoom at the cursor |
| <kbd>Space</kbd>+drag, or middle-drag | Pan |
| <kbd>=</kbd> / <kbd>+</kbd> | Zoom in |
| <kbd>-</kbd> | Zoom out |
| <kbd>0</kbd> / <kbd>F</kbd> | Fit the image to the screen |
| <kbd>D</kbd> | Show or hide the 10 × 10 grid |
| <kbd>?</kbd> | Show shortcuts and help |

On a Mac, <kbd>⌘</kbd> works wherever the table says <kbd>Ctrl</kbd>.
