# BrahmaSR benchmarks

Every number here was measured with one evaluation pipeline on one laptop. PSNR and SSIM are on the Y channel
with the usual border crop. "Retrained" rivals were trained by me with the same recipe as BrahmaSR. "Released"
rivals use the authors' published weights run through my pipeline; that pipeline reproduces their published
PSNR within 0.02 to 0.05 dB.

## 1. The classical rule alone (no learning)

PSNR (dB) on Set5 / Set14 / BSD100 / Urban100.

| Scale | Method | Set5 | Set14 | BSD100 | Urban100 |
|---|---|---:|---:|---:|---:|
| x2 | Bilinear | 32.25 | 29.25 | 28.69 | 25.97 |
| x2 | Bicubic | 33.68 | 30.33 | 29.56 | 26.88 |
| x2 | **Brahmagupta (665 CE)** | **33.84** | **30.51** | **29.75** | **27.06** |
| x2 | Lanczos-4 | 34.45 | 30.87 | 30.00 | 27.34 |
| x3 | Bicubic | 30.40 | 27.63 | 27.21 | 24.46 |
| x3 | **Brahmagupta** | **30.42** | **27.69** | **27.26** | **24.51** |
| x3 | Lanczos-4 | 30.91 | 27.98 | 27.45 | 24.73 |
| x4 | Bicubic | 28.43 | 26.09 | 25.96 | 23.14 |
| x4 | **Brahmagupta** | **28.44** | **26.13** | **25.99** | **23.17** |
| x4 | Lanczos-4 | 28.89 | 26.36 | 26.16 | 23.36 |

The 3-tap rule beats bicubic everywhere with about half the multiply-adds (9 vs 16 per output pixel).
Lanczos-4 is still the best fixed filter.

## 2. Line-up at x2, x3 and x4 (mean of 3 seeds)

PSNR / SSIM. Full data: [../results/lineup_x2_x3_x4.csv](../results/lineup_x2_x3_x4.csv).

| Scale | Model | Weights | Set5 | Set14 | BSD100 | Urban100 |
|---|---|---:|---|---|---|---|
| x2 | ESPCN | 21.3k | 36.51 / 0.9539 | 32.35 / 0.9058 | 31.19 / 0.8856 | 29.16 / 0.8904 |
| x2 | BrahmaSR-T2 | 14.8k | 37.13 / 0.9572 | 32.79 / 0.9106 | 31.61 / 0.8923 | 30.03 / 0.9049 |
| x2 | BrahmaSR-T3-L | 258.7k | 37.82 / 0.9601 | 33.34 / 0.9153 | 32.05 / 0.8982 | 31.45 / 0.9215 |
| x3 | ESPCN | 22.7k | 32.47 / 0.9062 | 29.15 / 0.8179 | 28.22 / 0.7811 | 25.84 / 0.7887 |
| x3 | BrahmaSR-T2 | 16.2k | 33.08 / 0.9150 | 29.56 / 0.8269 | 28.54 / 0.7908 | 26.43 / 0.8095 |
| x3 | BrahmaSR-T3-L | 260.8k | 34.05 / 0.9246 | 30.01 / 0.8357 | 28.93 / 0.8003 | 27.51 / 0.8376 |
| x4 | ESPCN | 24.8k | 30.20 / 0.8570 | 27.32 / 0.7481 | 26.76 / 0.7068 | 24.19 / 0.7100 |
| x4 | BrahmaSR-T2 | 18.2k | 30.78 / 0.8717 | 27.73 / 0.7605 | 27.03 / 0.7172 | 24.65 / 0.7327 |
| x4 | BrahmaSR-T3-L | 263.9k | 31.74 / 0.8888 | 28.31 / 0.7742 | 27.39 / 0.7290 | 25.52 / 0.7664 |

Seed-to-seed spread was 0.05 dB or less on Set5.

## 3. x4 quality vs speed

GPU: RTX 5060 Laptop (8 GB), PyTorch 2.11, fp16, CUDA graphs where possible, median of 30 runs, time per
1920x1080 output frame. All models were timed in one session (Dec 26, 2026), twice, in opposite orders, and averaged;
LAPAR and IMDN completed only the first pass, and match an earlier session within 4%. SwinIR-light could not use CUDA
graphs. Full table: [../results/x4_quality_speed.csv](../results/x4_quality_speed.csv).

| Comparison | Quality (Set5 / Urban100) | Time | Result |
|---|---|---|---|
| BrahmaSR-T3-L vs LAPAR-C | 31.74 / 25.52 vs 31.69 / 25.50 | 6.4 vs 45.7 ms | Equal or better, **7.2x faster** |
| BrahmaSR-708k vs LAPAR-B | 31.95 / 25.82 vs 31.93 / 25.83 | 12.0 vs 67.7 ms | Equal, **5.6x faster** |
| BrahmaSR-100k vs PlainUSR-S (same recipe, 3 seeds each) | 31.55 / 25.27 vs 31.32 / 25.11 | 2.42 vs 2.60 ms | **+0.23 / +0.17 dB** at equal time |
| BrahmaSR-708k vs PlainUSR-L (same recipe) | 31.95 / 25.82 vs 31.87 / 25.75 | 12.0 vs 15.5 ms | Better on all 4 sets, 22% less time |
| BrahmaSR-6k vs ECBSR-M4C8 (same recipe) | 30.80 / 24.62 vs 30.40 / 24.33 | 0.97 vs 0.54 ms | +0.40 dB, but slower |
| BrahmaSR-708k vs SPAN-S (released) | 31.95 / 25.82 vs 32.20 / 26.13 | 12.0 vs 10.1 ms | **SPAN-S wins** |
| BrahmaSR-708k vs IMDN (released) | 31.95 / 25.82 vs 32.20 / 26.04 | 12.0 vs 18.6 ms | IMDN better, slower |
| BrahmaSR-T3-L vs PlainUSR-M (released) | 31.74 / 25.52 vs 31.79 / 25.68 | 6.4 vs 6.1 ms | **PlainUSR-M wins** |

## 4. CPU (x4, 320x180 to 1280x720, fp32, ms)

Intel i7-14650HX, median of 5 runs, two sessions two days apart (shown as session 1 / session 2).

| Model | Set5 / Urban100 | 16 threads | 4 threads |
|---|---|---|---|
| BrahmaSR-T2 | 30.78 / 24.65 | 7 / 7 | 10 / 11 |
| BrahmaSR-100k | 31.55 / 25.27 | 18 / 20 | 26 / 59 |
| BrahmaSR-T3-L | 31.74 / 25.52 | 72 / 76 | 94 / 169 |
| BrahmaSR-708k | 31.95 / 25.82 | 126 / 133 | 178 / 338 |
| PlainUSR-S | 31.56 / 25.32 | 21 / 25 | 32 / 53 |
| PlainUSR-M | 31.79 / 25.68 | 47 / 49 | 68 / 91 |
| LAPAR-C | 31.69 / 25.50 | 425 / 461 | 592 / 612 |
| LAPAR-B | 31.93 / 25.83 | 536 / 638 | 620 / 774 |
| SPAN-S | 32.20 / 26.13 | 123 / 177 | 161 / 258 |
| IMDN | 32.20 / 26.04 | 213 / 347 | 280 / 412 |
| CARN | 32.15 / 26.07 | 481 / 611 | 586 / 823 |

With 16 threads T3-L is about 6x faster than LAPAR-C. With 4 threads timings were unstable and SPAN-S was faster
than the 708k model, so only the 16-thread results support a CPU speed claim.

## 5. Simulated 8-bit inference (x4, Set5 / Urban100)

| Model | fp32 | INT8 (simulated) | Change |
|---|---|---|---|
| ESPCN | 30.21 / 24.20 | 30.05 / 24.15 | -0.16 / -0.05 |
| BrahmaSR-T2 | 30.79 / 24.65 | 30.77 / 24.62 | -0.02 / -0.03 |
| BrahmaSR-100k | 31.55 / 25.27 | 31.50 / 25.22 | -0.05 / -0.05 |
| BrahmaSR-T3-L | 31.71 / 25.53 | 31.70 / 25.48 | -0.01 / -0.05 |
| BrahmaSR-708k | 31.95 / 25.82 | 31.87 / 25.73 | -0.08 / -0.09 |

## 6. JPEG-compressed inputs (x4, Set5 / Urban100)

| Model | Clean input | JPEG q75 | JPEG q50 |
|---|---|---|---|
| ESPCN | 30.21 / 24.20 | 27.94 / 23.30 | 26.71 / 22.61 |
| BrahmaSR-100k | 31.51 / 25.23 | 28.07 / 23.53 | 26.62 / 22.63 |
| BrahmaSR-100k, JPEG-aware training | 31.32 / 25.04 | 28.95 / 23.98 | 27.80 / 23.34 |

BrahmaSR rows are short screening runs (30k iterations, one seed). JPEG-aware training trades about 0.2 dB on clean images for
0.9 to 1.2 dB on compressed ones.

## 7. Perceptual quality (LPIPS, lower is better)

x3, mean of 3 seeds:

| Model | Set5 | Set14 | BSD100 | Urban100 |
|---|---:|---:|---:|---:|
| Bicubic | 0.257 | 0.347 | 0.432 | 0.376 |
| FSRCNN-s | 0.161 | 0.266 | 0.356 | 0.295 |
| ESPCN | 0.152 | 0.254 | 0.343 | 0.268 |
| BrahmaSR-T2 | 0.137 | 0.233 | 0.314 | 0.222 |
| BrahmaSR-T3 | 0.133 | 0.225 | 0.300 | 0.191 |
| BrahmaSR-T3-L | 0.131 | 0.223 | 0.296 | 0.179 |

x4, mean of 3 seeds (BrahmaSR-100k: 1 seed):

| Model | Set5 | Set14 | BSD100 | Urban100 |
|---|---:|---:|---:|---:|
| Bicubic | 0.344 | 0.441 | 0.529 | 0.475 |
| ESPCN | 0.232 | 0.350 | 0.445 | 0.365 |
| BrahmaSR-6k | 0.209 | 0.325 | 0.420 | 0.326 |
| BrahmaSR-T2 | 0.206 | 0.321 | 0.414 | 0.317 |
| BrahmaSR-22k | 0.197 | 0.314 | 0.408 | 0.297 |
| BrahmaSR-32k | 0.191 | 0.310 | 0.404 | 0.285 |
| BrahmaSR-100k | 0.190 | 0.307 | 0.399 | 0.273 |
| BrahmaSR-T3 | 0.191 | 0.306 | 0.399 | 0.276 |
| BrahmaSR-T3-L | 0.186 | 0.304 | 0.395 | 0.260 |
| BrahmaSR-708k | 0.183 | 0.300 | 0.389 | 0.246 |

## 8. Ablations (x3, 3 seeds, Set5 / Urban100 / DIV2K-val PSNR)

| Variant | Weights | Set5 | Urban100 | DIV2K |
|---|---:|---:|---:|---:|
| Small model on 10 finite-difference maps | 5,113 | 32.72 | 26.07 | 31.15 |
| same, bicubic base instead of Brahmagupta | 5,113 | 32.73 | 26.07 | 31.15 |
| same, raw 3x3 pixels instead of differences | 3,817 | 32.56 | 25.95 | 31.08 |
| same, raw 7x7 pixels | 4,457 | 32.62 | 26.00 | 31.12 |
| same, all 25 pixels of the 5x5 window | 7,273 | 32.74 | 26.09 | 31.19 |
| only difference orders 1-2 | 4,393 | 32.67 | 26.02 | 31.12 |
| only difference orders 3-4 | 4,393 | 32.63 | 25.97 | 31.08 |
| Wider model, no context branch | 14,825 | 33.04 | 26.37 | 31.33 |
| Wider model + context branch (= T2) | 16,201 | 33.08 | 26.43 | 31.41 |

What this shows: the finite-difference input is a parameter-efficient way to give the network its view of the
image (same quality as the full 5x5 window with 30% fewer weights). Once the correction is learned, the base
filter (Brahmagupta or bicubic) gives the same final quality; Brahmagupta's advantage is that it is cheaper.

## 9. Ideas that did not help (measured, kept for honesty)

- More training data (adding Flickr2K): within ±0.04 dB.
- Longer training (3x or 5x the iterations): at most +0.05 dB.
- Bigger training patches: no gain.
- Re-parameterized training branches (RepVGG / ECBSR style), SPAN-style gates, distillation from a bigger model,
  FFT loss, channel attention: all within noise.
- Rational (Bhaskara-style) activations, a fixed classical-kernel dictionary, diagonal difference features:
  within noise at 264k weights.
- Window self-attention: real gain (+0.2 to +0.3 dB on Urban100) but about 6 ms per layer, so depth gave more
  quality per millisecond.
