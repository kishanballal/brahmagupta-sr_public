# Results data

- `x4_quality_speed.csv`: x4 PSNR (dB, Y channel) on Set5, Set14, BSD100, Urban100 and GPU time per 1920x1080 output (RTX 5060 Laptop GPU, fp16). `group`: ours / retrained with my recipe / released weights run through my pipeline. Released RGB models are timed on RGB; ours and retrained rivals on Y. Times: one session, Dec 26, 2026. Empty seeds = released weights.
- `lineup_x2_x3_x4.csv`: PSNR and SSIM (Y channel) for the line-up trained at all three scales, means of 3 seeds.

Weights are rounded to the nearest hundred where the exact count was not recorded in the table.
