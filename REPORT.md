# Technical report

Point-supervised segmentation on LoveDA with partial focal cross-entropy.

---

## 1. Method

Full-mask segmentation requires labeling every pixel. Here I only use **K point labels per class** and train with a loss that ignores everything else.

Steps:
1. Took LoveDA Val split (real remote sensing data)
2. Sampled K random pixels per class from the full masks, set the rest to 255 (ignore)
3. Trained with partial focal CE — loss only fires on labeled pixels
4. Evaluated mIoU against the full masks

Loss:

`pfCE = sum(focal_CE(pred, GT) * mask_labeled) / sum(mask_labeled)`

---

## 2. Data and setup

- **Dataset:** LoveDA validation split, Urban + Rural scenes
- **Download:** [Zenodo](https://doi.org/10.5281/zenodo.5706578) ([Val.zip](https://zenodo.org/records/5706578/files/Val.zip?download=1))
- **Crops:** 256x256, cut from both Urban and Rural tiles
- **Classes (7):** background, building, road, water, barren, forest, agriculture
- **Point labels:** not separate files — same full masks, different K at load time
- **Models:** U-Net (scratch, base=32) and ResNet-18 U-Net (ImageNet pretrained)
- **Optimizer:** Adam, lr=1e-3, 8 epochs
- **Metric:** mean IoU on full val masks

Not trying to match published LoveDA numbers — subset and schedule are too small. Looking at trends.

---

## 3. Experiment A — label sparsity

Does adding more points per class help?

Hypothesis: more points → higher mIoU.

| K | val mIoU |
|---|---|
| 1 | 0.136 |
| 10 | 0.162 |
| 50 | 0.167 |
| 100 | 0.195 |
| 300 | 0.184 |
| 500 | 0.185 |
| full mask | 0.210 |

K=1 to K=100 is where the gains are. After that it plateaus — short training becomes the limiting factor.

---

## 4. Experiment B — transfer learning

Does ImageNet pretraining help when labels are sparse?

Hypothesis: pretrained ResNet-UNet > scratch UNet at K=10.

| Model | val mIoU |
|---|---|
| UNet scratch | 0.146 |
| ResNet + ImageNet | 0.162 |

Pretrained wins. Better initialization matters when you have few labeled pixels.

---

## 5. Qualitative check

Trained each setup once, predicted on 6 val crops (Urban/Rural mix).

| setup | whole-val mIoU | mean over 6 crops |
|---|---|---|
| K=1 | 0.136 | 0.099 |
| K=10 | 0.162 | 0.183 |
| K=500 | 0.185 | 0.189 |
| full masks | 0.258 | 0.208 |

Full masks are best. A single crop can score near zero while the model is fine on average — always use the val mean.

See: `figures/multi_sample_preds.png`, `figures/multi_sample_transfer.png`

---

## 6. Scope

- pfCE loss from the brief
- Real RS data (LoveDA), point label simulation
- Two experiments with results

---

## 7. Summary

- Point supervision works — pfCE gets close to full-mask performance
- Biggest gains: K=1 → K=100
- Pretraining helps at K=10
- Full masks remain the ceiling
- Report mean val mIoU, not single-image scores
