# Simple Python Liquid State Machine

I have done extensive benchmarking of a python implementation of a LSM trained to perform time series prediction (see simpleLSM.py for benchmarking code).

As an example of a small (64 neuron) reservoir, a typical benchmark performance is as follows:

## Benchmarking LSM
- Reservoir size: 64
- Input window size: 5
- Training epochs: 500
- Total steps: 598000

## Benchmark Report:
- Total training time: 69.2414 seconds
- Avg time per epoch: 0.138483 seconds
- Avg time per step(): 20.27 µs
- Final training error: 0.185292

# Hardware Accelerator / Spiking Neuromorphic Chip

I have tried extensively today (codefest #3 / challenge #12) to get a simple hardware version of my LSM implemented with pyMTL, together with an LLM (chatGPT). The primary issue is that the code is too buggy to run and chatGPT doesn't seem to understand the library well enough to help. I will continue attempting to fix this issue in the next couple of days, but as of right now it appears that chatGPT (model 4o) is simply not suited for this kind of task.

