# [Designing Silicon Brains Using LLM: Leveraging ChatGPT for Automated Descriptions of a Spiking Neuron Array](https://arxiv.org/abs/2402.10920)

While they were able to get a functioning spiking neural network chipset/architecture designed in verilog with the use of an LLM, in general I found several issues with the general process of using an LLM for this project:
    
    - First, it is clear that the authors had significant experience with verilog as they noticed several minor issues with the code that the LLM generated that would not have been obvious to one without such experience. In other words, while the LLM may have been able to generate *some* verilog code that looked reasonable from the beginning, it *did not* generate usable code without repeated bug-hunting and reprompting from the experienced engineers. Accordingly, I do not believe using LLMs in this manner to generate verilog, without the subject matter expertise to personally verify, is feasible at this point in a professional / production application.
    - Second, I found the final model they did create to be quite small, just a handful of neurons. I find it unlikely that such a model could train and perform any sort of reasonable benchmarks / tasks. I would have built a much larger model (at least by an order of magnitude) in order to test the real-world feasibility of such a chip.

Overall, I think the general idea is sound - prototype quickly with an LLM and then fine-tune with an experienced hand.

# [A Survey: Collaborative Hardware and Software Design in the Era of Large Language Models](https://doi.org/10.1109/MCAS.2024.3476008)




# [Hardware/software co-design](https://doi.org/10.1109/5.558708)



