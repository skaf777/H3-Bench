# MiniMax H3 · RTX 5090

| Run | Method | Draft sampler (s) | IC sampler (s) | Total (s) | Peak (GiB) | Cached nodes |
|---|---|---:|---:|---:|---:|---:|
| [0001](reports/0001.json) | 00 Euler 10 + IC 4 / 3D | 83.29 | 84.05 | 287.001 | 31.189 | 28 |
| [0002](reports/0002.json) | 13 Euler 10 + IC 3 / 3D | 79.15 | 62.88 | 265.427 | 31.154 | 0 |
| [0003](reports/0003.json) | 10 Euler 8 + IC 4 / 3D | 61.90 | 81.96 | 249.489 | 31.252 | 39 |

## Generation time (seconds)

One block represents approximately 10 units. Bars start at zero.

~~~text
0001  █████████████████████████████  287.001
0002  ███████████████████████████  265.427
0003  █████████████████████████  249.489
~~~

## GPU memory (GiB)

One block represents approximately 1 units. Bars start at zero.

~~~text
0001  ███████████████████████████████  31.189
0002  ███████████████████████████████  31.154
0003  ███████████████████████████████  31.252
~~~

Total time uses server start and completion timestamps. Stage durations span consecutive execution events and include weight loading. Peak memory is sampled across the whole GPU about every two seconds. A null value means unavailable or inapplicable.

Cache conditions differed. Run 0002 followed a server restart. Run 0003 reused reference and text preparation. Compare corresponding sampler stages to assess changes in step count.
