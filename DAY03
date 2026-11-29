# Day 03 – Digital Logic Design Using TL-Verilog

## 1. Introduction

Day 3 of the RISC-V Based MYTH Workshop focused on understanding digital logic design using Transaction-Level Verilog (TL-Verilog) and the Makerchip IDE.

The session started with the fundamentals of digital logic, including logic gates, Boolean operations and truth tables. These concepts were then used to design combinational circuits such as full adders, multiplexers and arithmetic circuits.

The practical exercises were gradually extended to sequential logic, pipelining, pipeline retiming, validity, clock gating, visualization and hierarchical hardware design.

The main objective was to understand how basic digital logic can be converted into structured hardware designs and how TL-Verilog simplifies the description of pipelined and sequential circuits.

---

## 2. Topics Covered

- Digital logic fundamentals
- Logic gates and truth tables
- Boolean and Verilog operators
- Bitwise and logical operations
- Combinational circuit design
- Full adder
- Multi-bit addition
- Multiplexer
- Vector operations
- Combinational calculator
- Sequential logic
- Fibonacci sequence
- Counter
- Sequential calculator
- Pipeline design
- Pythagoras pipeline
- Pipeline retiming
- High-frequency design
- Pipeline signals and identifiers
- Counter and calculator pipeline
- Two-cycle calculator
- Validity in TL-Verilog
- Validity and clock gating
- Pythagoras pipeline with validity
- Two-cycle calculator with validity
- Makerchip VIZ visualization
- Hierarchical design
- Coordinate replication

---

## 3. Tools and Environment

The following tools and technologies were used during the Day 3 practical session.

| Tool / Technology | Purpose |
|---|---|
| Makerchip IDE | Writing, compiling, simulating and visualizing TL-Verilog designs |
| TL-Verilog | Hardware description and pipeline design |
| SystemVerilog | Supporting hardware interface and simulation |
| NAV-TLV | Pipeline visualization and analysis |
| Makerchip VIZ | Visualizing hardware behavior |
| Fabric.js | Creating graphical objects for visualization |

---

## 4. Digital Logic Fundamentals

### Objective

To understand the basic logic gates and Boolean operations that form the foundation of digital hardware design.

Digital circuits operate using two logic levels:

- `0` – LOW
- `1` – HIGH

The seven basic logic gates studied were:

| Gate | Operation | Description |
|---|---|---|
| AND | `A & B` | Output is HIGH when both inputs are HIGH |
| OR | `A \| B` | Output is HIGH when at least one input is HIGH |
| NOT | `~A` | Inverts the input |
| NAND | `~(A & B)` | Inverted AND operation |
| NOR | `~(A \| B)` | Inverted OR operation |
| XOR | `A ^ B` | HIGH when inputs are different |
| XNOR | `A ~^ B` | HIGH when inputs are equal |

### Truth Table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

### TL-Verilog Examples

#### NOT Gate

```text
$out = !$in1;
