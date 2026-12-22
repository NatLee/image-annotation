<p align="center">
  <img src="docs/images/cover.png" alt="image-annotation: draw boxes in the browser and export JSON, COCO, YOLO or Pascal VOC" width="100%">
</p>

# image-annotation

[![CI](https://github.com/NatLee/image-annotation/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/image-annotation/actions/workflows/ci.yml)
[![Live app](https://img.shields.io/badge/live-natlee.github.io%2Fimage--annotation-22c55e)](https://natlee.github.io/image-annotation/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![React 19](https://img.shields.io/badge/React-19-149eca)
![Vite 8](https://img.shields.io/badge/Vite-8-646cff)

A keyboard-first bounding-box annotator that runs entirely in your browser. Open a folder of images, drag boxes around what matters, sort them into colour-coded classes, and export COCO, YOLO, Pascal VOC or JSON.

It suits any small labelling job where setting up a server would be overkill. Nothing is uploaded: your work stays in the browser until you export it. It began as a little crowd-sourcing tool for boxing anime faces, and it still does that too.

**[Open the app →](https://natlee.github.io/image-annotation/)** There is nothing to install.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/workflow.gif" alt="Drawing three boxes, zooming in, and submitting with Enter" width="100%">
      <br><b>Draw, zoom, submit</b><br>Three boxes, then Enter for the next image
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/export.png"><img src="docs/images/gallery/export.webp" alt="The export dialog with the four formats: JSON, COCO, YOLO and Pascal VOC" width="100%"></a>
      <br><b>Export in four formats</b><br>Import any of them back the same way
    </td>
  </tr>
</table>

## What it does

- **Draw** a box by dragging on the image. Move it, resize it from eight handles, nudge it with the arrow keys.
- **Classes** with colours. Press <kbd>1</kbd>–<kbd>9</kbd> to pick one; it relabels the selected box too.
- **Zoom** at the cursor with the mouse wheel, pan with <kbd>Space</kbd>+drag, press <kbd>0</kbd> to fit.
- **Undo and redo** every edit, separately for each image.
- **Work through a list** with thumbnails, status and a progress bar. Open files, a whole folder, or drop them on the page.
- **Practise on random anime pictures** from [nekos.best](https://nekos.best) or [Danbooru](https://danbooru.donmai.us) (general-audience posts only), each one credited to its artist. Six sample pictures work offline.

Press <kbd>?</kbd> in the app for every shortcut, or read the [user guide](docs/guide.md).

## Run it yourself

You need Node.js 22.12 or newer:

```bash
git clone https://github.com/NatLee/image-annotation.git
cd image-annotation
npm install
npm run dev          # http://localhost:5173
```

`npm run build` writes a static site to `dist/` that you can [host anywhere](docs/development.md#quick-start).

## Documentation

| Document | What's in it |
|---|---|
| [User guide](docs/guide.md) | Annotating step by step, and all keyboard shortcuts |
| [Import and export](docs/formats.md) | What each format contains, how imported files find their images, the JSON format |
| [Development](docs/development.md) | Hosting under a sub-path, how the data flows, what is stored and sent, tests, regenerating the pictures |

## Credits

Random pictures load straight from [nekos.best](https://nekos.best) or [Danbooru](https://danbooru.donmai.us) while you use the app; none of them are stored in this repository. Each one is credited to its artist on the canvas, with links to the post and the original source.

## License

[MIT](LICENSE)
