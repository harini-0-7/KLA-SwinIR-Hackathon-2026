# KLA Semiconductor Image Restoration — Experimental Results

## Model

- Architecture: SwinIR
- Upscale factor: ×2
- Input resolution: 128×128
- Output resolution: 256×256
- Checkpoint epoch: 13
- GPU: NVIDIA Tesla T4

## Validation Protocol

- Total paired training samples: 3200
- Training samples: 2880
- Validation samples: 320
- Random seed: 42
- Evaluation performed on the same paired validation set for both methods

## Quantitative Results

| Method | PSNR (dB) ↑ | SSIM ↑ | LPIPS ↓ |
|---|---:|---:|---:|
| Bicubic ×2 | 23.0831 | 0.5469 | 0.4351 |
| **SwinIR ×2** | **27.8673** | **0.7503** | **0.3155** |

## Improvement Over Bicubic

- PSNR gain: +4.7842 dB
- SSIM gain: +0.2034
- LPIPS reduction: 27.48%

## Per-image Win Rate

- PSNR: 320/320 (100.00%)
- SSIM: 300/320 (93.75%)
- LPIPS: 252/320 (78.75%)

## Test Inference

The trained SwinIR model successfully restored all 400 provided test images.

- Total test images: 400
- Successful: 400
- Failed: 0
- Total runtime: 111.2197 seconds
- Average inference time: 0.278049 seconds/image
- Throughput: 3.5965 images/second
- Hardware: NVIDIA Tesla T4

## Output

Each restored test image is stored as a `.npy` file at 256×256 resolution.

## Representative Visual Comparisons

The `visual_comparisons/` directory contains comparisons between:

1. NoisyLR input
2. Bicubic ×2
3. SwinIR ×2
4. Ground Truth

Representative cases include strong improvements as well as a challenging restoration case.

## Important Evaluation Note

The 320-image validation set contains paired degraded and ground-truth images and is therefore used for quantitative PSNR, SSIM and LPIPS evaluation.

The separate 400-image test set is evaluated for successful restoration and inference performance because corresponding ground-truth images are not available in the local project data.
