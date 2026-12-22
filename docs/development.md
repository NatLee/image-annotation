[Back to the README](../README.md)

# Development

## Quick start

Use it online at **<https://natlee.github.io/image-annotation/>**. There is nothing to install.

To run it yourself you need Node.js 22.12 or newer:

```bash
git clone https://github.com/NatLee/image-annotation.git
cd image-annotation
npm install
npm run dev          # http://localhost:5173
```

`npm run build` writes a static site to `dist/` and `npm start` serves it. To host it under a sub-path, the way GitHub Pages does, pass the path when you build:

```bash
BASE_PATH=image-annotation npm run build   # assets load from /image-annotation/
```

## How the data flows

```mermaid
flowchart LR
  subgraph sources [Images]
    S[Bundled samples]
    R[nekos.best or<br/>Danbooru rating:g]
    L[Your files<br/>and folders]
  end
  S --> Q[Image list]
  R --> Q
  L --> Q
  Q --> E[Editor<br/>boxes, classes, undo]
  E -- Enter: submit --> D[(Browser storage<br/>annotation_data)]
  D -- reopen an image --> E
  I[Import<br/>JSON, COCO, YOLO, VOC] --> D
  D --> X[Export<br/>JSON, COCO, YOLO, VOC]
```

The browser keeps a few things in `localStorage`: `annotation_data` (submitted images, the same key the original app used), `userName`, `image-annotation:classes` and your choice of random source. Your own images are read straight from disk and never leave the browser.

The app goes online only for random pictures: once when it opens, when you press <kbd>R</kbd>, and after you submit an online picture. Each picture is one plain request with no custom headers (Danbooru may need up to three when its random pick is a video). If a source is down, rate-limiting or unreachable, you get a message with a short report code, for example `danbooru/http-503` or `nekos/network`, and the sample pictures carry on.

## Development

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server with hot reload |
| `npm run build` | Type check, then build the static site into `dist/` |
| `npm start` | Serve the built site |
| `npm run lint` | ESLint |
| `npm test` | Unit tests (Vitest): geometry, undo, storage, every import/export format |
| `npm run test:e2e` | Browser tests (Playwright) on a build served under `/image-annotation/` |

The end-to-end tests need a browser: run `npx playwright install chromium` once, or use an installed Edge or Chrome with `PW_CHANNEL=msedge npm run test:e2e`. `scripts/screenshots.mjs` regenerates the images in `docs/images/` from a running build.

The logic lives in plain, tested functions under `src/lib/` (geometry, undo history, the workspace reducer, storage and the formats in `src/lib/formats/`). The React components in `src/components/` only display that state and send actions. One table in `src/shortcuts.ts` drives the key handling, the help dialog and a test that checks the [user guide](guide.md#keyboard-shortcuts).

CI on GitHub Actions lints, tests and builds every pull request, runs the browser tests, and deploys `master` to GitHub Pages only after both pass.
