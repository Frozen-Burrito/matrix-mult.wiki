# Development

In order to run and profile the implementation, you should have the following:

- A C compiler. The results shown here were achieved using GCC.
- `perf`, if you're on a Linux system.
- `gprof`, to perform basic execution time profiling.
- GNU Make is a nice to have.

# ARM + Debian

[BeagleBone Black](https://docs.beagleboard.org/boards/beaglebone/black/index.html). It's key specs:

- CPU: [TI Sitara AM3358BZCZ100](https://www.ti.com/lit/ug/spruh73q/spruh73q.pdf?ts=1756080379450&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FAM3358) ARM Cortex-A8 1GHZ processor.
    - 32 KB L1 Instruction and Data Cache, 4-way, 16-word line with 128-bit interface.
    - 256 KB L2 cache, 8-way, 16 word line, 128 bit interface to L1.
    - ARM NEON support.
- OS: Debian Bookworm Base Image 2025-08-08

# x86 + Windows WSL2 Ubuntu

- CPU: Intel(R) Core(TM) i7-8750H CPU @ 2.20GHz, 6 cores.
    - 6 x 32 KB L1D
    - 6 x 256 KB L2
- OS: Ubuntu 24.04.1 LTS, running on WSL2 Windows 10

