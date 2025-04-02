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


Prompt:
> How can I test that this is working correctly?

Response:
> Great question! You can write a testbench in Verilog to simulate the neuron’s behavior and verify that:
>
> It integrates current correctly over time.
> 
> It spikes when V_mem reaches THRESHOLD.
> 
> It enters and stays in refractory for the correct number of cycles.
> 
> It ignores input during the refractory period.
> 
> It resets correctly on rst.
> 
> ✅ Example Testbench
> Here's a simple Verilog testbench to exercise the LIF neuron module:

```
`timescale 1ns/1ps

module tb_lif_neuron;

    // Parameters
    parameter WIDTH = 16;
    parameter THRESHOLD = 20;
    parameter DECAY = 1;
    parameter REF_PERIOD = 5;

    // Signals
    reg clk;
    reg rst;
    reg signed [7:0] input_current;
    wire spike;

    // Instantiate neuron
    lif_neuron #(
        .WIDTH(WIDTH),
        .THRESHOLD(THRESHOLD),
        .DECAY(DECAY),
        .REF_PERIOD(REF_PERIOD)
    ) neuron (
        .clk(clk),
        .rst(rst),
        .input_current(input_current),
        .spike(spike)
    );

    // Clock generation
    always #5 clk = ~clk;  // 100 MHz clock

    initial begin
        $display("Starting LIF neuron test...");
        $dumpfile("lif_neuron.vcd");
        $dumpvars(0, tb_lif_neuron);

        // Initialize
        clk = 0;
        rst = 1;
        input_current = 0;
        #10;

        // Release reset
        rst = 0;
        input_current = 5;

        // Run enough time to reach threshold and spike
        repeat (10) begin
            #10;
        end

        // After spike, input still applied, should ignore input during ref
        repeat (10) begin
            #10;
        end

        // Apply negative current (inhibition)
        input_current = -5;
        repeat (5) begin
            #10;
        end

        // Apply a large positive current for fast spike
        input_current = 25;
        repeat (5) begin
            #10;
        end

        $display("Test complete.");
        $finish;
    end
endmodule
```
>
> 🔍 What to Look For in the Waveform (in GTKWave or similar)
> Membrane potential V_mem increases by 5 – 1 = 4 every cycle.
>
> When V_mem reaches 20, neuron spikes and V_mem resets.
>
> spike goes high for 1 cycle.
>
> During the next 5 cycles (REF_PERIOD), V_mem stays 0 despite ongoing input.
>
> After refractory, neuron integrates again.
>
> You can test inhibition and large excitation too.
