# Study 2: Radiomics, deep features and survival in glioblastoma (BraTS 2020)

**Notebook:** [`02_brats2020_radiomics_survival.ipynb`](02_brats2020_radiomics_survival.ipynb)

## Why I did this

Many papers report that radiomic features from MRI predict survival in glioblastoma, and fewer of those signatures hold up in later cohorts. I wanted to build such a model myself and then attack it from every side I could think of: is the signal more than age? Do deep features really help? How small can a study be? What if someone else drew the tumour, or a network did? These questions matter even more for preclinical treatment studies, where cohorts are small and every scan is usually outlined by hand.

## Data

[BraTS 2020](https://www.med.upenn.edu/cbica/brats2020/data.html) training set ([Menze et al., 2015](https://doi.org/10.1109/TMI.2014.2377694); [Bakas et al., 2017](https://doi.org/10.1038/sdata.2017.117); [Bakas et al., 2018](https://arxiv.org/abs/1811.02629)), downloaded from the [Kaggle mirror](https://www.kaggle.com/datasets/awsaf49/brats20-dataset-training-validation). 235 patients have survival data, along with pre-operative T1, T1-contrast (T1c), T2 and FLAIR scans, expert segmentations of enhancing tumour, necrotic core and oedema, age, and extent of resection (118 gross total, 10 subtotal, 107 unknown).

## What I did, step by step

**A. Handcrafted features (29 per patient).** Tumour sub-region volumes and fractions, sphericity, first-order intensity statistics from z-scored T1c (tumour core) and FLAIR (whole tumour), and GLCM texture on the largest axial slice. I coded these by hand rather than using PyRadiomics so each one is easy to interpret.

**B. Survival models.** L2-penalised Cox models (penalty 0.5), 5-fold cross-validation repeated 5 times, scored with Harrell's C-index. Scaling is fitted inside each training fold. Kaplan-Meier curves use out-of-fold risk only.

**C. Deep features.** ImageNet ResNet-50 embeddings from the five largest tumour slices (T1c, FLAIR and T2 as RGB), reduced by PCA inside each fold and added to the Cox model. Checked with a permutation test and by correlating the components against the handcrafted features.

**D. Small-cohort simulation.** 480 runs: sub-cohorts of n = 20, 40, 80 and 160, 30 repeats each, 4 feature sets. For each run: the internal CV estimate a small lab would report, the external performance on the remaining patients, and a null run with shuffled survival to estimate false positives.

**E. Segmentation robustness.** Each expert mask was eroded and dilated by 1 and 2 voxels to simulate five annotators. Features were recomputed and agreement measured with ICC(2,1) ([Koo & Li, 2016](https://doi.org/10.1016/j.jcm.2016.02.012)).

**F. Nested cross-validation.** The number of deep components and the Cox penalty were tuned in an inner 3-fold loop and scored in an outer 5-fold loop (×3), to remove the optimism that comes from picking settings on the evaluation data ([Varma & Simon, 2006](https://doi.org/10.1186/1471-2105-7-91)).

**G. Locked clinical model.** Age plus the six ICC-stable features, fixed before evaluation (in the spirit of [TRIPOD](https://doi.org/10.1136/bmj.g7594)). Evaluated for one-year mortality with AUC, Brier score, calibration, decision curves ([Vickers & Elkin, 2006](https://doi.org/10.1177/0272989X06295361)) and risk tertiles, with bootstrap confidence intervals.

**H. Automatic segmentation.** A pretrained 3D SegResNet ([Myronenko, 2018](https://arxiv.org/abs/1810.11654)) from the [MONAI model zoo](https://huggingface.co/MONAI/brats_mri_segmentation) segmented all 235 patients. I compared its masks and features against the expert ones, applied the locked model trained on expert features to automatic ones, and tested whether the network's own uncertainty could flag bad cases.

## Results

### Prognostic performance (C-index, 5×5 CV)

| Model | C-index |
|---|---|
| Age only | 0.624 ± 0.037 |
| Age + extent of resection | 0.627 ± 0.038 |
| Radiomics only | 0.585 ± 0.034 |
| Age + radiomics | 0.634 ± 0.037 |
| Age + resection + radiomics | 0.637 ± 0.038 |

Imaging alone separates patients into groups with median survival 438 vs 311 days (log-rank p = 0.007). Necrosis-related features carry the most risk; sphericity is protective.

![KM comparison](figures/km_comparison.png)

### Deep features: an apparent gain that did not survive nested CV

| Evaluation | Radiomics + deep | Radiomics only |
|---|---|---|
| Fixed settings (10 PCs, penalty 0.5), 5×5 CV | 0.596 | 0.585 |
| **Nested CV** (settings tuned on training folds only) | **0.568 ± 0.037** | **0.578 ± 0.034** |

With honest tuning, deep features were better in only 5 of 15 outer folds. The best fixed setting scores 0.590, and the gap to the nested estimate (+0.022) is about the size of the whole apparent benefit. The inner loop chose 9 different settings in 15 folds, so there was no stable optimum. **My conclusion is that generic ImageNet features do not add to handcrafted radiomics on this cohort.**

![Nested CV](figures/nested_cv.png)

### How small can a study be?

| n | True (external) C, best set | SD of internal C | Null runs with C ≥ 0.60 |
|---|---|---|---|
| 20 | 0.52 to 0.54 | ≈ 0.12 | 13 to 17% |
| 40 | 0.57 (5 biology-led features) | 0.06 to 0.08 | 0 to 3% |
| 160 | 0.59 (radiomics + deep) | ≈ 0.02 | 0% |

At 20 subjects a study is close to a coin toss and a "positive" result is often a false one. From about 40, a handful of pre-specified, biologically motivated features works best; bigger feature sets only pay off with far more data. *(The plot legend says "31 radiomic features"; the true count is 29. It is a labelling slip only.)*

![Small cohort simulation](figures/small_cohort_simulation.png)

### Robustness to outline variation

- ICC: 6 excellent, 16 good, 6 moderate, 1 poor (FLAIR 10th percentile, 0.30). Necrotic volume was the most robust (0.99).
- **Age + 6 stable features (C 0.636) matches age + all 29 (0.634).**
- Patient risk rankings under perturbed outlines: ρ ≥ 0.99 with the stable set vs 0.92 to 0.97 with all features.

![ICC robustness](figures/icc_robustness.png)

### Locked 7-feature model (out-of-fold, one-year mortality)

| Metric | Age only | Locked model | Difference [95% CI] |
|---|---|---|---|
| C-index | 0.624 | 0.636 | |
| AUC | 0.663 | 0.699 | +0.036 [-0.007, 0.081] |
| Brier score | 0.232 | 0.224 | -0.008 [-0.016, -0.002] |
| Calibration slope | 1.83 | 1.90 | ideal = 1 |

Risk tertiles: median survival 464, 346 and 238 days (log-rank p = 2.1 × 10⁻⁶). The decision curve beats both default strategies for thresholds from 0.27 to 0.79. The calibration slope above 1 means the penalised model's probabilities are too compressed towards the middle and would need recalibration.

![Clinical evaluation](figures/final_model_clinical.png)

### Automatic segmentation

| | Result |
|---|---|
| Dice vs expert (median) | whole tumour 0.91, core 0.92, enhancing 0.85 |
| Expert-vs-automatic ICC | stable-6 median **0.94**, other features 0.80 |
| Locked model, trained on expert, applied to automatic masks | C 0.635, one-year AUC 0.699 |
| Network uncertainty vs Dice | ρ = -0.75 (flagged cases: median Dice 0.73 vs 0.91) |
| C-index after removing the 10% most uncertain cases | 0.630 vs 0.629 (no change) |

The robust features chosen with synthetic perturbations in Part E also agree best with a real second "annotator", and the prognostic model transfers without loss. Uncertainty can catch bad segmentations, but with robust features those errors barely move a patient's predicted risk.

![Automatic pipeline](figures/automatic_pipeline.png)

## Limitations

- **Internal validation only.** All estimates are cross-validated within BraTS 2020; no external cohort was used.
- **No censoring information.** The BraTS survival file has no event indicator, so all survival times are treated as deaths.
- **Simplified features.** 2D texture on one slice and fixed 32-bin discretisation. This is not IBSI-compliant ([Zwanenburg et al., 2020](https://doi.org/10.1148/radiol.2020191145)), and the values will differ from PyRadiomics.
- **Perturbation is not a second reader.** Erosion and dilation mimic boundary disagreement but not disagreement about which region is enhancing or necrotic. Part H partly addresses this.
- **Optimistic Dice.** The MONAI model was trained on BraTS data and has very likely seen some of these patients.
- **Generic deep features.** ImageNet 2D embeddings were a deliberately simple baseline. A 3D network pretrained on medical images might do better, but it would need the same nested evaluation.

## Running it

Parts A to G run on a CPU Colab runtime (feature extraction about 10 min, the perturbation step about 25 min, nested CV about 5 min). Part H needs a GPU (about 20 min for 235 patients) and downloads the public MONAI bundle from Hugging Face. A Kaggle account is needed for the data.

## References

- Menze BH, et al. The Multimodal Brain Tumor Image Segmentation Benchmark (BRATS). *IEEE Trans Med Imaging*. 2015;34(10):1993-2024. <https://doi.org/10.1109/TMI.2014.2377694>
- Bakas S, et al. Advancing The Cancer Genome Atlas glioma MRI collections with expert segmentation labels and radiomic features. *Sci Data*. 2017;4:170117. <https://doi.org/10.1038/sdata.2017.117>
- Bakas S, et al. Identifying the best machine learning algorithms for brain tumor segmentation, progression assessment, and overall survival prediction in the BRATS challenge. *arXiv*. 2018:1811.02629. <https://arxiv.org/abs/1811.02629>
- Myronenko A. 3D MRI brain tumor segmentation using autoencoder regularization. *BrainLes 2018, LNCS 11384*. 2019:311-320. <https://doi.org/10.1007/978-3-030-11726-9_28>
- Cardoso MJ, et al. MONAI: An open-source framework for deep learning in healthcare. *arXiv*. 2022:2211.02701. <https://arxiv.org/abs/2211.02701>
- Koo TK, Li MY. A guideline of selecting and reporting intraclass correlation coefficients for reliability research. *J Chiropr Med*. 2016;15(2):155-163. <https://doi.org/10.1016/j.jcm.2016.02.012>
- Varma S, Simon R. Bias in error estimation when using cross-validation for model selection. *BMC Bioinformatics*. 2006;7:91. <https://doi.org/10.1186/1471-2105-7-91>
- Varoquaux G. Cross-validation failure: small sample sizes lead to large error bars. *NeuroImage*. 2018;180:68-77. <https://doi.org/10.1016/j.neuroimage.2017.06.061>
- Collins GS, et al. The TRIPOD statement. *BMJ*. 2015;350:g7594. <https://doi.org/10.1136/bmj.g7594>
- Vickers AJ, Elkin EB. Decision curve analysis: a novel method for evaluating prediction models. *Med Decis Making*. 2006;26(6):565-574. <https://doi.org/10.1177/0272989X06295361>
- Zwanenburg A, et al. The Image Biomarker Standardization Initiative. *Radiology*. 2020;295(2):328-338. <https://doi.org/10.1148/radiol.2020191145>
- Davidson-Pilon C. lifelines: survival analysis in Python. *J Open Source Softw*. 2019;4(40):1317. <https://doi.org/10.21105/joss.01317>
