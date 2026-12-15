**ToothGuard — Executed Model Results**

**1. RGB multi-label classifier**

**Architecture:** EfficientNet-B0

**Task:** Multi-label RGB dental-image classification

**Training objective:** masked binary cross-entropy

**Calibration:** Platt calibration for supported classes

**Thresholds:** selected using validation data

**Best epoch:** 5

**Best validation macro-F1:** 0.8863


**Held-out test metrics**

| Metric | Value |
|---|---:|
| Test loss | 0.1167 |
| Macro precision | 0.8509 |
| Macro recall | 0.9881 |
| Macro F1 | 0.9078 |
| Micro F1 | 0.9394 |
| Label-wise accuracy on known labels | 0.9330 |
| Exact-match accuracy | Not available |

Label-wise accuracy on known labels	0.9330
Exact-match accuracy	Not available
Metrics are calculated under the notebook's known-label masking policy. They should not be interpreted as fully labelled multi-label exact-match accuracy.

**Per-class metrics**

| Class | Precision | Recall | F1 | Positive support | Known test examples | Brier score |
|---|---:|---:|---:|---:|---:|---:|
| Caries | 0.9355 | 0.9886 | 0.9613 | 88 | 140 | 0.0326 |
| Dental_Crack | 0.7248 | 0.9908 | 0.8372 | 109 | 378 | 0.0587 |
| Gingivitis | 0.8051 | 1.0000 | 0.8920 | 157 | 324 | 0.0469 |
| Healthy | 0.5676 | 0.9545 | 0.7119 | 22 | 63 | 0.1372 |
| Mouth_Ulcer | 0.9967 | 0.9935 | 0.9951 | 307 | 426 | 0.0050 |
| Periodontitis | 0.9474 | 1.0000 | 0.9730 | 18 | 63 | 0.0034 |
| Tooth_Discoloration | 0.9791 | 0.9894 | 0.9842 | 189 | 307 | 0.0169 |

Unsupported classes: Calculus and Hypodontia had zero verified negative training examples in this run, so the notebook marked them not trainable and reported no test metrics. This is a data-support limitation, not a zero score.

**2. Dataset partition and group provenance**

Partition	Image count
| Partition | Image count |
|---|---:|
| Train | 9,273 |
| Validation | 1,325 |
| Calibration | 1,325 |
| Test | 1,325 |
| **Total** | **13,248** |

Group provenance audit:
- Verified patient-ID column: not found.
- Images linked to verified patient IDs: 0.
- Images assigned filename-derived case groups: 0.
- Images without a shared identifier: 13,248.
Interpretation: images were split as singleton groups. This is not a verified patient-level split. A patient-independent evaluation requires stable de-identified patient IDs and patient-disjoint partitions.

**3. Robustness results**

Macro-F1 on supported classes, evaluated on the same test images:
| Corruption | Severity 0 | Severity 1 | Severity 2 | Severity 3 |
|---|---:|---:|---:|---:|
| Clean | 0.9078 | — | — | — |
| Brightness reduction | 0.9078 | 0.9004 | 0.8940 | 0.8454 |
| Gaussian blur | 0.9078 | 0.9056 | 0.8856 | 0.8334 |
| Gaussian noise | 0.9078 | 0.8946 | 0.8915 | 0.8730 |

The largest observed decrease at severity 3 was under Gaussian blur (macro-F1 0.8334) and brightness reduction (0.8454). These are synthetic corruption results and should be interpreted as controlled sensitivity tests only.

**4. Ablation status**

Classifier training ablations were not run in this execution because RUN_TRAINING_ABLATIONS = False. The following comparisons remain future work:
- ResNet-18 masked weighted baseline.
- EfficientNet-B0 masked unweighted loss.
- Naive unmasked-loss negative control.

**5. YOLO / X-ray / localization status**

The notebook contains separate YOLO workflows and a helper for labelled test-split evaluation. No held-out X-ray or tooth-localization test metrics are claimed in this results summary. Only report detector test metrics after evaluating a labelled independent test split.

**6. Limitations**

1. Patient-level separation is not established.
2. Calculus and Hypodontia are unsupported due to missing verified negative examples.
3. Healthy and Dental_Crack have lower F1 than the best-performing supported classes.
4. Robustness testing used synthetic corruptions.
5. Optional classifier ablations and external clinical validation remain incomplete.
