# Challenge 4

Prompt:
> Can you write a verilog module for a spiking leaky integrate and fire neuron? Please include a multibit current input and a refractory period.

Response:
> Sure! Here's a Verilog module for a Spiking Leaky Integrate-and-Fire (LIF) neuron that includes:

> A multi-bit current input (e.g., 8-bit).

> Leaky integration of the membrane potential.

> A threshold for spiking.

> A refractory period during which the neuron cannot fire.

> Basic reset behavior after spiking.

> ✅ Features
> clk, rst: Clock and reset signals.

> input_current: Signed current input (e.g., 8 bits).

> spike: Output spike pulse (1-cycle high).

> V_mem: Internal membrane potential.

> refractory: Time during which neuron ignores input and doesn’t integrate.

> 🔧 Parameters
> You can tune these easily:

> WIDTH: Bit width for membrane potential.

> THRESHOLD: Value at which a spike occurs.

> DECAY: Leak term per time step.

> REF_PERIOD: Length of the refractory period in clock cycles.

> 📦 Verilog Code

```
module lif_neuron #(
    parameter WIDTH = 16,               // Membrane potential width
    parameter THRESHOLD = 100,          // Spike threshold
    parameter DECAY = 1,                // Leak per time step
    parameter REF_PERIOD = 10           // Refractory period length
)(
    input wire clk,
    input wire rst,
    input wire signed [7:0] input_current,
    output reg spike
);

    reg signed [WIDTH-1:0] V_mem = 0;
    reg [$clog2(REF_PERIOD+1)-1:0] ref_count = 0;

    wire in_refractory = (ref_count != 0);

    always @(posedge clk or posedge rst) begin
        if (rst) begin
            V_mem <= 0;
            spike <= 0;
            ref_count <= 0;
        end else begin
            if (in_refractory) begin
                // Count down refractory period
                ref_count <= ref_count - 1;
                spike <= 0;
            end else begin
                // Integrate input current and apply decay
                V_mem <= V_mem + input_current - DECAY;

                if (V_mem >= THRESHOLD) begin
                    spike <= 1;
                    V_mem <= 0;
                    ref_count <= REF_PERIOD;
                end else begin
                    spike <= 0;
                end
            end
        end
    end
endmodule
```

> 🧠 Behavior Summary
> Each clock cycle:

> If not in refractory, neuron integrates the input and leaks.

> If membrane potential exceeds THRESHOLD, it fires (spike = 1) and resets.

> After firing, it enters a refractory period during which it ignores input.

> Uses signed arithmetic so you can apply inhibitory/excitatory current.

> Would you like to extend this to support:

> Multiple neurons in a single module?

> Synaptic weights?

> STDP learning logic?

> Let me know how you’d like to build it up!
