## shoreline-temporal-dataset-samples

This repository provides a **small sample subset** of a temporally ordered shoreline (water/land) segmentation dataset.

### Contents
- **3 sequences**
- RGB images (`img/*.jpg`)
- Annotation files (`label/*.json`)

### Directory structure

```
samples/
  1/
    img/
      *.jpg
    label/
      *.json
  2/
    img/
      *.jpg
    label/
      *.json
  3/
    img/
      *.jpg
    label/
      *.json
```

### Annotation format
- Each `label/*.json` corresponds to an image in `img/` with the same stem name.
- Annotations are stored in the `shapes` field (e.g., polygons/rectangles).
- Foreground class name follows `shape[\"label\"]` as stored in the JSON.

### Notes
- This repository contains **samples only**, not the full dataset.

### License
See `LICENSE` (CC BY 4.0).
