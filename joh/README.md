# 4-Bit Johnson Counter using Verilog

## Project Overview

This project implements a **4-bit Johnson Counter** using Verilog HDL.

A Johnson Counter, also called a **Twisted Ring Counter**, is a shift register in which the inverted output of the last flip-flop is connected to the input of the first flip-flop.

For an N-bit Johnson Counter, the counter produces **2N unique states**.

For a 4-bit Johnson Counter:

**Number of states = 2 × 4 = 8**

## Specifications

| Parameter        | Value           |
| ---------------- | --------------- |
| Counter Type     | Johnson Counter |
| Number of Bits   | 4               |
| Number of States | 8               |
| Clock            | Synchronous     |
| Reset            | Active High     |
| HDL              | Verilog         |

## Block Diagram

```text
                  +-----+     +-----+     +-----+     +-----+
                  |     |     |     |     |     |     |     |
        +-------->| FF0 |---->| FF1 |---->| FF2 |---->| FF3 |
        |         |     |     |     |     |     |     |     |
        |         +-----+     +-----+     +-----+     +-----+
        |                                                |
        |                                                |
        +------------------- NOT <-----------------------+
```

The inverted output of the last flip-flop is fed back to the first flip-flop.

## Working Principle

The counter starts from:

```text
0000
```

The inverted value of the last bit is shifted into the first position on each rising edge of the clock.

The 4-bit Johnson Counter follows this sequence:

```text
0000
0001
0011
0111
1111
1110
1100
1000
0000
```

After eight states, the sequence repeats.

## State Table

| Clock | Q3 | Q2 | Q1 | Q0 |
| ----: | -: | -: | -: | -: |
| Reset |  0 |  0 |  0 |  0 |
|     1 |  0 |  0 |  0 |  1 |
|     2 |  0 |  0 |  1 |  1 |
|     3 |  0 |  1 |  1 |  1 |
|     4 |  1 |  1 |  1 |  1 |
|     5 |  1 |  1 |  1 |  0 |
|     6 |  1 |  1 |  0 |  0 |
|     7 |  1 |  0 |  0 |  0 |
|     8 |  0 |  0 |  0 |  0 |

## Files in This Repository

```text
Johnson-Counter-Verilog/
│
├── README.md
├── johnson_counter.v
├── johnson_counter_tb.v
└── simulation/
    └── waveform.png
```

### `johnson_counter.v`

Contains the Verilog RTL implementation of the 4-bit Johnson Counter.

### `johnson_counter_tb.v`

Contains the testbench used to verify all eight counter states.

### `simulation/waveform.png`

Contains the simulation waveform showing the counter sequence.

## Simulation

The testbench first applies the reset signal and initializes the counter to:

```text
0000
```

After reset is released, the counter follows:

```text
0000 → 0001 → 0011 → 0111
→ 1111 → 1110 → 1100 → 1000
→ 0000
```

This confirms that the Johnson Counter is operating correctly.

## Tools Used

* Verilog HDL
* Icarus Verilog
* GTKWave
* GitHub

## Simulation Commands

### Compile

```bash
iverilog -o johnson_counter_sim johnson_counter.v johnson_counter_tb.v
```

### Run

```bash
vvp johnson_counter_sim
```

### View Waveform

```bash
gtkwave johnson_counter.vcd
```

## Applications

Johnson Counters are used in:

* Sequence generators
* Timing circuits
* Frequency division
* Digital control systems
* Counter circuits
* LED sequencing
* State machines
* VLSI digital systems

## Advantages

* Simple hardware implementation
* Produces 2N states using N flip-flops
* Easy state decoding
* Useful for timing and sequence generation
* Suitable for digital control applications

## Conclusion

The 4-bit Johnson Counter was successfully designed and verified using Verilog HDL. The simulation confirms that the counter produces all eight expected states and repeats the sequence correctly.
