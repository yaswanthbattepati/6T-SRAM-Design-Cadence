# 6T-SRAM-Design-Cadence
A Cadence Virtuoso-based 6T SRAM schematic design and DC characteristic analysis project.
# 6T SRAM Cell Design and DC Characteristic Analysis

## Project Overview

This project focuses on the schematic-level design and DC characteristic analysis of a 6-Transistor Static Random Access Memory (6T SRAM) cell using Cadence Virtuoso.

The design consists of two cross-coupled CMOS inverters that form the storage latch and two NMOS access transistors that connect the internal storage nodes to complementary bit lines.

The project examines the storage-node voltage behaviour and switching characteristics through DC simulation.

## Objectives

- Design a conventional 6T SRAM cell using CMOS transistors.
- Understand the operation of cross-coupled inverters.
- Study hold, read and write operating principles.
- Analyse the DC voltage characteristics of storage nodes Q and QB.
- Explore a 9T SRAM architecture with a decoupled read path as a possible future enhancement.

## Tools and Technologies

- Cadence Virtuoso
- Cadence circuit simulation environment
- CMOS transistor-level schematic design
- DC analysis

## Circuit Architecture

The 6T SRAM cell consists of:

- 2 PMOS transistors
- 2 NMOS pull-down transistors
- 2 NMOS access transistors
- Cross-coupled inverter storage structure
- Word Line (WL)
- Bit Lines (BL and BLBAR)
- Internal storage nodes (Q and QB)

## Simulation Configuration

| Parameter | Value |
|---|---|
| Supply voltage | 1.8 V |
| Nominal transistor width | 120 nm |
| Nominal transistor length | 100 nm |
| DC sweep range | Approximately 0–1.5 V |
| Simulation type | DC analysis |

*Note: Transistor dimensions are nominal schematic annotations and should be verified against the final design properties.*

## Operating Principles

### 1. Hold Operation
When WL is LOW, the access transistors are OFF. The cross-coupled inverters maintain the stored data through regenerative feedback.

### 2. Write Operation
Complementary data are applied to BL and BLBAR. Activating WL enables the access transistors and allows the internal storage nodes to switch to the required state.

### 3. Read Operation
In a conventional 6T SRAM, the bit lines are precharged before WL is activated. The stored state creates a differential bit-line response that can be detected by a sense amplifier.

*Read and write transient operations are described theoretically in this project; they were not demonstrated by the supplied simulation results.*

## DC Simulation Results

The DC simulation examines the voltage-transfer behaviour of the internal storage nodes Q and QB.

Key observations:

- Q decreases from a high voltage towards a low voltage.
- QB increases from a low voltage towards a high voltage.
- The two traces intersect at approximately 0.7 V.
- The transition region demonstrates the complementary behaviour of the coupled inverter nodes.

A numerical Static Noise Margin (SNM) value was not extracted because a complete butterfly plot and square measurement were not available.

## Future Enhancement: 9T SRAM

A possible extension is to design a 9T SRAM cell with a separate read path.

The additional read circuitry can isolate the storage nodes from the read bit line, potentially reducing read disturbance.

Future evaluation can compare 6T and 9T SRAM using:

- Read stability and Static Noise Margin
- Read and write delay
- Leakage power
- Dynamic power
- Energy per access

## Conclusion

The project demonstrates the schematic-level design and DC characteristic analysis of a conventional 6T SRAM cell using Cadence.

The complementary voltage transitions of Q and QB and their approximate 0.7 V crossing provide insight into the inverter-based storage behaviour.

This project helped develop an understanding of CMOS memory architecture, transistor-level circuit design and simulation-based analysis.

## Author

**Yaswanth Battepati**

B.Tech – Electronics and Communication Engineering

Lovely Professional University

## References

1. J. M. Rabaey, A. Chandrakasan, and B. Nikolić, *Digital Integrated Circuits: A Design Perspective*, 2nd Edition.
2. N. H. E. Weste and D. Money Harris, *CMOS VLSI Design: A Circuits and Systems Perspective*, 4th Edition.
3. A. K. Sharma, *Semiconductor Memories: Technology, Testing, and Reliability*.
