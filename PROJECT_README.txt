Warehouse parcel annotation practice kit
Source: QM Synthetic Parcels & Packages, quailrobot/parcels-v1-sample (test split).
https://huggingface.co/datasets/quailrobot/parcels-v1-sample
License: CC BY-NC-SA 4.0 (noncommercial, attribution, share alike). https://creativecommons.org/licenses/by-nc-sa/4.0/
Original images and labels by QuailModel. All images are synthetic; original labels were generated from 3D scenes, NOT manually annotated by the candidate.
Modifications: bounding-box preview overlays, conversion to CVAT XML, label geometry and duplicate checks. Use dataset for practice; not production evidence.
Import: upload images/test to a CVAT task with the five labels (matching data.yaml), then import annotations_cvat.xml using CVAT for images format. The native XML conversion has not been tested in live CVAT.
Label TXT columns: class index, normalized center x, center y, width, height. Empty label files are legitimate negative examples.
Separate human review is still needed: count visible objects per image and record findings in the workbook.
