# Week 1

The course will be *self-evaluated*, with a *"reference letter"* being submitted at the end of the term.

Main plan of the course is to design a chip / dedicated piece of machine learning *hardware* of our own choosing (spiking neuromorphic chip most likely?).

- *Mondays* will be for *lectures*

- *Wednesdays* will be for *codefests* (think hackathon-style live programming)


- Don't be afraid to use LLMs for quick development and prototyping
    - but be careful about getting in too deep without subject matter knowledge.

- Our current computing regime is inadequate to handle the growing compute needs due to LLMs.
    - we must move past traditional architectures (von neumann etc) to enable more energy efficient hardware / model codesigns
    - heterogeneous computing is the future

# Week 2

Main message for the week: **General Principles are out**: it's time for highly specialized hardware/software solutions

- Provide visualizations in the documentation / wiki pages

- For the challenges:
    - include the question in the portfolio

- "Codefest" #2 preparation:
    - pick an AI/ML algorithm/workload which would benefit from specialized hardware. 
    - review Google Scholar, etc., for state-of-the-art models
    - compare to the results of the state-of-the-art.

*quick thought:* analog, fractional-order, leaky integrate-and-fire neuron (memrister-based / supercapacitor-based / anything with hysteresis curve suitable for memory trace of FLIF).
    - verilog may not support the analog components, but I could solve the diff eq in C and import it into verilog?
    - there *is* a verilog variant which supports analog components

- Co-design is designing software and hardware together, rather than doing one or the other in a vacuum.

# Week 3

> LLMs do better than doctors, but LLMs+doctors do worse that either alone

## Initial steps with project

1. Pick an interesting code/workload
2. Analyze and benchmark the code to identify possible bottlenecks
3. Determine total execution time = baseline for HW/SW comparison

For the initial software-based methods:
    - get good time-estimates for execution time (time, timeit, etc)
    - use a graph visualization tool or similar (PyCallGraph, pyan, etc.)
    - use runtime analysis tools like cProfile
    - Use interactive visualization like SnakeViz
    - kernprof and line_profiler are good too (gcov for C)

In this manner, attempt to get good info on bottlenecks / performance metrics

- Consider approximation techniques which may provide speed-up advantages

**Project Idea**: building a spiking reservoir with leaky integrate-and-fire neurons with output only training - hardware only? In other words, I should be able to implement the output training without the use of program code.

- The benefit of a co-processor should outweight the "cost" of using the co-processor. For example, using a *high-latency* data bus to send instructions/data to a *really fast* processor doesn't matter if the latency is higher than the processing speed gains.

# Week 4

## Notes on github / portfolio

- Update weekly
- Push code out often
- Organize portfolio logically
- Make sure the work is able to be replicated easily

## GPUs / CUDA / DNNs and CNNs

- TPU -> general tensor product tools (may include google's tensor core, GPUs, neural accelerators, etc.)
- General co-processing mechanism:
    - application code splits off compute heavy tasks to dedicated hardware
    - the rest of the instructions go to general purpose hardware
- GPU -> Single Instruction Multiple Threads (SIMT), Single Instruction Multiple Data (SIMD)
    - Streaming Multiprocessor (SM)
- CUDA core is typically something like the following:
    - Dispatch Port
    - Operand Collector
    - FP Unit(s)
    - Results Queue
- There are also:
    - INT cores for things like integer mult, div, add, and bitwise operators
    - SFU cores for execution of transcendental functions, trig functions, etc.
- Warp is a bundle of threads
- CUDA: threads -> thread blocks -> kernel grids
    - cuda has automatic scaling to the number of cuda cores in the GPU
- Uses "kernels" : kernel<<M,T>>

# Week 5

> Discovering a periodic table for machine learning / generalized loss function (relating to kullback-leibler divergence)

"To spike or not to spike"

Systolic Arrays - synchronous computing system with small compute nodes, where each compute node does the same kind of instruction

# Week 6

> Let's pretend it's a good day

- in memory computing (IMC / PiM)
    - non-von neuman processing
- 

