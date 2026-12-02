# RISC-V Based MYTH Workshop – 5-Day Learning Journey

## 1. Workshop Overview – Day 1 to Day 5

This project is based on the RISC-V MYTH (Microprocessor for You in Thirty Hours) workshop. Across five days, we progressed from understanding the RISC-V instruction set to designing and extending a pipelined RISC-V CPU using TL-Verilog and Makerchip.

### Day 1 – Introduction to RISC-V ISA and GNU Toolchain
- Learned the fundamentals of RISC-V architecture and its open-source instruction set.
- Understood RISC principles, registers, instruction formats, and basic assembly instructions.
- Practiced writing C programs and compiling them using GCC and the RISC-V cross-compiler.
- Explored object files, ELF files, disassembly, and compiler optimization.
- Understood how RISC-V instructions are executed using simulation tools.

### Day 2 – Introduction to RTL and Digital Design
- Studied the basics of digital logic and hardware description.
- Understood how software instructions are translated into hardware operations.
- Explored the relationship between combinational logic, sequential logic, and processor design.

### Day 3 – RISC-V Instruction Set and Assembly Programming
- Practiced RISC-V assembly instructions and their execution.
- Studied instruction formats, register operations, arithmetic, logical, and control-flow instructions.
- Understood how instructions are encoded and decoded.
- Explored how assembly instructions interact with processor registers and memory.

### Day 4 – Basic RISC-V CPU Design using TL-Verilog
- Started implementing a basic RISC-V CPU using the provided MYTH workshop shell and existing TL-Verilog library.
- Implemented Program Counter (PC) logic and instruction-memory access.
- Developed instruction decoding and immediate generation.
- Added register-file access and ALU operations.
- Implemented branch-condition checking and PC redirection.
- Verified the basic processor operation through Makerchip simulation and waveform visualization.

### Day 5 – Pipelined RISC-V CPU Extension
- Continued from the Day 4 CPU implementation instead of designing the processor from scratch.
- Used the existing RISC-V shell library, instruction-memory interface, and register-file structure.
- Divided instruction execution into pipeline stages to support overlapping execution.
- Introduced valid-signal control and register forwarding to handle pipeline dependencies.
- Implemented branch redirection and instruction squashing.
- Extended ALU functionality and added JAL/JALR jump support.
- Integrated data memory to implement Load and Store instructions.
- Verified the complete processor using a program that calculates the sum of 1 to 9, stores the result in memory, and loads it back into a register.

---

## 2. Existing Code and Starting Point

The Day 5 implementation was developed by extending the existing Day 4 TL-Verilog CPU code.

The initial code used the RISC-V MYTH workshop shell library:

```tlv
\m4_TLV_version 1d: tl-x.org

\SV
m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
m4_makerchip_module
```

**Purpose of the existing code:**
- `\m4_TLV_version` specifies the TL-Verilog version.
- `m4_include_lib(...)` includes the RISC-V shell library and its supporting hardware definitions.
- `m4_makerchip_module` creates the Makerchip module.
- `|cpu` defines the processor pipeline.
- `m4+imem(@1)` connects instruction memory.
- `m4+rf(@2, @3)` connects the register file.

Rather than rewriting the entire processor, the Day 4 design was progressively extended by adding the pipeline features required in Day 5.

---

## 3. Day 5 Implementation Progress

The Day 5 labs were completed progressively, with each step introducing a new processor feature.

| Lab | Main implementation | Purpose |
|---|---|---|
| P1 | Pipeline waterfall diagram | Understand instruction overlap |
| P2 | Valid signal | Control valid instruction execution |
| P3 | Register write and PC control | Prevent invalid updates |
| P4 | Pipeline partitioning | Organize CPU into stages |
| P5 | Register forwarding | Handle data dependencies |
| P6 | Branch redirection and squashing | Handle control hazards |
| P7 | Complete ALU operations | Support arithmetic and logical instructions |
| P8 | JAL and JALR | Implement jump instructions |
| P9 | Load and Store | Connect data memory |
| P10 | Final verification | Test the complete pipelined CPU |

---

## 4. Errors and Debugging During Implementation

During the Day 5 implementation, different errors occurred while integrating the new pipeline features.

- **Multiple assignment error:** `$valid` was assigned more than once. The valid-signal logic was consolidated into the appropriate pipeline stage.
- **NO-PIPE error:** Some pipeline macros were placed outside the `|cpu` scope. They were moved inside the processor pipeline.
- **Indentation error:** TL-Verilog requires indentation in multiples of three spaces. The pipeline and stage indentation was corrected.
- **Verilator directive error:** TL-Verilog source was sent directly to Verilator instead of being processed through the Makerchip/SandPiper flow.
- **Instruction-width warning:** Binary immediate and instruction encodings were checked to ensure the expected instruction width.
- **Unused-signal warning:** Decoder signals were checked to distinguish harmless warnings from actual compilation errors.
- **Simulation and output issues:** Pipeline timing, branch redirection, register forwarding, and memory read/write signals were inspected using waveform visualization.

These debugging steps helped improve our understanding of TL-Verilog syntax, pipeline organization, and CPU execution.

---

## 5. Final Output and Verification

The final test program performs the following operations:

1. Initializes the sum and counter registers.
2. Adds numbers from 1 to 9 using a loop.
3. Uses the BLT instruction to control loop execution.
4. Stores the final sum in data memory using SW.
5. Loads the stored value into register `x15` using LW.
6. Verifies the final result using the testbench.

**Expected result:**

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45
```

| Output | Expected value |
|---|---:|
| `x10` | 45 |
| `x14` | 45 |
| `x15` | 45 |
| Memory word 1 | 45 |
| `*passed` | 1 |

The final result is 45 in decimal, equivalent to `0x2D` in hexadecimal.

The waveform and visualization are used to inspect instruction execution, branch behavior, register updates, and memory operations.

---

## 6. Overall Learning Outcome

Through Day 1 to Day 5, we progressed from understanding the RISC-V ISA and assembly programming to implementing a pipelined RISC-V CPU.

The workshop provided practical experience in instruction decoding, ALU design, register-file operations, pipeline control, forwarding, branch handling, jump instructions, and memory access. It also helped us understand how to debug and verify a processor using TL-Verilog and Makerchip.
