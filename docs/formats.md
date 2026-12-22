[Back to the README](../README.md)

# Import and export

![The export dialog with the four formats](images/export.png)

| Format | Export | Import |
| --- | --- | --- |
| JSON | `all_annotations_<date>.json`, the same format as the original app | That file, the app's storage data, or a plain array of records |
| COCO | `coco_annotations_<date>.json` with `images`, `annotations` and `categories` (ids from 1, in class order) | Any COCO detection file |
| YOLO | `yolo_labels_<date>.zip` with `labels/*.txt` (`class cx cy w h`, 0–1), `classes.txt`, `data.yaml` and `images.csv` (each label's image URL, size and credit) | `.txt` labels, loose, zipped or in a dataset folder, with `classes.txt`, `*.names` or `data.yaml`; segmentation polygons become boxes |
| Pascal VOC | `voc_annotations_<date>.zip` with one `Annotations/*.xml` per image | `.xml` files or a zip of them |

Online pictures keep their credit in every format: a `credit` object in JSON and in COCO's `images`, `<source>` and `<owner>` in VOC, and the extra columns of YOLO's `images.csv`.

Import with the upload button in the top bar, or drop the files on the page. Imported files are matched to the images in your list by path, then by the end of the path (so a LabelImg file that says `C:\data\cats\a.jpg` finds `cats/a.jpg`), then by a unique file name. YOLO stores positions as fractions of the image size, so it needs each image's size: from `images.csv` when the zip came from this app, otherwise from the images in your list (drop a dataset folder with `images/` and `labels/` together).

## The JSON format

The export is unchanged from the original app, so old files import as they are. Coordinates are in pixels of the original image.

```json
{
  "export_info": {
    "export_date": "2026-11-04T08:15:02.113Z",
    "total_images": 1,
    "total_annotations": 1,
    "data_range": {
      "first_annotation": "2026-11-04T08:01:44.871Z",
      "last_annotation": "2026-11-04T08:01:44.871Z"
    }
  },
  "annotation_records": [
    {
      "session_id": "session_1793779304871",
      "image_url": "samples/01-picnic.webp",
      "original_size": { "width": 1280, "height": 853 },
      "display_size": { "width": 808, "height": 538 },
      "scale_factor": 0.63125,
      "annotator": "nat",
      "timestamp": "2026-11-04T08:01:44.871Z",
      "bounding_boxes": [
        { "id": "box_1793779290112_k3j9x0a1b", "x": 533, "y": 320, "width": 213, "height": 213, "label": "anime_face" }
      ]
    }
  ]
}
```

`image_url` names the image: a URL for online images, `samples/…` for the samples, and the path inside the folder you opened for your own files. `display_size` and `scale_factor` describe how large the image was on screen when fitted, as in the original app. Online pictures add a `credit` object, for example `{ "provider": "Danbooru", "artist": "…", "post_url": "https://danbooru.donmai.us/posts/…", "source_url": "…" }`; other records look exactly as before.
