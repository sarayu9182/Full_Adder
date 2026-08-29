# Full Adder

## Overview

This repository contains the **Verilog implementation of a 1-bit Full Adder** designed and simulated using **Xilinx Vivado**.

A Full Adder is a combinational digital circuit that performs the addition of three 1-bit binary inputs: **A, B, and Cin**. It produces two outputs: **Sum** and **Carry-Out (Cout)**.

## Inputs

- **A** – First binary input
- **B** – Second binary input
- **Cin** – Carry input from the previous stage

## Outputs

- **Sum** – Result of binary addition
- **Cout** – Carry generated for the next stage

## Boolean Expressions

### Sum

```text
Sum = A ⊕ B ⊕ Cin
