# C. elegans identity tracking

This project follows individual worms through contact, crossing, and temporary occlusion in microscopy videos. The current question is whether body-point tracks can help recover the original IDs after worms separate. This page presents research progress alongside the original annotation release.

## What changed since October 2026

- **October.** External screening exposed two failure modes: touching worms could merge into one detection, and propagating a fixed mask could recover some misses while reducing mask precision. The review shifted from drawing full contours to verifying boxes and IDs across contact events.
- **November.** A retrospective replay on two previously examined videos compared the November 2 and November 27 pipelines. The later pipeline recorded fewer missed boxes and ID switches. The module comparison below shows how much of that gain can be assigned to CoTracker3.
- **December.** The next design moves CoTracker3 point evidence into association. It will test whether points sampled before contact help match the separated worms to their previous IDs. A fresh evaluation will reserve complete source videos before model selection and threshold tuning.

## November replay

![Historical pipeline comparison and CoTracker3 module comparison](november-replay.png)

The replay used 420 annotated scoring frames and 2,000 reference boxes across two previously examined videos. IDF1 and identity switches used box IoU 0.50. HOTA aggregates 19 IoU thresholds. The two dates represent different pipelines, so their difference measures the combined revision. The module comparison used the same reference frames and reports exploratory results.

The ID-only CoTracker3 pass accepted zero changes, leaving IDF1 at 84.56% and switches at seven. Backward point-guided recovery reduced missed boxes from 106 to 100 and increased false positives from 11 to 12. ID switches stayed at seven, and IDF1 moved from 84.56% to 84.51%.

## Technical roadmap

![Tested tracking workflow and proposed point-assisted association](technical-roadmap.png)

1. **Detection and baseline association.** Detect individual worms and assign tracks with one-to-one matching based on position and motion. Review missed detections, merged boxes, broken tracks, and switches separately.
2. **Point-assisted association.** Sample body points while each worm is visible and track them with [CoTracker3](https://github.com/facebookresearch/co-tracker). During contact, retain the previous IDs and defer uncertain assignments. After separation, compare the point evidence against competing detections.
3. **Backward recovery.** Use reliable observations after separation to look back for a missed worm. Measure recovered boxes, added false positives, and ID consistency on the same scoring frames.
4. **Shape and behavior.** Once identity continuity is verified, refine per-instance masks using current-frame image evidence, then extract centerlines. Use calibrated motion and body bending to distinguish translation, movement in place, and stillness.

## Original annotation release

| Archive | Format | Contents |
| --- | --- | --- |
| [Detection v2](c_elegans_detection_annotations_v2.zip) | YOLO detection | 90 training and 10 validation images |
| [Segmentation v1](c_elegans_segmentation_annotations_v1.zip) | YOLO segmentation | 43 training, 10 validation, and 4 test images |
| [Identity tracking](c_elegans_tracking_annotations_mot.zip) | MOTChallenge / CVAT MOT | Training, validation, and historical test trajectories |

The original test sequence `35mm-90002` is part of the public release. Use a new unpublished holdout for future blind evaluation.

[Detection preview](detection_example.jpg) · [Segmentation preview](segmentation_example.jpg) · [Tracking preview](tracking_example.jpg)

[File manifest](file_manifest.csv) · [SHA-256 checksums](SHA256SUMS.txt) · [Data use notice](DATA_USE.md)

Leslie Lin · [@haythamlin1015-pixel](https://github.com/haythamlin1015-pixel)
