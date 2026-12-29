# MiniMax H3 · RTX 5090

## Full-pass controls · RTX 5090

Matched seed and warm reference preparation. All configured sampler steps executed. Two measurements per method, with the second round in reverse order.

| Method | Runs | Median (s) | Min–max (s) | Peak GPU (GiB) |
|---|---|---:|---:|---:|
| 00 · Euler 10 IC 4 | [0019](reports/0019.json), [0024](reports/0024.json) | 269.032 | 267.984–270.080 | 31.25 |
| 07 · TaoMate RefVSR | [0020](reports/0020.json), [0023](reports/0023.json) | 212.427 | 209.691–215.163 | 31.25 |
| 13 · Euler 10 IC 3 | [0021](reports/0021.json), [0022](reports/0022.json) | 253.500 | 248.987–258.012 | 31.25 |

For this scene, 07 (TaoMate RefVSR) reduced median end-to-end time by 56.605 s (21.0%) versus 00. Configuration: hybrid INT8, Euler/simple 10 at denoise 1, TaoMate PCA r16 at strength 1, two Euler refinement steps at sigma 0.5. All 24 finals: 2112×1200, 247 frames at 48 fps with AAC. Method 13 retained the base spatial upscale and used three IC steps. Viewer assessments remain open.

## Individual runs

| Run | Method | Status | Sampler 1, s | Sampler 2, s | Total, s | Peak, GiB | Cached |
|---|---|---|---:|---:|---:|---:|---:|
| [0001](reports/0001.json) | 00 · 00 Euler 10 + IC 4 / 3D | completed | 83.288 | 84.052 | 287.001 | 31.189 | 28 |
| [0002](reports/0002.json) | 13 · 13 Euler 10 + IC 3 / 3D | completed | 79.147 | 62.883 | 265.427 | 31.154 | 0 |
| [0003](reports/0003.json) | 10 · 10 Euler 8 + IC 4 / 3D | completed | 61.904 | 81.962 | 249.489 | 31.252 | 39 |
| [0004](reports/0004.json) | 02 · Accelerator Balanced | completed | 50.643 | 81.804 | 237.736 | 31.189 | 38 |
| [0005](reports/0005.json) | 11 · Accelerator Reference Cache | completed | 66.355 | 81.972 | 253.187 | 31.252 | 38 |
| [0006](reports/0006.json) | 12 · Accelerator Max Speed | completed | 49.184 | 81.801 | 241.632 | 31.221 | 38 |
| [0007](reports/0007.json) | 01 · RES Multistep Beta | completed | 75.960 | 81.973 | 269.297 | 31.252 | 38 |
| [0008](reports/0008.json) | 14 · Turbo Ref2VA 4 | completed | 28.284 | 81.866 | 219.189 | 31.283 | 38 |
| [0009](reports/0009.json) | 03 · Pi-H3 4 | completed | 31.339 | 82.277 | 223.853 | 31.314 | 38 |
| [0010](reports/0010.json) | 04 · De-Smear V3 | completed | — | 0.055 | 167.035 | 30.963 | 44 |
| [0011](reports/0011.json) | 05 · De-Smear V3-B RF | completed | — | 0.048 | 166.011 | 30.932 | 45 |
| [0012](reports/0012.json) | 06 · H3 Causal | completed | — | — | 60.871 | 8.377 | 39 |
| [0013](reports/0013.json) | 07 · TaoMate RefVSR | completed | — | 52.951 | 123.993 | 30.955 | 40 |
| [0014](reports/0014.json) | 08 · VOVR Fast | completed | — | — | 154.197 | 10.096 | 39 |
| [0015](reports/0015.json) | 15 · Steppe 4 | completed | — | — | 79.150 | 10.221 | 39 |
| [0016](reports/0016.json) | 16 · 2D IC | completed | — | 80.676 | 143.546 | 29.189 | 43 |
| [0017](reports/0017.json) | 17 · FaceRefine | completed | — | 81.396 | 187.566 | 31.160 | 49 |
| [0018](reports/0018.json) | 09 · RES De-Smear IC 2 | completed | — | 19.218 | 184.964 | 31.160 | 43 |
| [0019](reports/0019.json) | 00 · Euler 10 IC 4 | completed | 75.362 | 81.648 | 267.984 | 31.254 | 35 |
| [0020](reports/0020.json) | 07 · TaoMate RefVSR | completed | 75.723 | 52.993 | 209.691 | 31.254 | 38 |
| [0021](reports/0021.json) | 13 · Euler 10 IC 3 | completed | 75.463 | 62.974 | 258.012 | 31.254 | 35 |
| [0022](reports/0022.json) | 13 · Euler 10 IC 3 | completed | 75.598 | 62.894 | 248.987 | 31.223 | 39 |
| [0023](reports/0023.json) | 07 · TaoMate RefVSR | completed | 76.115 | 53.008 | 215.163 | 31.223 | 38 |
| [0024](reports/0024.json) | 00 · Euler 10 IC 4 | completed | 75.584 | 81.792 | 270.080 | 31.254 | 35 |

## Generation time, seconds

~~~text
0001  █████████████████████████████  287.001
0002  ███████████████████████████  265.427
0003  █████████████████████████  249.489
0004  ████████████████████████  237.736
0005  █████████████████████████  253.187
0006  ████████████████████████  241.632
0007  ███████████████████████████  269.297
0008  ██████████████████████  219.189
0009  ██████████████████████  223.853
0010  █████████████████  167.035
0011  █████████████████  166.011
0012  ██████  60.871
0013  ████████████  123.993
0014  ███████████████  154.197
0015  ████████  79.150
0016  ██████████████  143.546
0017  ███████████████████  187.566
0018  ██████████████████  184.964
0019  ███████████████████████████  267.984
0020  █████████████████████  209.691
0021  ██████████████████████████  258.012
0022  █████████████████████████  248.987
0023  ██████████████████████  215.163
0024  ███████████████████████████  270.080
~~~

## Device-wide peak, GiB

~~~text
0001  ███████████████████████████████  31.189
0002  ███████████████████████████████  31.154
0003  ███████████████████████████████  31.252
0004  ███████████████████████████████  31.189
0005  ███████████████████████████████  31.252
0006  ███████████████████████████████  31.221
0007  ███████████████████████████████  31.252
0008  ███████████████████████████████  31.283
0009  ███████████████████████████████  31.314
0010  ███████████████████████████████  30.963
0011  ███████████████████████████████  30.932
0012  ████████  8.377
0013  ███████████████████████████████  30.955
0014  ██████████  10.096
0015  ██████████  10.221
0016  █████████████████████████████  29.189
0017  ███████████████████████████████  31.160
0018  ███████████████████████████████  31.160
0019  ███████████████████████████████  31.254
0020  ███████████████████████████████  31.254
0021  ███████████████████████████████  31.254
0022  ███████████████████████████████  31.223
0023  ███████████████████████████████  31.223
0024  ███████████████████████████████  31.254
~~~

Stage time includes weight loading. GPU memory is sampled roughly every two seconds across the entire device. Cache reuse and skipped sampler stages affect elapsed time. Missing values are null in JSON.
