# LightFireNet

A 6,121-parameter convolutional network for binary fire detection, and an
investigation into why the lightweight-CNN literature's headline metric —
trainable parameter count — turns out to be a weak predictor of real-world
detection performance.

## Headline result

LightFireNet is smaller than every published model in the FireNet lineage,
including FireNet-Lite (7,693 parameters) and the original FireNet
(646,818 parameters) — roughly **106× fewer parameters**.

| Model | Trainable Parameters | Accuracy | Precision | Recall | Evaluation Set |
|---|---:|---:|---:|---:|---|
| **LightFireNet (this work)** | **6,121** | 90.10% | 87.13% | 36.56% | Combined test set (this work) |
| FireNet-Lite | 7,693 | 93.00% | 91.21% | 96.57% | Combined FireNet + Kaggle |
| FireNet-Micro | 171,234 | 96.78% | 97.80% | 97.47% | FireNet dataset |
| FireNet-v2 | 318,460 | 94.95% | 99.28% | 93.25% | FireNet dataset |
| FireNet | 646,818 | 93.91% | 97.00% | 94.00% | FireNet dataset |

On parameter count alone, LightFireNet wins outright. On accuracy, precision
and recall it does not exceed the reference models — and that gap, and what
actually drives it, is the subject of this repository.

## What this repository argues

Trainable-parameter count is the metric the field competes on, but a
controlled sweep across independently trained architectures shows it is a
weak lever once a low capacity threshold is cleared. Three variables matter
far more and are comparatively under-reported:

1. **The decision threshold.** On the same trained weights, sweeping the
   threshold from 0.05 to 0.90 moves recall across a 53-point range
   (79.19% → 25.87%) while accuracy shifts by only 1.4 points. Every
   single-number benchmark in the literature reports one point on this
   curve without disclosing where on it they stand.
2. **The evaluation distribution.** This project's test set carries roughly
   20× the hard negatives (fireworks, sunsets, warm-toned scenes) of the
   standard FireNet benchmark. Precision degrades structurally as fire-like
   negatives multiply, independent of model quality — the reference
   literature documents the same effect in passing (FireNet-Micro's
   precision falls 8 points on harder negatives) without treating it as a
   central variable.
3. **Measurement integrity.** An early version of this analysis had a
   class-ordering fault that caused reported precision and recall to
   describe the *negative* (No-Fire) class rather than Fire — inflated
   figures (accuracy 92.3%, recall 97.8%) that passed a casual read.
   Correcting it moved recall to its real value: 36.56%.

Full reasoning, the confusion matrix, the threshold sweep, and the
capacity-insensitivity experiment (four independently trained architectures
spanning 6,121–38,881 parameters, converging to accuracies within a 2.8-point
band) are in [`LightFireNet.ipynb`](./LightFireNet.ipynb).

## Repository contents

- `LightFireNet.ipynb` — full notebook: data pipeline, architecture,
  training log, evaluation, threshold sweep, and discussion.
- `requirements.txt` — Python dependencies.
- `CHANGELOG.md` — corrections made to this analysis and why (class-mapping
  fix, capacity-claim correction, training-log provenance).

## Reproducing this

The notebook is written for Google Colab and expects:

- A Google Drive folder containing the combined dataset
  (`Merged_Dataset/{train,test}/{fire,no_fire}/`), built from the
  [FireNet dataset](https://arxiv.org/abs/1905.11922) (Jadon et al., 2019)
  merged with a 50%-sampled subset of the
  [Kaggle Fire and Smoke Detection dataset](https://www.kaggle.com/datasets/ata999/fire-and-smoke)
  (Ata, 2023), seed 42.
- A saved model checkpoint, or re-run `model.fit()` (~70 minutes on a T4 GPU).

Outputs are cleared in this version — run top-to-bottom to regenerate them.
Local dataset paths in earlier development cells are illustrative of the
original data-preparation pipeline and are not required to run the
evaluation once `Merged_Dataset` exists on Drive.

## Background

Originally a group coursework project for CO7062 (AI for Modern Use-Cases),
University of Chester. This repository contains the individual analysis,
corrections, and evaluation methodology developed on top of the shared
architecture and dataset.

## References

- Jadon, A., Omama, M., Varshney, A., Ansari, M. S., & Sharma, R. (2019). FireNet: A specialized lightweight fire & smoke detection model for real-time IoT applications. [arXiv:1905.11922](https://arxiv.org/abs/1905.11922)
- Shees, A., Ansari, M. S., Varshney, A., Asghar, M. N., & Kanwal, N. (2023). FireNet-v2. *Procedia Computer Science*, 218, 2233-2242.
- Marakkaparambil, S. I., Rameshkumar, R., Dinesh, M. P., Aslam, A., & Ansari, M. S. (2023). FireNet-Micro. *UKCI 2023*.
- Ali, G., Ahmed, M., Yasir, M. S., Kanwal, N., & Ansari, M. S. (2025). FireNet-Lite. *Procedia Computer Science*.
- Howard, A. G. et al. (2017). MobileNets. [arXiv:1704.04861](https://arxiv.org/abs/1704.04861)
- Ata. (2023). Fire and smoke dataset [Dataset]. Kaggle.

## License

MIT — see [LICENSE](./LICENSE).
