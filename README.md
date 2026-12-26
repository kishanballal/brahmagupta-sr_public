# BrahmaSR

**Fast image upscaling built on a 1,300-year-old interpolation rule.**

BrahmaSR is a family of small super-resolution (image upscaling) models. The fixed part of every model is
Brahmagupta's second-order interpolation rule from the *Khandakhadyaka* (665 CE). A small neural network then
learns only what that rule misses. The goal is one narrow job done well: the best upscaling quality you can get
per millisecond on ordinary hardware such as a laptop GPU or CPU.

> Status: research project, paper in preparation. This repository shows the results and milestones.
> Code and trained weights will be released with the paper.

![x4 quality vs speed](assets/quality_vs_speed_x4.png)

*Urban100 PSNR at x4 against GPU time per 1080p output frame. All points measured by me on the same laptop GPU
with the same evaluation code. Rival models use their released weights.*

---

## Highlights

All numbers are measured, not copied from papers. BrahmaSR rows are means over three training seeds.
Of the rivals retrained with my recipe, ESPCN, FSRCNN-s and PlainUSR-S are also three seeds; ECBSR and
PlainUSR-M/L are one.

- **The 665 CE rule on its own beats bicubic.** As a fixed filter it is above bicubic on Set5, Set14, BSD100 and
  Urban100 at x2, x3 and x4 (by 0.16 to 0.18 dB at x2), with 9 multiply-adds per output pixel instead of 16.
- **Beats ESPCN and FSRCNN-s everywhere.** Retrained with the same recipe, every BrahmaSR model is above both
  on all four test sets at all three scales. At x3, BrahmaSR-T2 reaches 33.08 dB on Set5 against 32.47 dB for
  ESPCN, with 71% of its weights, and runs in 1.34 ms per 1080p frame against 1.45 ms. (At x4 T2 is slightly slower than ESPCN: 0.87 against 0.73 ms.)
- **Same quality as LAPAR at 5.6 to 7.2 times the speed.** LAPAR is the closest earlier design (fixed filters plus a
  learned correction). At x4, BrahmaSR-T3-L equals or beats LAPAR-C on all four sets in 6.4 ms against 45.7 ms,
  and the 708k model matches LAPAR-B in 12.0 ms against 67.7 ms.
- **Beats PlainUSR under the same training recipe.** The 100k model is 0.23 dB (Set5, three seeds each) above PlainUSR-S at the same GPU
  time, and the 708k model is above PlainUSR-L on all four sets at 22% less time.
- **Survives 8-bit inference.** In one-seed tests under simulated INT8 inference, BrahmaSR models lose at most 0.09 dB on Set5,
  against 0.16 dB for ESPCN.
- **Handles compressed photos when trained for it.** In short one-seed tests, JPEG-aware training adds 0.6 to 1.2 dB on Set5 for JPEG inputs
  (quality 50 to 75), at a cost of about 0.2 dB on clean images.

## How it works

```mermaid
flowchart LR
    LR[Low-res image] --> B[Brahmagupta 3-tap rule<br/>fixed, no weights]
    LR --> D[Finite differences<br/>orders 1-4, fixed]
    D --> N[Small CNN<br/>learned, runs at low res]
    LR --> C[Context branch<br/>wider view, learned]
    C --> N
    N --> S[Pixel shuffle]
    B --> P((+))
    S --> P
    P --> HR[High-res image]
```

1. **Base upscale.** Brahmagupta's rule is a three-point quadratic interpolation. Written as one fixed 3x3 filter
   per output sub-pixel, it gives a cheap starting upscale with no learned weights.
2. **What the rule misses.** The rule's error is, term by term, the higher-order part of the finite-difference
   series. So the network reads ten fixed finite-difference maps of the low-res image instead of raw pixels.
3. **Learned correction.** A small CNN, running entirely at low resolution, predicts a correction that is added to
   the base. Its last layer starts at zero, so training starts exactly from the classical upscale.
4. **Context branch.** A cheap pooled branch gives the network a wider view of the image.

Only the luminance (Y) channel goes through the network.

## Model line-up

| Model | Weights (x4) | What it is for |
|---|---:|---|
| BrahmaSR-6k | 6.2k | Real-time video, under 1 ms per 1080p frame |
| BrahmaSR-T2 | 18.2k | Tiny and fast, beats ESPCN with fewer weights |
| BrahmaSR-22k / 32k | 22.6k / 31.9k | Tiny tier |
| BrahmaSR-100k | 95.1k | Best quality around 2.4 ms |
| BrahmaSR-T3 | 130.9k | Mid-size |
| BrahmaSR-T3-L | 263.9k | Mid-size, residual blocks, about 6 ms |
| BrahmaSR-708k | 707.6k | Large, plain deep-narrow network, about 12 ms |

## Benchmarks

Full tables: [docs/BENCHMARKS.md](docs/BENCHMARKS.md). Raw numbers: [results/](results/).

### x4, quality and speed (PSNR in dB on the Y channel; GPU ms per 1920x1080 output)

| Model | Weights | Set5 | Set14 | BSD100 | Urban100 | GPU ms |
|---|---:|---:|---:|---:|---:|---:|
| ESPCN (retrained) | 24.8k | 30.20 | 27.32 | 26.76 | 24.19 | 0.73 |
| **BrahmaSR-T2** | 18.2k | 30.78 | 27.73 | 27.03 | 24.65 | 0.87 |
| **BrahmaSR-100k** | 95.1k | 31.55 | 28.22 | 27.31 | 25.27 | 2.42 |
| **BrahmaSR-T3-L** | 263.9k | 31.74 | 28.31 | 27.39 | 25.52 | 6.35 |
| **BrahmaSR-708k** | 707.6k | 31.95 | 28.41 | 27.47 | 25.82 | 11.99 |
| LAPAR-C | 115.3k | 31.69 | 28.30 | 27.38 | 25.50 | 45.70 |
| LAPAR-B | 313.0k | 31.93 | 28.47 | 27.49 | 25.83 | 67.74 |
| PlainUSR-M | 165.5k | 31.79 | 28.38 | 27.43 | 25.68 | 6.05 |
| SPAN-S | 426k | 32.20 | 28.64 | 27.61 | 26.13 | 10.11 |
| IMDN | 715.2k | 32.20 | 28.58 | 27.56 | 26.04 | 18.61 |
| SwinIR-light | 897k | 32.45 | 28.76 | 27.70 | 26.48 | 408 |

### All three scales, Set5 / Urban100 PSNR (dB), mean of 3 seeds

| Model | x2 | x3 | x4 |
|---|---|---|---|
| Bicubic | 33.68 / 26.88 | 30.40 / 24.46 | 28.43 / 23.14 |
| FSRCNN-s (retrained) | 36.19 / 28.69 | 32.04 / 25.48 | 29.80 / 23.90 |
| ESPCN (retrained) | 36.51 / 29.16 | 32.47 / 25.84 | 30.20 / 24.19 |
| **BrahmaSR-T2** | 37.13 / 30.03 | 33.08 / 26.43 | 30.78 / 24.65 |
| **BrahmaSR-T3** | 37.63 / 30.98 | 33.77 / 27.15 | 31.44 / 25.22 |
| **BrahmaSR-T3-L** | 37.82 / 31.45 | 34.05 / 27.51 | 31.74 / 25.52 |

## Honest limits

- The clear win is **quality per millisecond below about 7 ms** on a GPU. Above that, released SPAN-S, IMDN,
  PlainUSR-L and SwinIR-light are still ahead in quality (our 708k model is about 0.25 dB below SPAN-S and IMDN).
- At equal weight counts, several recent designs (ECBSR, SESR, SMFANet, SAFMN, PlainUSR-M) are as good or better.
  BrahmaSR's case is speed, not weights: SMFANet and SAFMN take 20 to 22 ms per frame here, about 3 times T3-L.
  PlainUSR-M is the exception. It beats T3-L at the same speed.
- Timings come from one laptop GPU. All x4 GPU times were taken in one session (Dec 26). A few models varied by up to
  13% between the two passes, so differences under about 10% are not meaningful.
- On CPU, BrahmaSR is faster than rivals mainly with many threads (16); with 4 threads SPAN-S was faster.
- Mobile CPUs and NPUs were not tested.

## Setup used for every result

- Training: DIV2K (800 images) only, bicubic downsampling, 48x48 low-res patches, batch 64, flips and rotations,
  L1 loss, Adam (lr 1e-3, cosine decay), 100k iterations. Rivals marked "retrained" use the same recipe.
- Testing: Set5, Set14, BSD100, Urban100 (and DIV2K validation). PSNR and SSIM on the Y channel with the usual
  border crop. The pipeline was checked by reproducing published bicubic numbers and the published PSNR of
  released rival weights (within 0.02 to 0.05 dB).
- Speed: median of 30 runs, RTX 5060 Laptop GPU (8 GB), PyTorch 2.11, fp16, CUDA graphs where the model allows it.
  CPU: Intel i7-14650HX, fp32.

## Milestones

The project went from an idea to a paper draft in about seven weeks. Full timeline: [docs/MILESTONES.md](docs/MILESTONES.md).

| Date (2026) | Milestone |
|---|---|
| Nov 6 | Project plan: Brahmagupta base + learned correction, benchmark against bicubic, Lanczos, ESPCN |
| Nov 7 | Pipeline verified against published bicubic numbers; the 665 CE rule beats bicubic at x2 |
| Nov 7 | First learned model beats ESPCN on all five test sets with 22% of its weights |
| Nov 8 | Three-seed confirmation and ablations (why finite differences, does the base filter matter) |
| Nov 9 | Fast inference path with CUDA graphs and fp16: 0.75 ms per 1080p frame at x3, half of ESPCN's time |
| Nov 11 | Full x2 / x3 / x4 line-up beats ESPCN everywhere; LPIPS and real-photo tests |
| Nov 12-17 | Scaling study: depth beats width; T3 and T3-L models |
| Nov 20 | Rivals' released weights reproduced in my pipeline; speed benchmark vs LAPAR, SPAN, IMDN, CARN, SwinIR-light |
| Nov 27 | Tiny tier finalised against ECBSR and PlainUSR under the same recipe |
| Dec 7 | 708k model beats same-recipe PlainUSR-L; INT8 and JPEG-aware tests |
| Dec 17 | CPU benchmark; IEEE-format paper draft |
| Dec 26 | All x4 models re-timed in one session; 100k vs PlainUSR-S lead confirmed over three seeds |

## Citation

Paper in preparation. Please cite this repository for now. The Brahmagupta rule itself should be credited to
Brahmagupta's *Khandakhadyaka* (665 CE).

## Contact

Kishan Ballal · GitHub [@kishanballal](https://github.com/kishanballal)
