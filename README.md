# C. elegans Tracking and Annotation

This project follows individual worms through contact, crossing, and temporary occlusion in microscopy videos. It includes a browser-based annotation tool and the original detection, segmentation, and tracking datasets.

## Annotation Workbench

[Download the Annotation Workbench](https://raw.githubusercontent.com/haythamlin1015-pixel/Elegans-annotations/main/annotation_workbench.zip) · [View Source](workbench/annotation_workbench.html)

1. Unzip the download and open `annotation_workbench.html` in a modern browser.
2. Open your microscopy frames and select **Bounding Boxes** or **Contours** under **Pre-annotation**.
3. Generate proposals, then edit and accept the shapes you want to keep. Export the current frame as LabelMe JSON.

The English workbench runs locally. Its intensity-based pre-annotation can merge touching worms or miss low-contrast outlines. Proposals stay separate from accepted shapes and are excluded from export until reviewed.

## Datasets

[Dataset Downloads and Formats](DATASETS.md) · [Data Use](DATA_USE.md)
