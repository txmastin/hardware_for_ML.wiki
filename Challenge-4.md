# Challenge 4

## Prompt:
> Can you write a verilog module for a spiking leaky integrate and fire neuron? Please include a multibit current input and a refractory period.

## Response:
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


## Prompt:
> How can I test that this is working correctly?

## Response:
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

## Prompt:
> Now that we have a working neuron, can you create a new module that instantiates a network of neurons with 2 layers in a fully connected fashion? Please connect them with programmable synapses.

## Response:

Absolutely! Let's build a **modular 2-layer spiking neural network in Verilog**, where:

---

### 🧠 Design Goals:
- Each **neuron is a LIF neuron** (your existing module).
- You have **2 layers**: Layer 0 (input) and Layer 1 (output).
- **Fully connected**: Each neuron in Layer 0 connects to every neuron in Layer 1.
- Synapses are **programmable weights** (stored in a 2D register array).
- Neurons integrate input based on the weighted sum of presynaptic spikes.

---

### 🧩 Assumptions (tweak as needed):
- `N_INPUT = 4` neurons in Layer 0.
- `N_OUTPUT = 3` neurons in Layer 1.
- 8-bit signed weights for synapses.
- Each layer clocks independently from the global tick.
- Synaptic integration is handled externally (no delays or synaptic dynamics).

---

### 📦 Verilog: `spiking_network.v`

```verilog
module spiking_network #(
    parameter N_INPUT = 4,
    parameter N_OUTPUT = 3,
    parameter WEIGHT_WIDTH = 8,
    parameter CURRENT_WIDTH = 8
)(
    input wire clk,
    input wire rst,
    input wire signed [CURRENT_WIDTH-1:0] input_current [N_INPUT-1:0],
    output wire output_spikes [N_OUTPUT-1:0]
);

    // === Internal spike wires ===
    wire input_spikes [N_INPUT-1:0];
    wire signed [CURRENT_WIDTH-1:0] layer1_current [N_OUTPUT-1:0];

    // === Synaptic weight matrix: Layer0 -> Layer1 ===
    reg signed [WEIGHT_WIDTH-1:0] synapse [0:N_OUTPUT-1][0:N_INPUT-1];

    // === Instantiate input neurons ===
    genvar i;
    generate
        for (i = 0; i < N_INPUT; i = i + 1) begin : input_neurons
            lif_neuron input_neuron_inst (
                .clk(clk),
                .rst(rst),
                .input_current(input_current[i]),
                .spike(input_spikes[i])
            );
        end
    endgenerate

    // === Weighted sum of input spikes ===
    integer j, k;
    always @(*) begin
        for (j = 0; j < N_OUTPUT; j = j + 1) begin
            layer1_current[j] = 0;
            for (k = 0; k < N_INPUT; k = k + 1) begin
                if (input_spikes[k])
                    layer1_current[j] = layer1_current[j] + synapse[j][k];
            end
        end
    end

    // === Instantiate output neurons ===
    generate
        for (j = 0; j < N_OUTPUT; j = j + 1) begin : output_neurons
            lif_neuron output_neuron_inst (
                .clk(clk),
                .rst(rst),
                .input_current(layer1_current[j]),
                .spike(output_spikes[j])
            );
        end
    endgenerate

    // === Example: initialize synapses manually ===
    initial begin
        // Synapse[i][j] is weight from input j to output i
        synapse[0][0] = 5; synapse[0][1] = -3; synapse[0][2] = 2; synapse[0][3] = 1;
        synapse[1][0] = -2; synapse[1][1] = 4; synapse[1][2] = 3; synapse[1][3] = -1;
        synapse[2][0] = 1; synapse[2][1] = 1; synapse[2][2] = 1; synapse[2][3] = 1;
    end

endmodule
```

---

### ✅ Recap

- **Input neurons** receive direct external current.
- **Synapses** fire when input spikes occur; they contribute their weights to the summed input current of each output neuron.
- You can **reprogram synapses** during runtime or at initialization.
- Each output neuron acts independently, but is influenced by all input spikes.

---

### 📦 Dependencies

Make sure you have the `lif_neuron.v` module available in the same directory or project.

---

### ➕ Next Steps (Optional)
Would you like to:
- Add a 3rd layer or output readout?
- Add STDP or learning rules?
- Allow synapse reprogramming via a bus or control port?

Let me know how you want to grow it!

## Prompt:
> How can I be sure this works?

## Response:

Great follow-up! To **verify that this network works**, you'll want to **write a testbench** that:

1. Applies known currents to the input neurons.
2. Checks that the correct spikes happen at the right time.
3. Confirms that the weighted sum of spikes results in correct input currents to the output neurons.
4. Confirms that the output neurons spike as expected.

---

### ✅ Step-by-Step Testing Plan

---

#### 🧪 Step 1: Write a Testbench
We'll simulate the entire network with test inputs and observe the outputs.

```verilog
`timescale 1ns/1ps

module tb_spiking_network;

    parameter N_INPUT = 4;
    parameter N_OUTPUT = 3;
    parameter CYCLE = 10;

    reg clk;
    reg rst;
    reg signed [7:0] input_current [N_INPUT-1:0];
    wire output_spikes [N_OUTPUT-1:0];

    // Instantiate the network
    spiking_network #(
        .N_INPUT(N_INPUT),
        .N_OUTPUT(N_OUTPUT)
    ) net (
        .clk(clk),
        .rst(rst),
        .input_current(input_current),
        .output_spikes(output_spikes)
    );

    // Clock generation
    always #(CYCLE/2) clk = ~clk;

    integer t;
    initial begin
        $dumpfile("spiking_network.vcd");
        $dumpvars(0, tb_spiking_network);

        // Initialize
        clk = 0;
        rst = 1;
        for (t = 0; t < N_INPUT; t = t + 1)
            input_current[t] = 0;

        #CYCLE;
        rst = 0;

        // === Apply a current strong enough to cause spikes in some input neurons ===
        input_current[0] = 20; // should integrate and spike
        input_current[1] = 0;
        input_current[2] = 10;
        input_current[3] = 0;

        // Run for several cycles to allow spikes to propagate
        repeat (20) begin
            #CYCLE;
        end

        // Turn off current to test decay and stop firing
        input_current[0] = 0;
        input_current[2] = 0;

        repeat (20) begin
            #CYCLE;
        end

        $display("Test complete.");
        $finish;
    end
endmodule
```

---

#### 🔎 Step 2: Simulate and Observe

Use **Icarus Verilog** and **GTKWave**:

```bash
iverilog -o sim.out lif_neuron.v spiking_network.v tb_spiking_network.v
vvp sim.out
gtkwave spiking_network.vcd
```

---

#### 👀 Step 3: Inspect in GTKWave

- Watch **input spikes** (from input neurons).
- Watch **output spikes** (from output neurons).
- Confirm whether output neurons spike when the correct sum of input spikes is received.
- You can also temporarily **add `V_mem` as an output** in the LIF neuron to observe membrane dynamics.

---

#### 🧰 Debug Tip: Add Internal Signals for Visibility

In `lif_neuron.v`, you can temporarily make `V_mem` and `ref_count` outputs:

```verilog
output reg signed [WIDTH-1:0] V_mem,
output reg [$clog2(REF_PERIOD+1)-1:0] ref_count,
```

Or just `$dumpvars` on internal modules selectively to trace their state in the waveform.

---

Would you like me to add a `V_mem` trace or a version of the testbench that prints spike timing in the terminal instead of GTKWave?

## Prompt:
> We have an error:
```
xenos > challenge_4 > iverilog -o sim.out lif_neuron.v spiking_network.v tb_spiking_network.v
spiking_network.v:47: error: genvar is missing for generate "loop" variable 'j'.
1 error(s) during elaboration.
```

## Response:

Good catch — and thank you for pasting the full error.

The issue is that in Verilog-2001 and newer, when using `generate` blocks with loop indices (like `i` or `j`), those loop variables must be explicitly declared with `genvar`. In our `spiking_network.v` file, we forgot to declare `genvar j;` before using it in the second `generate` loop for the output neurons.

---

### ✅ Fix

Add this line **before** the second `generate` block:

```verilog
genvar j;
```

Here's the corrected section:

```verilog
// === Instantiate input neurons ===
genvar i;
generate
    for (i = 0; i < N_INPUT; i = i + 1) begin : input_neurons
        lif_neuron input_neuron_inst (
            .clk(clk),
            .rst(rst),
            .input_current(input_current[i]),
            .spike(input_spikes[i])
        );
    end
endgenerate

// === Instantiate output neurons ===
genvar j;
generate
    for (j = 0; j < N_OUTPUT; j = j + 1) begin : output_neurons
        lif_neuron output_neuron_inst (
            .clk(clk),
            .rst(rst),
            .input_current(layer1_current[j]),
            .spike(output_spikes[j])
        );
    end
endgenerate
```

This should clear the error during elaboration.

---

Let me know if you'd like to bundle all of this into a self-contained simulation folder or a Makefile for easy testing.


## After some issues with getting it to run, I had it review some error messages

## Prompt
> xenos > challenge_4 > vim spiking_network.v
> spiking_network.v:37: error: layer1_current[jj] is not a valid l-value in tb_spiking_network.net.
> spiking_network.v:15:      : layer1_current[jj] is declared here as wire.
> spiking_network.v:40: error: layer1_current[jj] is not a valid l-value in tb_spiking_network.net.
> spiking_network.v:15:      : layer1_current[jj] is declared here as wire.
> spiking_network.v:9: error: Ports cannot be unpacked arrays. Try enabling SystemVerilog support.
> spiking_network.v:10: error: Ports cannot be unpacked arrays. Try enabling SystemVerilog support.
> 4 error(s) during elaboration.
> xenos > challenge_4 >

## Response:
Perfect — this is a super helpful error message, and you're **very close** to having a working simulation. Let's walk through and fix each issue cleanly:

---

## ❌ Errors Summary

### 1. **`layer1_current[jj]` is not a valid l-value**
- This happens because `layer1_current` is declared as a `**wire**`, but you're trying to assign to it in an `always` block — which only works for `**reg**`.

### 2. **"Ports cannot be unpacked arrays"**
- Verilog **does not allow passing 1D arrays as ports directly** (e.g., `input_current[N_INPUT-1:0]`) unless you're using **SystemVerilog**, which Icarus Verilog doesn’t default to.

---

## ✅ Fixes (step-by-step)

---

### 🔧 1. Change `wire` to `reg` for `layer1_current`

Find this:

```verilog
wire signed [CURRENT_WIDTH-1:0] layer1_current [N_OUTPUT-1:0];
```

Replace it with:

```verilog
reg signed [CURRENT_WIDTH-1:0] layer1_current [0:N_OUTPUT-1];
```

This allows you to assign to it in the `always @(*)` block.

---

### 🔧 2. Flatten Array Ports (for Verilog-2005 compatibility)

Verilog-2005 (default in most tools) **does not allow array ports**. Instead, pass them as **packed buses**. You’ll need to **flatten the input and output ports**, like this:

#### In `spiking_network.v`:
Replace:
```verilog
input wire signed [CURRENT_WIDTH-1:0] input_current [N_INPUT-1:0],
output wire output_spikes [N_OUTPUT-1:0]
```

With:
```verilog
input wire signed [CURRENT_WIDTH-1:0] input_current_0,
input wire signed [CURRENT_WIDTH-1:0] input_current_1,
input wire signed [CURRENT_WIDTH-1:0] input_current_2,
input wire signed [CURRENT_WIDTH-1:0] input_current_3,
output wire output_spikes_0,
output wire output_spikes_1,
output wire output_spikes_2
```

Or (for automation), declare:
```verilog
input wire [N_INPUT*CURRENT_WIDTH-1:0] input_current_flat,
output wire [N_OUTPUT-1:0] output_spikes_flat
```

...and unpack them inside the module.

But for now, since you're just trying to test it — the **simplest fix** is to unroll them manually like above.

---

### 🔧 3. Update Testbench to Match Flattened Ports

In `tb_spiking_network.v`, instead of:
```verilog
input_current[i] = ...
```

You’ll now do:
```verilog
net.input_current_0 = 20;
net.input_current_1 = 0;
net.input_current_2 = 10;
net.input_current_3 = 0;
```

And access the outputs similarly:
```verilog
$display("Output spike 0: %b", net.output_spikes_0);
```

---

## ✅ Optional: Use SystemVerilog Instead

If you're okay with it, **you could enable SystemVerilog** in Icarus:

```bash
iverilog -g2012 -o sim.out lif_neuron.v spiking_network.v tb_spiking_network.v
```

This allows **unpacked arrays as ports** and is much cleaner. If you're using GTKWave and Icarus locally and just want it to work: **this is the fastest fix**.

---

Would you prefer to:
- Flatten everything manually (pure Verilog-2005)?
- Use `-g2012` and keep clean array ports?

I can provide either version depending on your preference.


