# FigureCode review site

Static site of FigureCode generation results + L2 evidence judge scores.

- **Tracks:** 35 (filtered to non-buggy `*_l2evidence` runs,
  partial `h_qwen35_122b_a10b` dropped)
- **Code-gen sample slice:** 30 common idx
  shared across all 30
  code-gen tracks ([0, 1, 3, 5, 6, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 20, 21, 22, 24, 25, 27, 28, 29, 30, 31, 32, 33, 34, 35])
- **T2I sample slice:** 21 common idx
  shared across the 4 T2I tracks ([6, 12, 14, 18, 21, 25, 29, 30, 35, 39, 41, 49, 50, 56, 58, 60, 61, 67, 69, 73, 74])
- **Judge:** Gemini-3.5-Flash with `html_evidence + paper_evidence` schema.

## How to host

This folder is fully static.

1. Create a new private GitHub repo, e.g. `figurecode-review-site`.
2. Copy this entire folder into the repo root and push.
3. Repo settings -> Pages -> deploy from main branch / `(root)`.
4. The landing URL is `index.html`.

## Layout

```
index.html               landing: per-track score table
style.css
papers/<idx>.txt         paper text (one per dataset idx)
tracks/<track>/
  index.html             sample table with per-qid scores
  samples/<sid>/
    index.html           3-panel viewer (image | html | scores+evidence)
    generated.html       the model's generated HTML (rendered in iframe)
    raster.<ext>         T2I raster (only for a_* tracks)
    scores.json          raw judge output
```
