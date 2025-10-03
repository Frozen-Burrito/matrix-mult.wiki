# Summary

# ARM Cortex-A8 results

## Environment

[BeagleBone Black](https://docs.beagleboard.org/boards/beaglebone/black/index.html). It's key specs:

- [TI Sitara AM3358BZCZ100](https://www.ti.com/lit/ug/spruh73q/spruh73q.pdf?ts=1756080379450&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FAM3358) ARM Cortex-A8 1GHZ processor.
- 32 KB L1 Instruction and Data Cache, 4-way, 16-word line with 128-bit interface.
- 256 KB L2 cache, 8-way, 16 word line, 128 bit interface to L1.
- ARM NEON support.
- OS: Debian Bookworm Base Image 2025-08-08

## Profiling

The following command makes all hardware events available to perf:

```
sudo sysctl -w kernel.perf_event_paranoid=-1
```

Profiling was done with the following `perf stat` command options:

```
perf stat -e cycles,instructions,branches,branch-misses,user_time,stalled-cycles-frontend,L1-dcache-loads,L1-dcache-load-misses,LLC-loads,LLC-load-misses -r 100 -x, -o <output_path> naive <n> <iterations> <tile size>
```

# Intel Core i7-8750H