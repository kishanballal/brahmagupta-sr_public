# BrahmaSR milestones

A record of how the project developed, with the measured result at each step. All dates are in 2026.
PSNR values are Y channel; "x3" etc. is the upscaling factor.

## Phase 1: Idea and foundations (Nov 6-7)

- **Nov 6, plan.** Use Brahmagupta's second-order interpolation (*Khandakhadyaka*, 665 CE) as a fixed upscaling
  filter and let a tiny network learn a correction from finite differences. Benchmark against bicubic, Lanczos and
  ESPCN on Set5, Set14, BSD100, Urban100 and DIV2K, measuring PSNR, SSIM, speed and size.
- **Nov 7, pipeline verified.** Bicubic on Set5 reproduces the published values at x2, x3 and x4
  (33.68 / 30.40 / 28.43 dB), so the evaluation code can be trusted.
- **Nov 7, the classical rule.** Brahmagupta's 3-tap rule alone beats bicubic at x2 by about 0.17 dB on all four
  test sets, with about half the multiply-adds.
- **Nov 7, first learned model.** The first BrahmaSR model beats ESPCN on all five test sets at x3
  (+0.13 to +0.23 dB) with 22% of its weights.

## Phase 2: Proving it (Nov 8-11)

- **Nov 8, three seeds.** Results hold over three training seeds (spread 0.05 dB or less). ESPCN's learning rate
  was tuned so the baseline is fair.
- **Nov 8, ablations.** Finite-difference inputs beat raw pixels at equal size; the base filter does not change
  final quality once the correction is learned (so Brahmagupta's value is lower cost).
- **Nov 9, fast inference.** CUDA-graph fp16 path: 0.75 ms per 1080p frame at x3 against 1.52 ms for ESPCN.
- **Nov 10, T2 model fixed.** Wider model plus a cheap context branch: 33.08 dB Set5 x3 with 16.2k weights.
- **Nov 11, all scales.** At x2, x3 and x4 every BrahmaSR model beats ESPCN and FSRCNN-s on every test set
  (three seeds). Perceptual quality (LPIPS) is also better than ESPCN on all four sets.
- **Nov 11, real photos.** On real phone photos, learned models add 1.0 to 2.2 dB over bicubic; the margin over
  ESPCN shrinks on heavily compressed JPEGs, which later led to JPEG-aware training.

## Phase 3: Scaling up (Nov 11-21)

- **Nov 11-12, depth vs width.** Deeper models give about twice the quality per millisecond of wider ones.
  This produced BrahmaSR-T3 (131k) and BrahmaSR-T3-L (264k).
- **Nov 14, literature check.** Published numbers for SwinIR, SwinIR-light, CARN, IMDN and LAPAR read from the
  papers and recorded.
- **Nov 16-17, more data, bigger patches.** Adding Flickr2K and larger patches gave no gain at these sizes, so
  every model trains on DIV2K only.
- **Nov 17-21, the large end.** Window attention brought a 776k model to 32.05 / 26.27 dB at x4 (Set5 / Urban100),
  above IMDN, CARN and LAPAR-A on Urban100 but below SwinIR-light, and far slower than the small models.
- **Nov 20, rivals reproduced.** Released weights of SwinIR-light, IMDN, CARN, LAPAR-A/B/C and SPAN run through my
  pipeline reproduce their papers within 0.02 to 0.05 dB. Same-GPU speed benchmark of all of them.
- **Nov 20, back to the roots.** Tested further classical ideas (Bhaskara-style rational activations, classical
  kernel dictionaries, directional differences). All within noise at this size, which is reported as a finding.

## Phase 4: Finding where it wins (Nov 22 - Dec 26)

- **Nov 22, survey.** Compared against ECBSR, SESR, SMFANet, SAFMN, ShuffleMixer, MAN, RLFN and PlainUSR.
  Conclusion: BrahmaSR's case is quality per millisecond, not quality per weight.
- **Nov 27, tiny tier.** Final 6k / 22k / 32k / 100k models. The 100k model beats PlainUSR-S by 0.24 dB at equal
  time under the same recipe (Set5, one seed each at this point).
- **Dec 2-3, 708k model.** A plain deep-narrow network (width 64, 20 layers) reaches 31.95 / 25.82 dB at x4 in
  11.8 ms, beating PlainUSR-L retrained with the same recipe on all four sets at 24% less time.
- **Dec 7, deployment checks.** Simulated INT8 costs at most 0.09 dB (ESPCN 0.16). JPEG-aware training adds up to
  1.2 dB on compressed inputs. Three times longer training adds at most 0.05 dB.
- **Dec 7, headline result.** Equal quality to LAPAR, the closest earlier design, at 5.8 to 7.4 times its GPU speed.
- **Dec 17, CPU benchmark.** With 16 threads, T3-L is about 6x faster than LAPAR-C and the 708k model is the fastest
  model near 700k weights in the test.
- **Dec, paper.** IEEE-format paper draft written from these measured results.
- **Dec 26, re-check.** All x4 models re-timed in one session: BrahmaSR is 5.6 to 7.2 times faster than LAPAR at equal
  quality. The 100k model's lead over PlainUSR-S holds over three seeds each (+0.23 dB Set5, +0.17 dB Urban100).

## What is next

- More training seeds for the retrained ECBSR rivals.
- Fuse the base filter and first layer into one kernel, to turn the lower operation count into lower time.
- Test on mobile CPUs and NPUs.
- Release code and weights with the paper.
