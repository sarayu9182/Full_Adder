# Full Subtractor

## 📌 Overview
This repository contains the **Verilog implementation** of a **Full Subtractor** designed and simulated using **Xilinx Vivado 2025.1**.

A Full Subtractor is a combinational logic circuit that performs subtraction of three input bits: 
- **A** (Minuend)
- **B** (Subtrahend)  
- **Bin** (Borrow-in)

It produces two outputs:
- **Diff** (Difference)
- **Bout** (Borrow-out)

---

## 📋 Table of Contents
- [Truth Table](#truth-table)
- [Logic Equations](#logic-equations)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Simulation Results](#simulation-results)
- [Technologies Used](#technologies-used)
- [Author](#author)

---

## 📊 Truth Table

| A | B | Bin | Diff | Bout |
|---|---|-----|------|------|
| 0 | 0 | 0   | 0    | 0    |
| 0 | 0 | 1   | 1    | 1    |
| 0 | 1 | 0   | 1    | 1    |
| 0 | 1 | 1   | 0    | 1    |
| 1 | 0 | 0   | 1    | 0    |
| 1 | 0 | 1   | 0    | 0    |
| 1 | 1 | 0   | 0    | 0    |
| 1 | 1 | 1   | 1    | 1    |

---

## ⚙️ Logic Equations
