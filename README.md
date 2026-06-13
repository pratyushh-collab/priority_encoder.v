# 2-Bit Priority Encoder with Self-Checking Testbench

## Project Overview
This repository contains a 4-to-2 Priority Encoder modeled in Verilog HDL using dataflow structures. It accepts a 4-bit request vector (`req`) and outputs a 2-bit binary code representing the highest-priority active bit (where Bit 3 has the highest priority and Bit 0 has the lowest). A `valid` bit indicates whether any requests are active.

## Verification Strategy
As part of my Design Verification (DV) training, I designed and implemented a **self-checking testbench** to fully verify the design's functionality. 

Key verification highlights include:
- **Sequential Stimulus Application:** Consolidated testing into a single `initial` block to completely eliminate Time-0 race conditions.
- **Automated Response Checking:** Replaced manual waveform analysis with dynamic `if-else` checking blocks using `$display` format specifiers (`%b`) to report `SUCCESS` or `FAIL` directly to the simulation log.
- **Corner-Case Coverage:** Validated idle state (`4'b0000`), multiple active bits triggering the highest priority logic (`4'b1110`), and lower-bit priorities (`4'b0011`).

## Directory Structure
- `priority_encoder_2bit.v` : Hardware design block (DUT)
- `tb_priority_encoder_2bit.v` : Self-checking testbench simulation file
