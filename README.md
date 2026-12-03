# DR_Classification_Fall_2026_Progress

## Fall Semester Progress Summary

The team established a complete, auditable diabetic retinopathy classification pipeline:

- **Data:** EyePACS 2015 dataset containing 35,126 images and 17,563 patients
- **Leakage prevention:** Patient-level 70/15/15 train/validation/test splitting using the worse eye per patient
- **Quality filtering:** Blur, field-of-view, luminance, flat-image, and duplicate detection
- **Preprocessing:** Tested Ben Graham preprocessing and LAB/CLAHE approaches
- **Model:** Small CNN trained with class-balanced loss strategies
- **Evaluation:** Reported strict five-class accuracy and ordinal accuracy within one severity grade
- **Validation:** Confirmed that no patient appears in multiple splits and that cached preprocessing is lossless and consistent

## Notebook Comparison

| Notebook | Test accuracy | ±1-grade accuracy | Notable result |
|---|---:|---:|---|
| [Focal loss](dr-data-pipeline-small-cnn-cb-loss-focal%20(4).ipynb) | 72.26% | 81.16% | Strongest strict-accuracy and ordinal performance among the focal/sigmoid comparison |
| [Sigmoid loss](dr-data-pipeline-small-cnn-cb-loss-sigmoid%20(5).ipynb) | 72.26% | 80.82% | Comparable strict accuracy, with weaker rare-class recall |
| [Softmax loss](dr-data-pipeline-small-cnn-cb-loss-softmax%20(4).ipynb) | 71.58% | 82.19% | Highest ±1-grade accuracy, but lowest strict accuracy |

The 1,000-patient experimental subset achieved consistent strict test accuracy around 72%, while ordinal accuracy reached approximately 81–82%. Performance is strongest for No_DR but remains limited for Mild, Severe, and Proliferative_DR due to class imbalance.

Additional work includes a [3,000-patient pipeline example](dr-data-pipeline-3000-patients-example%20(2).ipynb) that demonstrates scaling and documents the patient split, quality checks, cache generation, and verification process.

Strengths:
- Established a data quality pipeline easily configurable for proper review with the team and domain experts
- Across 1000 patient runs, a small CNN is able to achieve close to 70% model accuracy
- Identified major class imbalance issues, utilizing a Class Balanced Loss function to control the tradeoff between
expected samples between the 5 classes of DR.

Areas of Improvement / Next Steps:
- Controlled experimentation (seeds, cross validation, bump the number of patients up)
- Switch to a ResNet or EfficientNet for the purposes of altering its parameters to understand increase or decrease 
effects on the embedding quality.
- Establish proper clinical workflow practices, consider disease severity groups for the ease and proper representation of incorporating dictionaries in the pipeline.