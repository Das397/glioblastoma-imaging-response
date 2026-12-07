# Study 3: Early change on follow-up MRI and survival in glioblastoma (LUMIERE)

**Notebook:** [`03_lumiere_delta_radiomics.ipynb`](03_lumiere_delta_radiomics.ipynb)

## Why I did this

Response to treatment is a question about change: did the tumour shrink, hold steady or grow? Study 2 used a single pre-operative scan. Here I wanted to know whether the **change** between two scans tells us more about a patient's future than either scan alone, and whether that answer depends on which software drew the tumour.

There was a second reason. In clinical practice, response is judged mostly from contrast-enhancing tumour ([RANO criteria, Wen et al., 2010](https://doi.org/10.1200/JCO.2009.26.3541)). Contrast enhancement is a sign that the blood-brain barrier is leaky. Treatments that open the barrier on purpose, such as focused ultrasound with microbubbles ([Hynynen et al., 2001](https://doi.org/10.1148/radiol.2202001804); [Wei et al., 2021](https://doi.org/10.1016/j.ijrobp.2020.12.019)), change enhancement directly. I wanted to know how reliable enhancement-based measurements are to begin with.

## Data

The [LUMIERE dataset](https://figshare.com/collections/The_LUMIERE_Dataset_Longitudinal_Glioblastoma_MRI_with_Expert_RANO_Evaluation/5904905) ([Suter et al., 2022](https://doi.org/10.1038/s41597-022-01881-7)) follows 91 glioblastoma patients with repeated MRI from surgery onwards. Each follow-up has an expert RANO rating, and the release includes age, MGMT methylation status and overall survival. The authors also provide PyRadiomics features ([van Griethuysen et al., 2017](https://doi.org/10.1158/0008-5472.CAN-17-0339)) computed from two automatic segmentation tools:

- **DeepBraTumIA**: necrosis, contrast-enhancing tumour, oedema
- **HD-GLIO** ([Kickingereder et al., 2019](https://doi.org/10.1016/S1470-2045(19)30098-1)): contrast-enhancing and non-enhancing tumour

Only the CSV files (about 35 MB) are used. They are downloaded through the public figshare API, so no account is needed.

## What I did

1. **Interpretable features.** Instead of all 107 PyRadiomics features per region, I kept a few quantities a radiologist would recognise: log volumes (enhancing, necrotic, total), enhancing fraction, and the T1-contrast signal of enhancing tumour relative to oedema on the same scan.
2. **Landmark design.** For each patient, baseline is the last post-operative scan and follow-up is the first later scan with a RANO rating. Change (delta) is follow-up minus baseline. Survival is counted **from the follow-up date**, so the model only uses information available at that point.
3. **Imaging change vs expert response.** AUC and Mann-Whitney tests of each delta against the expert's call of progressive disease.
4. **Survival models.** Penalised Cox models with 5-fold CV repeated 10 times, imputation and scaling fitted inside each fold. Four nested models: clinical (age + MGMT), + baseline features, + change features, + both. A permutation test shuffles only the change features to test whether their contribution beats chance.
5. **Replication across tools.** The full analysis repeated with HD-GLIO segmentations, plus agreement between the two tools (ICC per scan, Spearman for change).

## Results

**Cohort:** 65 patients (66 with HD-GLIO); median 14 weeks between scans; follow-up RANO 32 stable, 32 progressive, 1 complete response; 14 follow-ups within the three-month pseudoprogression window; median survival from the landmark 46 weeks.

### Survival from the follow-up scan (C-index, 5×10 CV)

| Model | DeepBraTumIA (n = 65) | HD-GLIO (n = 66) |
|---|---|---|
| Clinical (age + MGMT) | 0.572 ± 0.095 | 0.553 ± 0.099 |
| + baseline scan | 0.544 ± 0.103 | 0.529 ± 0.104 |
| **+ change between scans** | **0.622 ± 0.087** (+0.050) | **0.613 ± 0.103** (+0.060) |
| + baseline + change | 0.620 ± 0.098 | 0.628 ± 0.105 |

Change beat the clinical model in 76% of folds (DeepBraTumIA), and the permutation test gave **p = 0.039**. The baseline scan on its own added nothing. The same pattern held with HD-GLIO, which I find more convincing than the p-value alone.

### Which changes track the expert's call of progression?

| Change in | AUC for RANO progression | p |
|---|---|---|
| **Total lesion volume** | **0.759** | 3.3 × 10⁻⁴ |
| Enhancing volume | 0.648 | 0.041 |
| Necrotic volume | 0.564 | 0.38 |
| Enhancing fraction | 0.517 | 0.82 |
| T1c enhancing / oedema ratio | 0.539 | 0.60 |

### Do the tools agree?

| Measurement | Agreement between DeepBraTumIA and HD-GLIO |
|---|---|
| Total volume, per scan | ICC 0.78 |
| Change in total volume | ρ = 0.91 |
| **Enhancing volume, per scan** | **ICC 0.10** |
| **Change in enhancing volume** | **ρ = 0.21** |

![LUMIERE delta radiomics](figures/lumiere_delta_radiomics.png)

*Left: change in enhancing volume by expert RANO call. Centre: splitting patients only by whether enhancing volume grew does not separate survival (log-rank p = 0.28). Right: change adds beyond clinical and baseline features with both tools.*

## What I take from it

1. **Change carries information that a single scan does not.** The baseline scan added nothing to age and MGMT; the change to the first follow-up did, and the result replicated across two segmentation tools.
2. **Total lesion volume is the more trustworthy readout.** It tracks expert RANO calls best and agrees between tools. Enhancing volume, the basis of most response criteria, is the least reproducible measurement here (ICC 0.10).
3. **This matters most when the treatment changes the barrier.** Focused-ultrasound barrier opening is confirmed on MRI by new gadolinium enhancement. After sonication, any enhancement-based response measure mixes tumour change with barrier change. Volume-based and multi-feature readouts, checked across segmentation tools, look like a safer basis for measuring response in that setting.

## Limitations

- **Small cohort.** n = 65 gives wide fold-to-fold spread (SD ≈ 0.09). The direction is consistent; the effect size is imprecise.
- **No censoring modelled.** Every survival time is treated as a death.
- **Pseudoprogression.** 14 of 65 follow-ups fall within three months of chemoradiotherapy, when treatment-related enhancement can mimic progression.
- **Precomputed features.** I relied on the dataset's PyRadiomics outputs and did not re-segment the images, so I could not check segmentation quality directly.
- **One landmark.** Only the first rated follow-up was used. A model that uses the full trajectory could do better but needs more patients.

## Running it

CPU only, about 5 minutes. All data come from the public figshare API.

## References

- Suter Y, Knecht U, Valenzuela W, et al. The LUMIERE dataset: Longitudinal Glioblastoma MRI with expert RANO evaluation. *Sci Data*. 2022;9:768. <https://doi.org/10.1038/s41597-022-01881-7>
- LUMIERE data collection (figshare): <https://figshare.com/collections/The_LUMIERE_Dataset_Longitudinal_Glioblastoma_MRI_with_Expert_RANO_Evaluation/5904905>
- Wen PY, Macdonald DR, Reardon DA, et al. Updated response assessment criteria for high-grade gliomas: Response Assessment in Neuro-Oncology Working Group. *J Clin Oncol*. 2010;28(11):1963-1972. <https://doi.org/10.1200/JCO.2009.26.3541>
- Kickingereder P, Isensee F, Tursunova I, et al. Automated quantitative tumour response assessment of MRI in neuro-oncology with artificial neural networks. *Lancet Oncol*. 2019;20(5):728-740. <https://doi.org/10.1016/S1470-2045(19)30098-1>
- van Griethuysen JJM, et al. Computational radiomics system to decode the radiographic phenotype. *Cancer Res*. 2017;77(21):e104-e107. <https://doi.org/10.1158/0008-5472.CAN-17-0339>
- Hynynen K, McDannold N, Vykhodtseva N, Jolesz FA. Noninvasive MR imaging-guided focal opening of the blood-brain barrier in rabbits. *Radiology*. 2001;220(3):640-646. <https://doi.org/10.1148/radiol.2202001804>
- Wei HJ, Upadhyayula PS, Pouliopoulos AN, et al. Focused ultrasound-mediated blood-brain barrier opening increases delivery and efficacy of etoposide for glioblastoma treatment. *Int J Radiat Oncol Biol Phys*. 2021;110(2):539-550. <https://doi.org/10.1016/j.ijrobp.2020.12.019>
- Koo TK, Li MY. A guideline of selecting and reporting intraclass correlation coefficients for reliability research. *J Chiropr Med*. 2016;15(2):155-163. <https://doi.org/10.1016/j.jcm.2016.02.012>
