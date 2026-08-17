# KLA SwinIR — AI-Based Restoration of Degraded Semiconductor Inspection Images

## SEMICON India Hackathon 2026 — KLA Problem Statement

This project addresses restoration of degraded semiconductor inspection images affected by noise and reduced spatial resolution.

The proposed pipeline uses SwinIR to transform degraded 128x128 images into restored 256x256 images.

**Pipeline:**

Degraded NoisyLR Image -> SwinIR -> Denoised + Super-Resolved 256x256 Image

---

## 1. Problem Statement

Semiconductor inspection systems rely on high-quality microscopic images to identify fine structures, defects and manufacturing variations.

The supplied degraded images contain:

1. Speckle / pixel-level noise
2. Reduced spatial resolution

The objective is to reconstruct a high-quality 256x256 image from a degraded 128x128 input.

---

## 2. Proposed Solution

The project uses **SwinIR (Swin Transformer for Image Restoration)**.

The model performs noise suppression, feature extraction, transformer-based restoration and x2 super-resolution.

A conventional **Bicubic x2 interpolation** method is used as the baseline.

---

## 3. Model Configuration

| Parameter | Configuration |
|---|---|
| Architecture | SwinIR |
| Task | Image Restoration + x2 Super-Resolution |
| Input | 128x128 |
| Output | 256x256 |
| Input channels | 1 |
| Output channels | 1 |
| Checkpoint epoch | 13 |
| Training samples | 2880 |
| Validation samples | 320 |
| Validation split | 90/10 |
| Random seed | 42 |
| GPU | NVIDIA Tesla T4 |

---

## 4. Dataset

The training dataset contains paired degraded and ground-truth images.

Total paired samples: **3200**

Validation protocol:

- Training samples: 2880
- Validation samples: 320
- Random seed: 42

The separate test set contains **400 NoisyLR images**.

No corresponding ground-truth images were available locally for the 400-image test set. Therefore, the test set was used for restoration and inference verification rather than quantitative ground-truth evaluation.

---

## 5. Evaluation Metrics

### PSNR

Peak Signal-to-Noise Ratio measures reconstruction fidelity. Higher is better.

### SSIM

Structural Similarity Index measures structural similarity between restored and ground-truth images. Higher is better.

### LPIPS

Learned Perceptual Image Patch Similarity measures perceptual distance. Lower is better.

---

## 6. Quantitative Results

SwinIR was compared with Bicubic x2 on all **320 paired validation images**.

| Method | PSNR (dB) | SSIM | LPIPS |
|---|---:|---:|---:|
| Bicubic x2 | 23.0831 | 0.5469 | 0.4351 |
| **SwinIR x2** | **27.8673** | **0.7503** | **0.3155** |

### Improvement over Bicubic

- **PSNR gain:** +4.7842 dB
- **SSIM gain:** +0.2034
- **LPIPS reduction:** 27.48%

---

## 7. Per-Image Win Rate

| Metric | SwinIR Wins | Win Rate |
|---|---:|---:|
| PSNR | 320/320 | 100.00% |
| SSIM | 300/320 | 93.75% |
| LPIPS | 252/320 | 78.75% |

SwinIR demonstrates consistent improvement across the validation dataset.

---

## 8. Visual Results

Representative visual comparisons are available in:

`results/visual_comparisons/`

Representative cases:

- `001082_comparison.png` — Best PSNR improvement
- `001101_comparison.png` — Best SSIM improvement
- `003061_comparison.png` — Best LPIPS improvement
- `001362_comparison.png` — Representative case
- `002982_comparison.png` — Most challenging case

---

## 9. Quantitative Plots

The repository contains:

- `results/plots/psnr_comparison.png`
- `results/plots/ssim_comparison.png`
- `results/plots/lpips_comparison.png`
- `results/plots/overall_metric_comparison.png`

---

## 10. Final Test Inference

The trained SwinIR model was applied to the separate 400-image test set.

| Measurement | Result |
|---|---:|
| Total test images | 400 |
| Successful restorations | 400 |
| Failed restorations | 0 |
| Output resolution | 256x256 |
| Total runtime | 111.2197 seconds |
| Average/image | 0.278049 seconds |
| Throughput | 3.5965 images/second |
| GPU | NVIDIA Tesla T4 |

**400/400 test images were successfully restored.**

The generated test outputs are stored locally in `results/restored_test/`.

The complete 400-image output set is not committed to Git because of repository-size considerations.

---

## 11. Project Structure

```text
KLA-SwinIR-Hackathon-2026/
|
+-- README.md
+-- requirements.txt
+-- .gitignore
|
+-- src/
|   +-- network_swinir.py
|
+-- scripts/
|   +-- train.py
|   +-- evaluate.py
|
+-- checkpoints/
|   +-- README.md
|
+-- results/
|   +-- metrics/
|   +-- plots/
|   +-- visual_comparisons/
|
+-- docs/
    +-- EXPERIMENT_RESULTS.md
```

---

## 12. Installation

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Main dependencies include PyTorch, Torchvision, NumPy, OpenCV, Pillow, Matplotlib, scikit-image, LPIPS, timm and tqdm.

---

## 13. Training

Training implementation:

`scripts/train.py`

SwinIR architecture:

`src/network_swinir.py`

---

## 14. Evaluation

Evaluation implementation:

`scripts/evaluate.py`

The evaluation workflow supports restoration and quantitative image-quality analysis.

---

## 15. Reproducibility

- Validation samples: 320
- Random seed: 42
- Input resolution: 128x128
- Output resolution: 256x256
- Baseline: Bicubic x2
- GPU: NVIDIA Tesla T4

---

## 16. Key Results at a Glance

| Metric | Bicubic x2 | SwinIR x2 |
|---|---:|---:|
| PSNR | 23.08 dB | **27.87 dB** |
| SSIM | 0.547 | **0.750** |
| LPIPS | 0.435 | **0.316** |

**PSNR Gain:** +4.78 dB

**SSIM Gain:** +0.203

**LPIPS Reduction:** 27.48%

**Test restoration:** 400/400 successful

**GPU throughput:** 3.5965 images/sec

---

## 17. Conclusion

The experimental results demonstrate that SwinIR substantially improves degraded semiconductor image restoration compared with Bicubic x2 interpolation on the evaluated paired validation dataset.

Across 320 validation images, SwinIR achieved higher PSNR, higher SSIM and lower LPIPS.

The separate 400-image test set was successfully processed with zero inference failures.

The project provides a complete restoration pipeline from degraded low-resolution semiconductor inspection images to restored 256x256 outputs, supported by quantitative evaluation, visual analysis and GPU inference benchmarking.