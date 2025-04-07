# [Designing Silicon Brains Using LLM: Leveraging ChatGPT for Automated Descriptions of a Spiking Neuron Array](https://arxiv.org/abs/2402.10920)

While they were able to get a functioning spiking neural network chipset/architecture designed in verilog with the use of an LLM, in general I found several issues with the general process of using an LLM for this project:
    
- First, it is clear that the authors had significant experience with verilog as they noticed several minor issues with the code that the LLM generated that would not have been obvious to one without such experience. In other words, while the LLM may have been able to generate *some* verilog code that looked reasonable from the beginning, it *did not* generate usable code without repeated bug-hunting and reprompting from the experienced engineers. Accordingly, I do not believe using LLMs in this manner to generate verilog, without the subject matter expertise to personally verify, is feasible at this point in a professional / production application.

- Second, I found the final model they did create to be quite small, just a handful of neurons. I find it unlikely that such a model could train and perform any sort of reasonable benchmarks / tasks. I would have built a much larger model (at least by an order of magnitude) in order to test the real-world feasibility of such a chip.

Overall, I think the general idea is sound - prototype quickly with an LLM and then fine-tune with an experienced hand.

# [A Survey: Collaborative Hardware and Software Design in the Era of Large Language Models](https://doi.org/10.1109/MCAS.2024.3476008)

While it may be unsubstantial from the perspective of technical material, from the onset this paper feels like to was writen by an LLM (and a quick paste of its content into gptzero.me gives a 100% likelihood of being written by AI). I understand that the science and engineering may still sound, however it does not instill a sense of academic authority to me.

In the abstract the authors state "Unlike traditional deep learning systems, LLMs require unique optimization strategies for training and inference" - it is unclear how the optimization strategies for LLMs widely differ from other deep learning techniques in this regard. Most deep learning models require fairly unique optimization strategies and LLMs are not somehow *more unique* than others.

In the introduction the authors state "LLMs also offer unique opportunities for improved efficiencies. Unlike CNNs, which employ diverse operators, LLMs have similar architectures." It is unclear what the authors mean here. LLMs have similar architectures to what? How does that relate to "unique oppurtunities for improved efficiences" ?

What follows is a clear overview / survey of modern LLM-related machine learning techniques, optimization strategies, adjacent problem / solution descriptions, and other associated computational and algorithmic strategies.

Side-note: "sparsification in LLMs, through techniques such as weight pruning and sparse attention, enhances efficiency and reduces computational complexity." - This is highly relevant to our paper on coarse-graining spiking reservoirs.

Overall, I find the concluding proposal of the need for developing specialized hardware for LLM-centric computing to be well supported by technologies described in the survey.

# [Hardware/software co-design](https://doi.org/10.1109/5.558708)




