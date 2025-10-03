# Summary

# ARM Cortex-A8 results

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