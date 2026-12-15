
# 4-Bit Binary Adder Using NAND Gates

A custom PCB implementation of a **4-bit binary adder using exclusively NAND gate ICs**, designed using KiCad.

This project demonstrates the application of NAND gates as universal logic gates to implement digital arithmetic circuits.

---

## Project Overview

The objective of this project is to design a 4-bit binary adder without using dedicated adder ICs or separate logic gate ICs.

The entire combinational logic is implemented using NAND gate ICs.

## Key Features

- Entire adder logic implemented using NAND gate ICs.
- NAND universal gate implementation.
- Hierarchical schematic design.
- Custom PCB layout and routing.
- 3D PCB visualization.
- Gerber file generation for PCB fabrication.

## Hardware Specifications

| Parameter | Specification |
|---|---|
| Project | 4-Bit Binary Adder |
| Logic Implementation | NAND Gates Only |
| Circuit Type | Combinational Logic |
| Input A | 4-bit |
| Input B | 4-bit |
| Output | 4-bit Sum + Carry-out |
| Design Software | KiCad |
| Manufacturing Format | Gerber |

## Working Principle

The circuit performs binary addition of two 4-bit inputs.

**Inputs:**
- A = A3 A2 A1 A0
- B = B3 B2 B1 B0

**Outputs:**
- S = S3 S2 S1 S0
- Cout = Final Carry-out

All the required logic functions are constructed using NAND gates.

---

## PCB Design

### 3D PCB Visualization

![3D PCB View](images/3D_view.png)

### PCB Routing

![PCB Routing](images/Routing.png)

---

## Circuit Schematics

### Schematic 1

![Schematic 1](images/schematic1.png)

### Schematic 2

![Schematic 2](images/schematic2.png)

### Schematic 3

![Schematic 3](images/schematic3.png)

---

## Repository Structure

```text
4-bit-binary-adder-pcb/
│
├── files/
│   ├── ADDER4.kicad_sch
│   ├── ALU.kicad_wks
│   ├── ALUCORE.kicad_sch
│   ├── ALUT.kicad_pcb
│   ├── ALUT.kicad_prl
│   ├── ALUT.kicad_pro
│   ├── ALUT.kicad_sch
│   ├── FA.kicad_sch
│   └── HA.kicad_sch
│
├── images/
│   ├── 3D_view.png
│   ├── Routing.png
│   ├── schematic1.png
│   ├── schematic2.png
│   └── schematic3.png
│
├── pcb_gbr/
│   └── 4bitadder.zip
│
├── README.md
└── LICENSE
```

## Manufacturing Files

The `pcb_gbr/` directory contains the Gerber archive generated using KiCad.

Included manufacturing layers:

- Front Copper
- Back Copper
- Front Solder Mask
- Back Solder Mask
- Front Silkscreen
- Edge Cuts
- Drill Information

## Tools & Technologies

- KiCad
- Digital Electronics
- Boolean Algebra
- NAND Universal Gate Implementation
- PCB Design and Routing
- Gerber File Generation

## Learning Outcomes

- Understanding NAND gates as universal logic gates.
- Implementing arithmetic circuits using NAND gates.
- Designing hierarchical digital schematics.
- PCB layout and routing.
- Preparing manufacturing files.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Designed by Prithviraj R.**

**Project Label: SILIGENCE**
