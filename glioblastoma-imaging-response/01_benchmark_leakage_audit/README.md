# Study 1: Train/test leakage in a public brain-tumour MRI benchmark

**Notebook:** [`01_benchmark_leakage_audit.ipynb`](01_benchmark_leakage_audit.ipynb)

## Why I did this

Before building anything for glioblastoma I wanted to see how far the usual headline numbers in brain-tumour deep learning can be trusted. The [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) (glioma, meningioma, pituitary, no tumour; 5,600 training and 1,600 test slices) is one of the most used benchmarks, and models trained on it often report accuracy above 95%. It is a compilation of several earlier collections, including the figshare set of [Cheng et al. (2015)](https://doi.org/10.1371/journal.pone.0140381), and it has no patient identifiers. When several sources are merged like that, copies of the same image can end up on both sides of the split.

**Question:** how many test images are already in the training set, and how much does that inflate reported performance?

## What I did

1. **Baseline.** An ImageNet-pretrained ResNet-18 with a frozen backbone, trained for 5 epochs and scored on the official test split.
2. **Duplicate search.** Every image was reduced to a 64-bit perceptual hash (pHash). For each test image I found the training image with the smallest Hamming distance. Distance 0 is an exact copy; ≤ 5 counts as a near-duplicate.
3. **Re-scoring.** Accuracy, balanced accuracy and per-class recall on three versions of the test set: original, exact copies removed, near-duplicates removed.
4. **Fine-tuned network.** The same comparison with all layers trainable, since full fine-tuning is what most published models use and it can memorise more.

## Results

| Leakage | |
|---|---|
| Test images with a near-duplicate in training | **714 / 1,600 (44.6%)** |
| Exact copies (distance 0) | 370 |
| By class: no tumour / meningioma / pituitary / glioma | 353 / 173 / 102 / 86 (of 400 each) |

| Model | Test set | Images | Accuracy | Balanced acc. | Glioma recall |
|---|---|---|---|---|---|
| Frozen | Original | 1,600 | 84.4% | 84.4% | 69.0% |
| Frozen | Exact copies removed | 1,230 | 84.6% | 86.6% | 69.0% |
| Frozen | Near-duplicates removed | 886 | 81.5% | 85.6% | 64.3% |
| Fine-tuned | Original | 1,600 | 94.3% | 94.3% | 82.8% |
| Fine-tuned | Exact copies removed | 1,230 | 92.8% | 94.1% | 82.7% |
| Fine-tuned | Near-duplicates removed | 886 | **90.5%** | **93.0%** | **78.7%** |

![Duplicate pairs](figures/duplicate_pairs.png)

![Leakage by class](figures/leakage_by_class.png)

## What I take from it

- Nearly half the official test set is effectively seen during training. The fine-tuned model, which fits its training data more closely, loses about 4 points of accuracy once those images are removed.
- The leakage is concentrated in the easiest class (no tumour, 88% leaked) and is lowest for the hardest and most clinically important one (glioma). Headline accuracy therefore flatters the model where it is already strong and says least about where it is weak.
- The glioma "match" at distance 4 in the figure is **not** a copy but a neighbouring slice that looks like it comes from the same patient. Image hashing finds duplicated files; it cannot find the same patient appearing twice. True leakage is probably larger than measured here.

This is why Studies 2 and 3 use 3D datasets organised by patient (BraTS 2020 and LUMIERE) and evaluate everything with patient-level cross-validation.

## Limitations

- The ≤ 5 threshold is a judgement call. Exact copies alone (370) already show the problem.
- Removing near-duplicates also changes the class mix of the test set, which is why balanced accuracy is reported.
- Short training (5 epochs, one seed). The point is the gap between test sets, not the best achievable accuracy.

## Running it

Colab with a GPU, about 15 minutes. You need a Kaggle account for `kagglehub` to download the dataset.

## References

- Nickparvar M. Brain Tumor MRI Dataset. Kaggle. <https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset>
- Cheng J, Huang W, Cao S, et al. Enhanced performance of brain tumor classification via tumor region augmentation and partition. *PLoS One*. 2015;10(10):e0140381. <https://doi.org/10.1371/journal.pone.0140381>
- He K, Zhang X, Ren S, Sun J. Deep residual learning for image recognition. *CVPR*. 2016:770-778. <https://arxiv.org/abs/1512.03385>
- ImageHash (perceptual hashing library): <https://github.com/JohannesBuchner/imagehash>
