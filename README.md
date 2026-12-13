
# 4-Bit Binary Adder Using NAND Gates

A digital electronics project implementing a **4-bit binary adder entirely using NAND gate ICs**, designed using KiCad.

## Project Overview

This project demonstrates the implementation of a 4-bit binary adder using only NAND gates.

Instead of using dedicated adder ICs or separate AND, OR, and XOR ICs, the entire combinational logic is constructed using NAND gate ICs.

The design demonstrates the concept of **NAND as a Universal Gate** and its application in building digital arithmetic circuits.

## Key Highlight

- Entire adder logic implemented using NAND gate ICs.
- No dedicated adder ICs used.
- Demonstrates the universal gate property of NAND.
- Hierarchical schematic design.
- Custom PCB layout designed using KiCad.
- Gerber files generated for PCB manufacturing.

## Design Specifications

| Parameter | Description |
|---|---|
| Circuit | 4-Bit Binary Adder |
| Logic Family | NAND Gates |
| Implementation | NAND Gate ICs only |
| Design Tool | KiCad |
| Circuit Type | Combinational Logic |
| Output | 4-bit Sum and Carry-out |

## Working Principle

The circuit performs binary addition of two 4-bit inputs.

Let the inputs be:

- A = A3 A2 A1 A0
- B = B3 B2 B1 B0

The output consists of:

- S = S3 S2 S1 S0 (4-bit Sum)
- Cout = Final Carry-out

The required logic functions are constructed using NAND gates.

## PCB Design

### PCB Layout

![PCB Layout](images/pcb-layout.png)

### 3D PCB Visualization

![3D PCB View](images/3d-view.png)

### Circuit Schematic

![Circuit Schematic](images/schematic.png)

## Repository Structure

```text
4-bit-binary-adder-pcb/
│
├── files/
│   ├── KiCad project files
│   └── Schematic and PCB files
│
├── images/
│   └── Design screenshots
│
├── pcb_gbr/
│   └── Gerber manufacturing files
│
└── README.md
```

## Tools & Technologies

- KiCad
- Digital Electronics
- Boolean Algebra
- NAND Universal Gate Implementation
- PCB Design and Layout
- Gerber File Generation

## Learning Outcomes

- Understanding NAND as a universal logic gate.
- Implementing arithmetic circuits using basic logic gates.
- Designing hierarchical digital schematics.
- Converting circuit designs into PCB layouts.
- Preparing manufacturing files using KiCad.

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

**Designed by Prithviraj R.**
