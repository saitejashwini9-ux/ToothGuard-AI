# ToothGuard-AI
ToothGuard is a research prototype for dental image analysis. The executed notebook combines a multi-label RGB dental-image classifier with partial-label learning, class-wise probability calibration, held-out evaluation, image-degradation robustness experiments, separate YOLO-based dental X-ray and tooth-localization workflows, longitudinal image-comparison utilities, and a Gradio dashboard.

This is not a clinically validated diagnostic system or medical device. Model outputs are research predictions only and must not be used to diagnose, rule out disease, or make treatment decisions.

**Repository structure**

ToothGuard-AI/

├── README.md

├── ToothGuard.ipynb

├── requirements.txt

├── .gitignore

└── reports/

    ├── model_results.md
    
    ├── robustness_results.csv
    
    ├── dataset_split_summary.csv
    
    ├── dataset_source_audit.csv
    
    └── figures/
    
        ├── toothguard_v6_training_curves.png
        
        ├── toothguard_v6_validation_f1.png
        
        ├── toothguard_v6_per_class_test_metrics.png
        
        ├── toothguard_v6_test_confusion_matrices.png
        
        ├── toothguard_v6_test_summary.png
        
        ├── toothguard_v6_dataset_class_distribution.png
        
        ├── rgb_robustness_curve.png
        
        └── dashboard_screenshot.png
        
ToothGuard.ipynb is the single notebook containing the code and executed outputs. Keep the executed .ipynb file from your Colab/Jupyter session. An exported HTML copy can be added as supplementary documentation, but it does not replace the notebook.

**Project workflow**
1. Dataset discovery, extraction, image validation, and annotation parsing.
2. Construction of verified multi-label RGB records.
3. Group-aware partitioning into training, validation, calibration, and test subsets.
4. EfficientNet-B0 RGB classification with masked binary cross-entropy.
5. Per-class Platt calibration and validation-based threshold selection.
6. Held-out test evaluation with per-class support, precision, recall, F1, and Brier score.
7. Robustness evaluation under brightness reduction, Gaussian blur, and Gaussian noise.
8. Separate YOLO-based X-ray detection and RGB tooth-localization workflows.
9. Image-quality and experimental longitudinal comparison utilities.
10. Gradio dashboard for research review.
    
**RGB classifier: executed held-out test results**
The executed notebook reports:
| Metric | Result |
|---|---:|
| Test loss | 0.1167 |
| Macro precision | 0.8509 |
| Macro recall | 0.9881 |
| Macro F1 | 0.9078 |
| Micro F1 | 0.9394 |
| Label-wise accuracy on known labels | 0.9330 |

Label-wise accuracy on known labels	0.9330
These metrics are for the supported classes and known labels under the notebook's masked evaluation procedure. Exact-match accuracy was unavailable because the test set did not consist of fully labelled images.

Per-class results
| Condition | Precision | Recall | F1 | Positive support | Known test examples |
|---|---:|---:|---:|---:|---:|
| Caries | 0.9355 | 0.9886 | 0.9613 | 88 | 140 |
| Dental Crack | 0.7248 | 0.9908 | 0.8372 | 109 | 378 |
| Gingivitis | 0.8051 | 1.0000 | 0.8920 | 157 | 324 |
| Healthy | 0.5676 | 0.9545 | 0.7119 | 22 | 63 |
| Mouth Ulcer | 0.9967 | 0.9935 | 0.9951 | 307 | 426 |
| Periodontitis | 0.9474 | 1.0000 | 0.9730 | 18 | 63 |
| Tooth Discoloration | 0.9791 | 0.9894 | 0.9842 | 189 | 307 |

Calculus and Hypodontia were not trainable/evaluable in this run: the notebook found zero verified negative training examples for each. Their metrics are therefore unavailable, not zero. More verified positive and negative annotations are required before those classes can be meaningfully trained and evaluated.

**Training and data partitioning**
The notebook partitioned 13,248 images as follows:
| Partition | Images |
|---|---:|
| Training | 9,273 |
| Validation | 1,325 |
| Calibration | 1,325 |
| Test | 1,325 |

Important split limitation: the executed audit found no verified patient-ID column, no filename-derived shared case groups, and 13,248 images without a shared identifier. Each image was therefore treated as its own group for partitioning. This prevents duplicate group IDs from crossing partitions only when such IDs exist; it does not establish patient-level independence. Do not describe this run as a verified patient-level split. A future evaluation should use stable, de-identified patient IDs and keep all images from each patient in one partition.

The best training checkpoint was selected at epoch 5 with validation macro-F1 of 0.8863.

**Robustness experiment**

The executed notebook evaluated the same held-out RGB test images under synthetic image corruptions. Macro-F1 values below are for the supported classes.

| Condition | Severity 0 (clean) | Severity 1 | Severity 2 | Severity 3 |
|---|---:|---:|---:|---:|
| Brightness reduction | 0.9078 | 0.9004 | 0.8940 | 0.8454 |
| Gaussian blur | 0.9078 | 0.9056 | 0.8856 | 0.8334 |
| Gaussian noise | 0.9078 | 0.8946 | 0.8915 | 0.8730 |

These are synthetic robustness tests, not a substitute for evaluation on images collected under different real-world devices, clinics, lighting, or acquisition protocols. The robustness curve should be added under reports/figures/.

**Ablations and detector evaluation status**
- Optional classifier training ablations were disabled in the executed notebook (RUN_TRAINING_ABLATIONS = False). Do not claim that the ResNet-18, unweighted-loss, or naive unmasked-loss comparisons were completed.
- The notebook contains a helper for evaluating YOLO detectors on a labelled test split. A test-split evaluation result was not reported by that helper in this run. Do not present a training/validation metric as held-out test performance.
- The X-ray and tooth-localization workflows are separate from the RGB multi-label classifier. Report their test metrics only after evaluating a labelled, independent test split.
  
**Dataset sources and permissions**
Complete reports/dataset_source_audit.csv with the exact dataset names, URLs/DOIs, versions, licenses, annotation formats, and image counts used in your run. Do not guess dataset provenance.

Do not upload raw dental images, patient records, identifiable metadata, private annotations, Google Drive contents, API keys, or model checkpoints unless you have permission to redistribute them. Check the licenses of each dataset and pretrained model before sharing.

**Running the notebook**
1. Open ToothGuard.ipynb in Google Colab.
2. Select a CUDA-enabled GPU runtime.
3. Configure Google Drive and the dataset archive folder paths used by the notebook.
4. Install packages listed in requirements.txt. Install PyTorch/torchvision versions compatible with the active Colab CUDA runtime.
5. Run the notebook cells in order and inspect data, label-support, and split-audit warnings.
6. To reproduce the reported metrics, use the same data version, preprocessing, split manifest, model checkpoint, calibration parameters, and thresholds.
   
**Limitations and future work**
- Patient-level split integrity remains unverified in this run.
- Calculus and Hypodontia lack sufficient verified negative training support.
- Healthy and Dental Crack have comparatively lower F1 than the strongest supported classes.
- Synthetic corruption tests do not establish robustness to all real-world domain shifts.
- Optional architecture/loss ablations were not run.
- External clinical validation and qualified dental review have not been performed.
- Future work should use verified patient-level identifiers, broaden balanced annotations, run controlled ablations, evaluate external datasets, and test labelled held-out X-ray/localization datasets.

**Author**
- Sai Tejashwini Gorre, University of Alabama at Birmingham
