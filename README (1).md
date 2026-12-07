# Imaging biomarkers of glioblastoma treatment response

Three linked studies on a question I keep coming back to: **when we use MRI to judge whether a glioblastoma is responding to treatment, how much of what we measure is biology, and how much is noise, leakage or choice of software?**

Glioblastoma is the most common malignant brain tumour in adults, and most treatments struggle to get past the blood-brain barrier. Focused ultrasound with microbubbles can open the barrier temporarily and locally ([Hynynen et al., 2001](https://doi.org/10.1148/radiol.2202001804); [Carpentier et al., 2016](https://doi.org/10.1126/scitranslmed.aaf6086)). In a mouse glioma model, [Wei et al. (2021)](https://doi.org/10.1016/j.ijrobp.2020.12.019) showed that opening the barrier before giving etoposide raised drug levels in the tumour about eightfold, slowed growth and extended survival. In studies like that, response is read from MRI, usually as a single tumour volume drawn by hand on each scan.

That made me curious about the imaging side of the problem. If treatment response is going to be predicted from radiomics and deep learning, in mice and then in patients, the pipeline has to hold up when cohorts are small, outlines vary between people and software, and the treatment itself changes how the tumour looks on contrast MRI. These notebooks are my attempt to test each of those weak points on public data.

## The three studies

| # | Study | Data | Main finding |
|---|---|---|---|
| 1 | [Benchmark leakage audit](glioblastoma-imaging-response/01_benchmark_leakage_audit/) | Kaggle Brain Tumor MRI Dataset (7,200 2D slices) | 44.6% of the official test images have a near-duplicate in training. Removing them lowers fine-tuned accuracy from 94.3% to 90.5% and glioma recall from 82.8% to 78.7%. |
| 2 | [Pre-operative radiomics and survival](glioblastoma-imaging-response/02_brats2020_radiomics_survival/) | BraTS 2020, 235 patients, 3D multi-sequence MRI | Imaging adds modestly to age (C-index 0.624 to 0.634). An apparent gain from deep CNN features disappeared under nested cross-validation. Six outline-robust features give a 7-variable model that matches the full model and transfers to automatic segmentation. |
| 3 | [Longitudinal delta-radiomics](glioblastoma-imaging-response/03_lumiere_delta_radiomics/) | LUMIERE, 65 patients with post-op and follow-up MRI | Change between scans predicts survival beyond age and MGMT (C 0.572 to 0.622, permutation p = 0.039, replicated with a second segmentation tool). Enhancing-tumour volume barely agrees between tools (ICC 0.10). |

### How they connect

**Study 1** started as a sanity check. A popular 2D benchmark turned out to have nearly half its test set already in training, and the leakage hid the weakest class, glioma. The lesson I took forward was to work with patient-level 3D data and to keep asking where an optimistic number could be coming from.

**Study 2** builds a survival model from pre-operative BraTS scans, then stress-tests it:
- **Small cohorts.** Subsampling to 20 to 160 patients shows that at n = 20 a model with no real signal still reports C ≥ 0.60 in 13 to 17% of runs. Results only become usable from about 40 patients, and then with a few biologically chosen features.
- **Annotator variation.** Eroding and dilating the tumour outlines shows which features are robust (6 of 29 with ICC ≥ 0.90). A model built on them ranks individual patients far more stably (ρ ≥ 0.99 vs 0.92 to 0.97).
- **Honest model selection.** Deep features from a ResNet-50 seemed to help (C 0.596 vs 0.585). With nested cross-validation they did not (0.568 vs 0.578). The earlier gain was selection optimism.
- **Clinical evaluation.** A pre-specified 7-feature model was checked for calibration, decision-curve net benefit and risk-group separation (median survival 464, 346 and 238 days by tertile).
- **Automatic segmentation.** The same model applied to masks from a pretrained 3D SegResNet keeps its performance (C 0.635), because the robust features agree between expert and network outlines (median ICC 0.94).

**Study 3** moves from one scan to two. Response is about change, so I used the LUMIERE longitudinal cohort to ask whether the change between the post-operative scan and the first follow-up predicts survival. It does, and the result replicates with two independent segmentation tools. The same analysis showed that enhancing-tumour volume, the backbone of RANO response criteria, is the least reproducible measurement between tools. For focused-ultrasound treatment this matters directly: barrier opening is confirmed on MRI by new gadolinium enhancement, so after sonication enhancement reflects barrier leakiness as well as tumour. Volume-based and multi-feature readouts look like a safer basis for measuring response.

## Selected figures

**Study 1.** Test images (top) and their closest training images (bottom). The glioma pair is a neighbouring slice, not a copy, which points to patient-level leakage that hashing cannot catch.

![Duplicate pairs](glioblastoma-imaging-response/01_benchmark_leakage_audit/figures/duplicate_pairs.png)

**Study 2.** Nested cross-validation: the C-index for every setting (left), the settings the inner loop picked (centre), and the optimistic vs honest estimate (right).

![Nested CV](glioblastoma-imaging-response/02_brats2020_radiomics_survival/figures/nested_cv.png)

**Study 2.** What a small imaging study can and cannot detect.

![Small cohort simulation](glioblastoma-imaging-response/02_brats2020_radiomics_survival/figures/small_cohort_simulation.png)

**Study 2.** Locked 7-feature model: calibration, decision curve and risk tertiles.

![Clinical evaluation](glioblastoma-imaging-response/02_brats2020_radiomics_survival/figures/final_model_clinical.png)

**Study 3.** Imaging change vs expert RANO, survival by early change in enhancing volume, and the added value of change across two segmentation tools.

![LUMIERE delta radiomics](glioblastoma-imaging-response/03_lumiere_delta_radiomics/figures/lumiere_delta_radiomics.png)

## Limitations

I have tried to be clear about what these analyses do not show.

- **No external validation.** Every estimate comes from cross-validation inside one dataset. BraTS pools scans from many centres, but a separate cohort is still the real test.
- **No censoring.** Both survival analyses treat every survival time as a death (BraTS provides no event indicator). With glioblastoma's short survival this is a reasonable approximation, but it is not exact.
- **Simple features.** The BraTS features are hand-coded (2D texture on one slice, 32 grey levels) rather than an IBSI-compliant 3D extraction ([Zwanenburg et al., 2020](https://doi.org/10.1148/radiol.2020191145)). That choice kept every feature interpretable, but it will not match PyRadiomics values exactly.
- **Optimistic segmentation.** The MONAI SegResNet was trained on BraTS data and has very likely seen some of the same patients, so its Dice scores are an upper bound.
- **Small longitudinal cohort.** LUMIERE gives 65 usable patients, fold-to-fold spread is wide, and 14 follow-ups fall inside the three-month pseudoprogression window.
- **Clinical data only.** None of this is preclinical imaging or focused-ultrasound data. The link to barrier-opening studies is the methodological question, not a result.

## Running the notebooks

Each notebook was run top to bottom on Google Colab and is saved with its outputs, so the results can be read without re-running anything.

| Notebook | Runtime | Approx. time | Data access |
|---|---|---|---|
| Study 1 | GPU | 15 min | Kaggle account (`kagglehub`) |
| Study 2, Parts A to G | CPU is fine | 45 to 60 min | Kaggle account |
| Study 2, Part H | GPU | 20 min | Kaggle + Hugging Face (public model) |
| Study 3 | CPU | 5 min | none, public figshare API |

```bash
pip install -r requirements.txt
```

The datasets are not redistributed here. Please follow each dataset's own terms and cite the original papers if you use them.

## Data sources

- **Brain Tumor MRI Dataset**, M. Nickparvar, Kaggle: <https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset>. A compilation that includes the figshare set of [Cheng et al. (2015)](https://doi.org/10.1371/journal.pone.0140381).
- **BraTS 2020** training data: <https://www.med.upenn.edu/cbica/brats2020/data.html>. Kaggle mirror used here: <https://www.kaggle.com/datasets/awsaf49/brats20-dataset-training-validation>.
- **LUMIERE**: <https://figshare.com/collections/The_LUMIERE_Dataset_Longitudinal_Glioblastoma_MRI_with_Expert_RANO_Evaluation/5904905>.
- **MONAI BraTS segmentation bundle**: <https://huggingface.co/MONAI/brats_mri_segmentation>.

## References

**Datasets and tools**
1. Menze BH, Jakab A, Bauer S, et al. The Multimodal Brain Tumor Image Segmentation Benchmark (BRATS). *IEEE Trans Med Imaging*. 2015;34(10):1993-2024. <https://doi.org/10.1109/TMI.2014.2377694>
2. Bakas S, Akbari H, Sotiras A, et al. Advancing The Cancer Genome Atlas glioma MRI collections with expert segmentation labels and radiomic features. *Sci Data*. 2017;4:170117. <https://doi.org/10.1038/sdata.2017.117>
3. Bakas S, Reyes M, Jakab A, et al. Identifying the best machine learning algorithms for brain tumor segmentation, progression assessment, and overall survival prediction in the BRATS challenge. *arXiv*. 2018:1811.02629. <https://arxiv.org/abs/1811.02629>
4. Suter Y, Knecht U, Valenzuela W, et al. The LUMIERE dataset: Longitudinal Glioblastoma MRI with expert RANO evaluation. *Sci Data*. 2022;9:768. <https://doi.org/10.1038/s41597-022-01881-7>
5. Cheng J, Huang W, Cao S, et al. Enhanced performance of brain tumor classification via tumor region augmentation and partition. *PLoS One*. 2015;10(10):e0140381. <https://doi.org/10.1371/journal.pone.0140381>
6. van Griethuysen JJM, Fedorov A, Parmar C, et al. Computational radiomics system to decode the radiographic phenotype. *Cancer Res*. 2017;77(21):e104-e107. <https://doi.org/10.1158/0008-5472.CAN-17-0339>
7. Myronenko A. 3D MRI brain tumor segmentation using autoencoder regularization. *BrainLes 2018, LNCS 11384*. 2019:311-320. <https://doi.org/10.1007/978-3-030-11726-9_28>
8. Cardoso MJ, Li W, Brown R, et al. MONAI: An open-source framework for deep learning in healthcare. *arXiv*. 2022:2211.02701. <https://arxiv.org/abs/2211.02701>
9. Kickingereder P, Isensee F, Tursunova I, et al. Automated quantitative tumour response assessment of MRI in neuro-oncology with artificial neural networks. *Lancet Oncol*. 2019;20(5):728-740. <https://doi.org/10.1016/S1470-2045(19)30098-1>

**Focused ultrasound and response assessment**

10. Hynynen K, McDannold N, Vykhodtseva N, Jolesz FA. Noninvasive MR imaging-guided focal opening of the blood-brain barrier in rabbits. *Radiology*. 2001;220(3):640-646. <https://doi.org/10.1148/radiol.2202001804>
11. Carpentier A, Canney M, Vignot A, et al. Clinical trial of blood-brain barrier disruption by pulsed ultrasound. *Sci Transl Med*. 2016;8(343):343re2. <https://doi.org/10.1126/scitranslmed.aaf6086>
12. Wei HJ, Upadhyayula PS, Pouliopoulos AN, et al. Focused ultrasound-mediated blood-brain barrier opening increases delivery and efficacy of etoposide for glioblastoma treatment. *Int J Radiat Oncol Biol Phys*. 2021;110(2):539-550. <https://doi.org/10.1016/j.ijrobp.2020.12.019>
13. Wen PY, Macdonald DR, Reardon DA, et al. Updated response assessment criteria for high-grade gliomas: Response Assessment in Neuro-Oncology Working Group. *J Clin Oncol*. 2010;28(11):1963-1972. <https://doi.org/10.1200/JCO.2009.26.3541>

**Methods**

14. Zwanenburg A, Vallières M, Abdalah MA, et al. The Image Biomarker Standardization Initiative: standardized quantitative radiomics for high-throughput image-based phenotyping. *Radiology*. 2020;295(2):328-338. <https://doi.org/10.1148/radiol.2020191145>
15. Koo TK, Li MY. A guideline of selecting and reporting intraclass correlation coefficients for reliability research. *J Chiropr Med*. 2016;15(2):155-163. <https://doi.org/10.1016/j.jcm.2016.02.012>
16. Varma S, Simon R. Bias in error estimation when using cross-validation for model selection. *BMC Bioinformatics*. 2006;7:91. <https://doi.org/10.1186/1471-2105-7-91>
17. Varoquaux G. Cross-validation failure: small sample sizes lead to large error bars. *NeuroImage*. 2018;180:68-77. <https://doi.org/10.1016/j.neuroimage.2017.06.061>
18. Collins GS, Reitsma JB, Altman DG, Moons KGM. Transparent reporting of a multivariable prediction model for individual prognosis or diagnosis (TRIPOD): the TRIPOD statement. *BMJ*. 2015;350:g7594. <https://doi.org/10.1136/bmj.g7594>
19. Vickers AJ, Elkin EB. Decision curve analysis: a novel method for evaluating prediction models. *Med Decis Making*. 2006;26(6):565-574. <https://doi.org/10.1177/0272989X06295361>
20. Davidson-Pilon C. lifelines: survival analysis in Python. *J Open Source Softw*. 2019;4(40):1317. <https://doi.org/10.21105/joss.01317>
