# Frozen Lake benchmark task

When considering the frozen lake task, I took a look at a python implementation vs a C implementation and (unsurprisingly) the C implementation is ~50-200x faster that the python implementation. While this doesn't necessarily say much about the overall impact on hardware design, it's certainly relevant to the overall idea of benchmarking and optimization. For example, if I build a hardware accelerator which is faster than python, that may only mean that python is slow - not that a CPU is unsuited for the task.
