# 6T SRAM Cell Design and Simulation

## 1. Overview

This folder contains the design and simulation of a conventional 6T SRAM cell using Cadence Virtuoso in 45 nm GPDK technology.

## 2. 6T SRAM Cell Structure

The 6T SRAM cell consists of six MOS transistors:

- Two PMOS transistors
- Two NMOS transistors
- Two Access NMOS transistors

It uses two cross-coupled inverters to store one bit of data.

## 3. SRAM Cell Operations

### 3.1 Hold Operation

When the Word Line (WL) is LOW, the access transistors remain OFF and the stored data is retained.

### 3.2 Read Operation

During the read operation, WL is HIGH and the stored data is sensed through the Bit Line (BL) and Bit Line Bar (BLB).

### 3.3 Write Operation

During the write operation, WL is HIGH and the input data is applied through BL and BLB to update the stored bit.

## 4. Design Diagrams

### 6T SRAM Cell Schematic
![6T SRAM Cell](Schematic/6T_SRAM_Cell.png)

### 6T SRAM Cell Symbol
![6T SRAM Symbol](Schematic/6T_SRAM_Symbol.png)

### 6T SRAM Testbench
![6T SRAM Testbench](Testbench/6T_SRAM_Testbench.png)

## 5. Simulation Results

### Hold Operation
![Hold Operation](Waveforms/Hold_Operation.png)

### Read Operation
![Read Operation](Waveforms/Read_Operation.png)

### Write Operation
![Write Operation](Waveforms/Write_Operation.png)

## 6. Tools and Technology

- Cadence Virtuoso
- Cadence Spectre Simulator
- 45 nm GPDK Technology

## 7. Project Information

This design is part of an 8×8 SRAM comparative performance analysis using 6T, 9T, and 12T SRAM cell architectures.
