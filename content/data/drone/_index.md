---
title: Drone Data Catalog
summary: "Drone-based forest imagery and derived data products, as individual missions or composite missions"

show_date: false
profile: false
image:
  focal_point: ''
  preview_only: true

banner:
  caption:
  image: "tree-points.png"

---

The Open Forest Observatory drone-derived data catalog contains raw images and downstream products such as orthomosaics, canopy height models, and individual tree detections. The data can be accessed via the web catalog (links below) or programmatically using HTTP or S3 ([details here](https://zenodo.org/records/23402904)). There are two primary drone dataset types.

## [<i class="fa-solid fa-images"></i> **Composite-mission catalog**](/data/drone/composites/)

This catalog contains our highest-quality data and includes tree species predictions. Each record consists of a pair of overlapping drone missions flown at different altitudes and with different camera pitches (high altitude, downward-facing camera; low altitude, oblique camera) and processed together. The multiple views of each tree from many angles make these datasets particularly well suited for tree species classification.


## [<i class="fa-solid fa-image"></i> **Single-mission catalog**](/data/drone/single-mission/)

Individual drone missions, including the individual missions that comprise the composite missions described above, as well as missions that were not flown as part of a pair.


