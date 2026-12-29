# MiniMax H3 · RTX 5090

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
~~~

Stage time includes weight loading. GPU memory is sampled roughly every two seconds across the entire device. Cache reuse and skipped sampler stages affect elapsed time. Missing values are null in JSON.
