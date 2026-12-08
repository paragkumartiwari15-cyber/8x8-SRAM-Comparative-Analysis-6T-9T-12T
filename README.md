# ⚡ 8×8 SRAM Array: 6T vs 9T vs 12T

\<h3 align="center">Design and Comparative Performance Analysis of SRAM Cell Architectures\</h3>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Technology-45nm%20GPDK-blue?style=for-the-badge](https://img.shields.io/badge/Technology-45nm%20GPDK-blue?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Memory-8×8%20(64%20Bit)-success?style=for-the-badge](https://img.shields.io/badge/Memory-8×8%20\(64%20Bit\)-success?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Design-Cadence%20Virtuoso-orange?style=for-the-badge](https://img.shields.io/badge/Design-Cadence%20Virtuoso-orange?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Simulation-Spectre-purple?style=for-the-badge](https://img.shields.io/badge/Simulation-Spectre-purple?style=for-the-badge)" />
\</p>

\<p align="center">
&#x20; \<b>Cadence Virtuoso | Spectre | OriginPro\</b>
\</p>

---

## 📌 Project Overview

This project focuses on the transistor-level design, simulation, and comparative performance analysis of three different SRAM cell architectures: **6T, 9T, and 12T SRAM** using 45 nm GPDK technology.

The project involves designing individual SRAM bit-cells and integrating them into an **8×8 SRAM array capable of storing 64 bits of data**.

The memory architecture includes essential peripheral circuits such as a 3-to-8 row decoder, precharge circuit, write driver, and latch-type sense amplifier.

The performance of all three SRAM architectures is evaluated based on **Static Noise Margin (SNM), write margin, read/write delay, power consumption, leakage power, and energy consumption**.

## 🎯 Project Objectives

- Design and simulate **6T, 9T, and 12T SRAM bit-cell architectures**.
- Develop and verify **8×8 SRAM arrays (64-bit memory)**.
- Design peripheral circuits required for SRAM operation.
- Verify hold, read, and write operations through transient simulations.
- Evaluate SRAM performance under different supply voltages.
- Compare stability, speed, power, leakage, and energy consumption.
- Analyse the advantages and trade-offs of different SRAM architectures.

---

## 🧩 SRAM Cell Architectures

### 🔵 1. 6T SRAM Cell

The conventional 6-transistor SRAM cell consists of two cross-coupled inverters and two access transistors.

**Key Features:**

- Compact circuit architecture.
- Fast read operation.
- Low leakage power.
- Lower read stability compared with 9T and 12T.

### 🟢 2. 9T SRAM Cell

The 9T SRAM architecture uses a separate read path to reduce the disturbance of internal storage nodes during read operations.

**Key Features:**

- Improved read stability.
- Decoupled read operation.
- Better read SNM than conventional 6T SRAM.
- Higher transistor count and leakage than 6T.

### 🟣 3. 12T SRAM Cell

The 12T SRAM architecture uses separate write and differential read paths to improve memory stability and write performance.

**Key Features:**

- High read stability.
- Improved write margin.
- Differential read operation.
- Higher transistor count and power consumption.

---

## 🏗️ SRAM Array Architecture

Each SRAM architecture is organised into an **8×8 memory array containing 64 individual SRAM cells**.

The design includes the following peripheral circuits:

| **Peripheral Circuit** | **Function**                                       |
| :--------------------- | :------------------------------------------------- |
| 3-to-8 Row Decoder     | Selects one of eight memory rows                   |
| Precharge Circuit      | Precharges bit-lines before read operations        |
| Write Driver           | Writes input data into selected memory cells       |
| Sense Amplifier        | Detects and amplifies bit-line voltage differences |

\<p align="center">
&#x20; \<img width="90%" alt="SRAM Peripheral Circuits" src="[https://github.com/user-attachments/assets/7eb8a93b-9bc1-43f7-9baa-56ef6b1e6ab5](https://github.com/user-attachments/assets/7eb8a93b-9bc1-43f7-9baa-56ef6b1e6ab5)" />
\</p>

---

## 📊 Simulation Results and Performance Analysis

The following results represent the single-cell comparison at **VDD = 1.1 V**.

### 📈 Single-Cell Performance Comparison

| **Parameter**      | **6T** | **9T** | **12T** |
| :----------------- | -----: | -----: | ------: |
| Hold SNM (mV)      |    448 |    444 |     456 |
| Read SNM (mV)      |    264 |    428 |     439 |
| Write Margin (mV)  |    428 |    421 |     481 |
| Read Delay (ps)    |     33 |     39 |      40 |
| Write Delay (ps)   |     15 |     17 |      13 |
| Leakage Power (nW) |     45 |     65 |      85 |
| Read Power (µW)    |    3.2 |    3.6 |     4.1 |
| Write Power (µW)   |    2.8 |    3.1 |     3.5 |
| Read Energy (fJ)   | 0.1056 | 0.1404 |   0.164 |
| Write Energy (fJ)  |  0.042 | 0.0527 |  0.0455 |

### 📉 8×8 SRAM Array Performance at VDD = 1.1 V

| **Parameter**           | **6T** | **9T** | **12T** |
| :---------------------- | -----: | -----: | ------: |
| Average Read Delay (ps) |  34.18 |  40.36 |   41.40 |
| Total Read Energy (fJ)  |  7.247 |  9.626 |  11.247 |
| Hold Leakage (µW)       |   2.88 |   4.16 |    5.44 |

\<p align="center">
&#x20; \<img width="90%" alt="Simulation Results and Performance Analysis" src="[https://github.com/user-attachments/assets/4a5250c6-be22-4a1f-8a60-230cef3a0bab](https://github.com/user-attachments/assets/4a5250c6-be22-4a1f-8a60-230cef3a0bab)" />
\</p>

### 🔍 Key Performance Observations

- **6T SRAM:** Achieves the fastest read operation and lowest leakage power.
- **9T SRAM:** Provides improved read stability through a separate read path.
- **12T SRAM:** Achieves the highest read SNM and write margin, along with the fastest write operation.
- Increasing transistor count improves certain stability parameters but introduces additional power and area trade-offs.

---

## 🔬 Design Methodology

The project follows these major design and simulation stages:

1. Transistor-level schematic design of 6T, 9T, and 12T SRAM cells.
2. Symbol creation and testbench development.
3. Verification of hold, read, and write operations.
4. Design of peripheral circuits.
5. Integration of 8×8 SRAM arrays.
6. DC and transient simulations using Spectre.
7. Extraction of SNM, power, delay, and energy parameters.
8. Graph generation and comparative performance analysis using OriginPro.

---

## 🖥️ Tools and Technologies Used

| **Tool / Technology** | **Application**                             |
| :-------------------- | :------------------------------------------ |
| Cadence Virtuoso      | Schematic design and circuit implementation |
| Cadence Spectre       | DC and transient simulation                 |
| 45 nm GPDK            | CMOS transistor technology                  |
| OriginPro             | Performance graphs and comparative analysis |

---

## 📁 Project Repository Structure

```text
8x8-SRAM-Comparison/
│
├── README.md
├── SRAM_readme(1).pdf
│
├── 01_6T_SRAM/
│   ├── Schematic/
│   ├── Testbench/
│   └── Waveforms/
│
├── 02_9T_SRAM/
│   ├── Schematic/
│   ├── Testbench/
│   └── Waveforms/
│
├── 03_12T_SRAM/
│   ├── Schematic/
│   ├── Testbench/
│   └── Waveforms/
│
├── 04_Peripheral_Circuits/
│   ├── Row_Decoder/
│   ├── Precharge_Circuit/
│   ├── Write_Driver/
│   └── Sense_Amplifier/
│
├── 05_SRAM_Arrays/
│   ├── 6T_Array/
│   ├── 9T_Array/
│   └── 12T_Array/
│
└── 06_Performance_Analysis/
    ├── SNM/
    ├── Power/
    ├── Delay/
    └── Energy/
```

---

## 📄 Project Documentation

The complete project documentation includes SRAM cell schematics, testbench configurations, simulation waveforms, peripheral circuit designs, array architectures, performance graphs, and comparative results.

📘 [**View Complete SRAM Project Report (PDF)**](./SRAM_readme%281%29.pdf)

---

## ⚠️ Scope and Limitations

- Results are based on pre-layout simulations and calculations.
- Some energy and array-level performance values include calculated results.
- Certain 9T and 12T array-level figures are estimated using scaling ratios.
- Physical layout, DRC, LVS, parasitic extraction, PVT corner analysis, and Monte Carlo analysis are not included.

---

## 🚀 Future Scope

- Physical layout implementation of all SRAM architectures.
- Design Rule Check (DRC) and Layout Versus Schematic (LVS) verification.
- Post-layout simulation and parasitic extraction.
- PVT corner and Monte Carlo analysis.
- Transistor sizing optimisation.
- Extension to larger memory architectures such as 16×16 and 32×32 SRAM arrays.

---

## 👨‍💻 Project Information

| **Detail**    | **Information**                                               |
| :------------ | :------------------------------------------------------------ |
| Project Title | Design and Comparative Performance Analysis of 8×8 SRAM Array |
| Developed By  | Parag Kumar Tiwari                                            |
| Department    | Electronics and Communication Engineering                     |
| Institution   | Maharishi Markandeshwar (Deemed to be University), Mullana    |
| Project Guide | Dr. Anil Garg                                                 |
| Technology    | 45 nm GPDK                                                    |
| Design Tool   | Cadence Virtuoso                                              |

\<p align="center">   \<img width="90%" alt="Project Information" src="[https://github.com/user-attachments/assets/c47ce38d-72a1-4be0-a9b0-89f10ca3e388](https://github.com/user-attachments/assets/c47ce38d-72a1-4be0-a9b0-89f10ca3e388)" /> \</p>

---

\<p align="center">   \<b>Designed and Simulated using Cadence Virtuoso\</b>   \<br/>   \<i>Exploring SRAM Design, Stability, Power and Performance.\</i> \</p>

\<p align="center">   ⭐ If you find this project useful, consider giving this repository a star! \</p>
