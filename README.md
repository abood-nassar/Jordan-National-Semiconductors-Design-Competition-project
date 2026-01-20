# 🏆 Jordan National Semiconductors Design Competition (JOSDC)
## MIPS Processor Design – Verilog

This repository contains our submission for the **Jordan National Semiconductors Design Competition (JOSDC)**.
The project focuses on the **design, implementation, and verification of multiple MIPS processor architectures** using **Verilog HDL**.

---

## 🎯 Project Overview

The goal of this project is to explore and compare different processor architectures by implementing:

- Single-Cycle MIPS Processor
- Pipelined MIPS Processor
- Superscalar MIPS Processor

All designs strictly follow the **MIPS ISA specification** and are verified through simulation and testing.

---

## 🧠 Implemented Architectures

### 🔹 Single-Cycle Processor
- Executes each instruction in one clock cycle
- Simple datapath and control logic
- Used as a baseline for performance comparison

### 🔹 Pipelined Processor with Branch Prediction
- Classic 5-stage MIPS pipeline (IF, ID, EX, MEM, WB)
- Increased instruction throughput
- Includes **hazard detection and forwarding**

### 🔹 Superscalar Processor with Branch Prediction
- Supports issuing multiple instructions per cycle
- Dual-issue datapath
- Instruction scheduling and dependency handling

---

## 🌿 Branch Prediction

- Implemented a **2-bit dynamic branch predictor**
- Reduces control hazards in the pipelined design
- Improves overall performance and IPC

---

## 🛠️ Technologies Used

- **Verilog HDL**
- Digital Logic Design
- Computer Architecture
- MIPS ISA
- Simulation & Verification
