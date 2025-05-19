# [Designing Silicon Brains Using LLM: Leveraging ChatGPT for Automated Descriptions of a Spiking Neuron Array](https://arxiv.org/abs/2402.10920)

While they were able to get a functioning spiking neural network chipset/architecture designed in verilog with the use of an LLM, in general I found several issues with the general process of using an LLM for this project:
    
- First, it is clear that the authors had significant experience with verilog as they noticed several minor issues with the code that the LLM generated that would not have been obvious to one without such experience. In other words, while the LLM may have been able to generate *some* verilog code that looked reasonable from the beginning, it *did not* generate usable code without repeated bug-hunting and reprompting from the experienced engineers. Accordingly, I do not believe using LLMs in this manner to generate verilog, without the subject matter expertise to personally verify, is feasible at this point in a professional / production application.

- Second, I found the final model they did create to be quite small, just a handful of neurons. I find it unlikely that such a model could train and perform any sort of reasonable benchmarks / tasks. I would have built a much larger model (at least by an order of magnitude) in order to test the real-world feasibility of such a chip.

Overall, I think the general idea is sound - prototype quickly with an LLM and then fine-tune with an experienced hand.

# [A Survey: Collaborative Hardware and Software Design in the Era of Large Language Models](https://doi.org/10.1109/MCAS.2024.3476008)

While it may be unsubstantial from the perspective of technical material, from the onset this paper feels like it was writen by an LLM (and a quick paste of its content into gptzero.me gives a 100% likelihood of being written by AI). I understand that the science and engineering may still sound, however it does not instill a sense of academic authority to me.

In the abstract the authors state "Unlike traditional deep learning systems, LLMs require unique optimization strategies for training and inference" - it is unclear how the optimization strategies for LLMs widely differ from other deep learning techniques in this regard. Most deep learning models require fairly unique optimization strategies and LLMs are not somehow *more unique* than others.

In the introduction the authors state "LLMs also offer unique opportunities for improved efficiencies. Unlike CNNs, which employ diverse operators, LLMs have similar architectures." It is unclear what the authors mean here. LLMs have similar architectures to what? How does that relate to "unique oppurtunities for improved efficiences" ?

What follows is a clear overview / survey of modern LLM-related machine learning techniques, optimization strategies, adjacent problem / solution descriptions, and other associated computational and algorithmic strategies.

Side-note: "sparsification in LLMs, through techniques such as weight pruning and sparse attention, enhances efficiency and reduces computational complexity." - This is highly relevant to our paper on coarse-graining spiking reservoirs.

Overall, I find the concluding proposal of the need for developing specialized hardware for LLM-centric computing to be well supported by technologies described in the survey.


# [Neuromorphic Computing at Scale](https://www.nature.com/articles/s41586-024-08253-8)

## 1. Most Significant Research Challenge: Neuronal Scalability

Among the key features discussed (distributed hierarchy, sparsity, scalability, etc.), **neuronal scalability** poses the most formidable research challenge. Scaling up to support billions of neurons across chips while maintaining efficiency, plasticity, and real-time dynamics requires solving issues in fabrication, communication latency, power dissipation, and modularity.

**Why it’s critical:** Without true scalability, neuromorphic systems cannot address complex real-world tasks like full-brain simulations or real-time adaptive edge intelligence. The ability to simulate a dynamic range of neuron counts and behaviors is essential for general-purpose applicability and for bridging AI and neuroscience.

**Transformative potential:** Overcoming this challenge would enable real-time brain-scale simulations, empower edge-AI with human-like adaptability, and catalyze neuromorphic dominance in domains requiring high bandwidth, low latency, and continuous learning — especially in medical diagnostics, robotics, and autonomous systems.

## 2. Neuromorphic "AlexNet Moment": Breakthrough Trigger

The authors compare neuromorphic computing’s current state to deep learning before **AlexNet**, highlighting the need for a similarly catalytic event. A likely breakthrough would be the **development of a general-purpose, programmable neuromorphic chip with an intuitive, high-level software framework** — akin to GPUs combined with PyTorch.

**Breakthrough example:** A compact neuromorphic platform solving a real-world task better than conventional ML (e.g., continual learning on the edge for health monitoring or low-power robotics in dynamic environments).

**Feasible applications post-breakthrough:**
- Adaptive sensory prosthetics  
- Always-on edge devices with lifelong learning  
- Energy-efficient real-time decision systems in drones, wearables, and autonomous vehicles  
- Multiscale brain simulation for clinical neuroscience

Such an event would mark neuromorphic computing as not just brain-inspired, but **functionally and commercially disruptive**.

## 3. Bridging the HW–SW Gap: Interoperability Proposal

To close the hardware/software divide, the paper emphasizes the need for a **hardware abstraction layer (HAL)** and a **common intermediate representation (IR)** similar to ONNX in conventional ML.

**Proposal:**
- Define a standard spiking neural network (SNN) model format (building on efforts like NeuroML, PyNN, and NIR).
- Develop cross-compilers that allow users to write high-level models (e.g., in Python or Lava) and compile them to target multiple backends (Loihi, SpiNNaker, etc.).
- Ensure open-source modular toolchains, akin to the compiler stack in PyTorch/OpenXLA.
- Incentivize adoption through workshops, shared benchmarks, and permissive licensing (e.g., Apache 2.0).

This would allow developers to **write once, deploy anywhere**, dramatically lowering entry barriers and fostering rapid innovation.

## 4. Benchmarking: Unique Neuromorphic Metrics

Traditional benchmarks (e.g., accuracy, FLOPS) don't capture neuromorphic advantages. Unique metrics proposed by the authors include:

- **Energy per synaptic operation (ESOP)**
- **Latency per spike-event**
- **Plasticity score** (ability to adapt over time)
- **Robustness to noise or hardware faults**
- **Sparsity level and utilization**
- **Dynamic range of supported behaviors**
- **Spike-timing precision and information efficiency**

**Standardization approach:**
- Develop a benchmark suite akin to MLPerf but focused on event-driven systems (including synthetic and real-world tasks).
- Use hardware-agnostic frameworks for evaluation (e.g., energy-delay product, EDP).
- Create closed-loop tests involving real sensors/actuators to assess total-system behavior.

## 5. Emerging Memory + Neuromorphic Synergy

The convergence of **memristors, RRAM, PCM, and other emergent memory devices** with neuromorphic computing unlocks compute-in-memory paradigms, reduces von Neumann bottlenecks, and supports dynamic adaptation.

**New capabilities enabled:**
- Local learning through online synaptic weight updates
- Use of stochastic device behavior for Bayesian inference
- Native implementation of analog temporal dynamics (e.g., for motion detection or chaotic reservoir computing)
- Ultra-dense integration for brain-scale simulation on-chip

**Promising research directions:**
- Developing **hybrid analog-digital compute-in-memory** arrays
- Exploiting **device variability** as computational richness rather than a defect
- Designing **co-located sensing and computation** systems
- Tuning **non-volatility vs. volatility** for task-specific performance (e.g., memory vs. processing)

These technologies can realize **brain-like computation** in hardware in ways digital logic cannot.

