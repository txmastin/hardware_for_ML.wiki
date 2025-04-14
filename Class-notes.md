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

- Co-design is designing software and hardware together, rather than doing one or the other in a vacuum.

# Week 3


