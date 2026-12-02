# Day 04 – RISC-V CPU Design with TL-Verilog

## RISC-V Based MYTH Workshop

**Workshop:** RISC-V Based MYTH Workshop  
**Day:** Day 04  
**Instructor:** Steve Hoover – Founder, Redwood EDA  
**Platform:** Makerchip IDE  
**HDL:** Transaction-Level Verilog (TL-Verilog)  
**Architecture:** RISC-V RV32I  
**Environment:** Makerchip / TL-Verilog  

---

# 1. About Day 04

Day 04 of the RISC-V Based MYTH Workshop focuses on building the fundamental datapath and control logic of a simple RISC-V processor using **Transaction-Level Verilog (TL-Verilog)** in the Makerchip IDE.

The work begins with a basic processor shell containing a **Program Counter (PC)** and gradually develops it into a functional educational RISC-V CPU.

Instead of implementing the complete processor at once, the CPU is developed incrementally. Each exercise introduces one important processor component and verifies its behavior using the Makerchip waveform viewer.

The processor development follows this sequence:

```text
Program Counter
      ↓
Instruction Memory
      ↓
Instruction Fetch
      ↓
Instruction Decode
      ↓
Immediate Generation
      ↓
Register Field Extraction
      ↓
Register File Read
      ↓
Instruction Decode / Control
      ↓
ADD / ADDI Execution
      ↓
Register File Write-Back
      ↓
Branch Decision
      ↓
Branch Target Calculation
      ↓
PC Selection
      ↓
Instruction Loop
      ↓
Final Register Verification
```

The final design demonstrates a simple RISC-V execution flow in which the processor repeatedly executes instructions and calculates the accumulated value:

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45
```

The decimal result is:

```text
45
```

and the hexadecimal representation is:

```text
0x0000002D
```

---

# 2. Objectives

The main objectives of Day 04 are:

- Understand the basic structure of a RISC-V processor.
- Implement a Program Counter.
- Understand instruction fetching.
- Connect instruction memory to the processor.
- Understand RISC-V instruction formats.
- Decode the instruction opcode.
- Generate immediate values.
- Extract `rs1`, `rs2`, and `rd` fields.
- Identify valid source and destination registers.
- Interface with the register file.
- Read register operands.
- Decode individual RISC-V instructions.
- Implement ADD instruction execution.
- Implement ADDI instruction execution.
- Write results back to the register file.
- Decode branch instructions.
- Implement BLT branch decision logic.
- Calculate branch target addresses.
- Implement PC feedback for taken branches.
- Analyze processor behavior using waveforms.
- Verify register write-back.
- Verify the final accumulated result.

---

# 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Makerchip IDE | Writing, compiling and simulating the processor |
| TL-Verilog | Describing the processor datapath and control logic |
| RISC-V ISA | Instruction-set architecture used by the processor |
| Makerchip Waveform Viewer | Observing processor signals over clock cycles |
| NAV-TLV | Viewing pipeline and signal relationships |
| `risc-v_shell_lib.tlv` | RISC-V workshop support library |
| `m4_asm` | Generating RISC-V instructions |
| Instruction Memory | Stores the processor program |
| Register File | Stores RISC-V register values |

---

# 4. Processor Architecture Developed

The Day 04 processor can be represented as:

```text
                    ┌──────────────────────┐
                    │   Program Counter    │
                    │        $pc           │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Instruction Memory   │
                    │       $imem          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Instruction Decode   │
                    │ opcode / funct3      │
                    │ funct7 / rs1 / rs2   │
                    │ rd / immediate       │
                    └──────────┬───────────┘
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
        ┌─────────────────┐         ┌─────────────────┐
        │  Register File  │         │ Immediate Gen.  │
        │   rs1 / rs2     │         │      $imm       │
        └────────┬────────┘         └────────┬────────┘
                 │                           │
                 └─────────────┬─────────────┘
                               ▼
                    ┌──────────────────────┐
                    │   ALU / Arithmetic   │
                    │      ADD / ADDI      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Register Write     │
                    │  rd / result / enable│
                    └──────────────────────┘

Branch path:

       rs1 ─────────┐
                    ▼
              ┌─────────────┐
       rs2 ──►│ Comparator  │
              └──────┬──────┘
                     │
                 $taken_br
                     │
                     ▼
              ┌─────────────┐
              │ Branch      │
              │ Target      │
              │ $br_tgt_pc  │
              └──────┬──────┘
                     │
                     ▼
                 Next $pc
```

---

# 5. Program Used for CPU Verification

The processor uses the following RISC-V instruction sequence:

```text
ADD   x10, x0,  x0
ADD   x14, x10, x0
ADDI  x12, x10, 10
ADD   x13, x10, x0
ADD   x14, x13, x14
ADDI  x13, x13, 1
BLT   x13, x12, loop
ADD   x10, x14, x0
```

The corresponding TL-Verilog assembly definitions are:

```tlv
m4_asm(ADD, r10, r0, r0)
m4_asm(ADD, r14, r10, r0)
m4_asm(ADDI, r12, r10, 1010)
m4_asm(ADD, r13, r10, r0)
m4_asm(ADD, r14, r13, r14)
m4_asm(ADDI, r13, r13, 1)
m4_asm(BLT, r13, r12, 1111111111000)
m4_asm(ADD, r10, r14, r0)
```

The program is designed to demonstrate:

- Register initialization
- Immediate arithmetic
- Register-to-register addition
- Accumulation
- Incrementing a register
- Conditional branching
- PC redirection
- Final result transfer

---

# 6. Exercise 1 – Program Counter

## Objective

The first step is to implement the processor's **Program Counter (PC)**.

The PC stores the address of the current instruction. Under normal sequential execution, the PC advances by 4 bytes because RISC-V instructions are 32 bits wide.

The basic operation is:

```text
PC(next) = PC(current) + 4
```

Reset initializes the PC to zero.

### Important Signals

```text
$reset
$pc
```

### Expected Behavior

After reset:

```text
PC = 0
```

During normal execution:

```text
0 → 4 → 8 → 12 → 16 → ...
```

### Screenshot

<img width="1530" height="725" alt="pc" src="https://github.com/user-attachments/assets/7c018f34-cb2e-4104-aef5-f6a736ead690" />


###  Screenshot Demonstrates

The waveform should demonstrate that the processor starts from a known reset address and advances through instruction addresses.

---

# 7. Exercise 2 – Instruction Memory

## Objective

The next step is to connect the Program Counter to the instruction memory.

The instruction memory stores the RISC-V program that the processor must execute.

The PC address is converted into an instruction-memory index.

Important signals include:

```text
$imem_rd_en
$imem_rd_addr
$imem_rd_data
```

The instruction-memory support is enabled using:

```tlv
m4+imem(@1)
```

### Address Relationship

Because instructions are 32 bits:

```text
Instruction size = 4 bytes
```

Therefore the instruction address uses the appropriate PC bits for indexing the instruction memory.

### Screenshot

<img width="1528" height="718" alt="part1" src="https://github.com/user-attachments/assets/84b12e2f-aa64-4aef-8a40-025e9098d9b3" />



# 8. Exercise 3 – Program Counter and Instruction Fetch

## Objective

The PC and instruction memory are combined to create the first instruction-fetch mechanism.

The processor uses the PC to select an instruction from memory.

The important relationship is:

```text
$pc
  ↓
$imem_rd_addr
  ↓
$imem_rd_data
  ↓
$instr
```

### Screenshot

<img width="1516" height="730" alt="fetch part 2" src="https://github.com/user-attachments/assets/b020754e-e5b8-40a6-9c16-616d98f9657a" />

---

# 9. Exercise 4 – Instruction Format and Opcode Classification

## Objective

RISC-V instructions contain several fields.

The processor begins decoding these fields from the fetched instruction.

Important fields include:

```text
opcode
funct3
funct7
rs1
rs2
rd
```

The instruction format is identified using bits:

```text
$instr[6:2]
```

The processor classifies instructions into:

```text
R-type
I-type
S-type
B-type
U-type
J-type
```

### Instruction Type Signals

```text
$is_r_instr
$is_i_instr
$is_s_instr
$is_b_instr
$is_u_instr
$is_j_instr
```

### Screenshot

<img width="1527" height="723" alt="decode" src="https://github.com/user-attachments/assets/5ae025da-6a6f-4df6-80f1-6e52ca304537" />

### Why This Is Important

The instruction type determines how the remaining instruction bits must be interpreted.

For example:

- R-type uses `rs1`, `rs2`, and `rd`.
- I-type uses `rs1`, `rd`, and an immediate.
- B-type uses `rs1`, `rs2`, and a branch immediate.

---

# 10. Exercise 5 – Immediate Generation

## Objective

The processor must generate a 32-bit immediate value from the instruction.

Different RISC-V instruction formats place immediate bits in different locations.

The processor therefore selects the correct immediate format depending on the instruction type.

The main signal is:

```text
$imm[31:0]
```

### Immediate Types

The implementation handles:

```text
I-type
S-type
B-type
U-type
J-type
```

### B-Type Immediate

The branch immediate is constructed from different instruction bits:

```text
instr[31]
instr[7]
instr[30:25]
instr[11:8]
```

with a zero in the least significant position because branch addresses are aligned.

### Screenshot

<img width="1527" height="715" alt="immediate" src="https://github.com/user-attachments/assets/02451a9a-c6a1-4ac8-93e9-9cb3b6297cc1" />

---

# 11. Exercise 6 – Register Field Extraction

## Objective

The next step is to extract the register identifiers from the instruction.

The processor extracts:

```text
$rs1 = $instr[19:15]
$rs2 = $instr[24:20]
$rd  = $instr[11:7]
```

These fields identify:

- First source register
- Second source register
- Destination register

### Additional Fields

The processor also extracts:

```text
$funct3 = $instr[14:12]
$funct7 = $instr[31:25]
```

### Screenshot

<img width="1502" height="722" alt="register functiuon" src="https://github.com/user-attachments/assets/6a2c5f13-4826-4dd6-8142-534c91f74848" />

---

# 12. Exercise 7 – Register Validity Signals

## Objective

Not every instruction uses every register field.

The processor therefore determines whether each register field is valid for the current instruction type.

Signals:

```text
$rs1_valid
$rs2_valid
$rd_valid
```

### Register Usage

The basic interpretation is:

```text
rs1 → first source operand
rs2 → second source operand
rd  → destination register
```

For example:

```text
ADD
```

uses both `rs1` and `rs2` and writes to `rd`.

An immediate instruction such as:

```text
ADDI
```

uses `rs1` and `rd`, but does not require `rs2`.

### Screenshot

<img width="1515" height="722" alt="register valdidity nd read" src="https://github.com/user-attachments/assets/a929f7ec-4dd4-4013-b225-de98665bb18c" />

# 13. Exercise 8 – Individual Instruction Decode

## Objective

The processor now identifies individual instructions rather than only their general format.

The instruction decode combines:

```text
funct7
funct3
opcode
```

using:

```text
$dec_bits
```

The processor identifies instructions such as:

```text
$is_add
$is_addi
$is_beq
$is_bne
$is_blt
$is_bge
$is_bltu
$is_bgeu
```

### ADD Decode

```text
$is_add
```

identifies the register-register ADD instruction.

### ADDI Decode

```text
$is_addi
```

identifies the immediate ADD instruction.

### Branch Decode

The branch instructions are identified according to their `funct3` values.

### Screenshot

<img width="1520" height="722" alt="individual register" src="https://github.com/user-attachments/assets/f098befc-18e8-46bf-8880-ade7b8dee1b7" />


# 14. Exercise 9 – Register File Read

## Objective

After extracting the source register indices, the processor reads the corresponding register values.

The register-file interface uses:

```text
$rf_rd_en1
$rf_rd_en2

$rf_rd_index1
$rf_rd_index2

$rf_rd_data1
$rf_rd_data2
```

These values are connected to:

```text
$src1_value
$src2_value
```

### Data Flow

```text
rs1 ──→ Register File ──→ src1_value
rs2 ──→ Register File ──→ src2_value
```

### Register File Macro

```tlv
m4+rf(@1, @1)
```

### Screenshot

<img width="1497" height="726" alt="register file read" src="https://github.com/user-attachments/assets/fd1d7023-635e-4dab-af42-8d66c5e93af4" />

---

# 15. Exercise 10 – ADD and ADDI Execution

## Objective

The processor now performs arithmetic operations.

Two instructions are implemented:

```text
ADD
ADDI
```

### ADD

For an ADD instruction:

```text
result = src1_value + src2_value
```

### ADDI

For an ADDI instruction:

```text
result = src1_value + immediate
```

The result is selected according to the decoded instruction.

### Result Logic

Conceptually:

```text
if ADDI:
    result = src1 + immediate

else if ADD:
    result = src1 + src2

else:
    result = 0
```

### Screenshot

<img width="1526" height="716" alt="add nd addi" src="https://github.com/user-attachments/assets/ca3dbedd-9c0e-4a65-bd55-115c79ae22b6" />

---

# 16. Exercise 11 – Register File Write-Back

## Objective

After calculating the result, the processor must write it back to the destination register.

Important signals:

```text
$rf_wr_en
$rf_wr_index
$rf_wr_data
```

The write operation is enabled only when the instruction has a valid destination register.

The processor also prevents writing to register `x0`.

### Data Flow

```text
Instruction
     ↓
Destination Register (rd)
     ↓
ALU Result
     ↓
Register File Write
```

### Screenshot


<img width="1521" height="723" alt="rigester write" src="https://github.com/user-attachments/assets/8574ec60-2ed5-4aa9-b9be-507a94518f8f" />

---

# 17. Exercise 12 – Branch Decision and Branch Target

## Objective

The processor must support conditional branches.

The Day 04 program uses:

```text
BLT
```

which means:

```text
Branch if Less Than
```

The processor compares:

```text
$src1_value
$src2_value
```

and generates:

```text
$taken_br
```

### Branch Decision

For BLT:

```text
taken_br = 1
```

when the first operand is less than the second operand.

The branch target is calculated using:

```text
$br_tgt_pc = $pc + $imm
```

### Branch Path

```text
rs1 value
     ↓
 Comparator ← rs2 value
     ↓
$taken_br
     ↓
$br_tgt_pc
```

### Screenshot


<img width="1522" height="727" alt="branch target" src="https://github.com/user-attachments/assets/4a20df89-e075-46d6-a445-a259e75ae503" />

---

# 18. Exercise 13 – PC Selection with Branch Feedback

## Objective

The processor now combines normal sequential execution with branch-controlled PC selection.

Normally:

```text
next PC = PC + 4
```

When a branch is taken:

```text
next PC = branch target
```

Therefore the PC selection becomes:

```text
                 ┌───────────────┐
PC + 4 ─────────►│               │
                 │   PC MUX      │────→ Next PC
Branch Target ──►│               │
                 └───────┬───────┘
                         ▲
                         │
                    taken_br
```

The processor uses the branch feedback to return to the loop instruction.

### Important Signals for Waveform

```text
$pc
$instr
$opcode
$is_blt
$taken_br
$br_tgt_pc
```

### Screenshot
<img width="1510" height="712" alt="ps slecetion with feedback" src="https://github.com/user-attachments/assets/c0360231-0b15-4a54-a83a-74e68a9d7d7c" />

---

# 19. Exercise 14 – Instruction and Branch Waveform Verification

## Objective

The complete instruction flow is verified using the Makerchip waveform viewer.

The waveform should demonstrate the interaction between:

```text
PC
Instruction
Instruction Type
Instruction Decode
Immediate
Branch Condition
Branch Target
```

Recommended signals:

```text
$pc
$instr
$opcode
$is_add
$is_addi
$is_blt
$taken_br
$br_tgt_pc
$imem_rd_addr
$imem_rd_data
```

### What to Observe

The waveform should demonstrate:

1. Instruction fetch.
2. Instruction decoding.
3. ADD / ADDI execution.
4. BLT decoding.
5. Branch condition evaluation.
6. Branch target generation.
7. PC redirection.
8. Repeated execution of the loop.

### Screenshot
<img width="1505" height="722" alt="instruction nd branmch waveforms" src="https://github.com/user-attachments/assets/c564d685-c25d-43b1-9083-fafd9ca7e92c" />

---

# 20. Exercise 15 – Register Write-Back Waveforms and Final Result

## Objective

The final exercise verifies the register-file activity and the accumulated result.

Important signals include:

```text
$rf_rd_index1
$rf_rd_index2
$rf_rd_data1
$rf_rd_data2

$rf_wr_en
$rf_wr_index
$rf_wr_data
```

The accumulator register is:

```text
x14
```

The loop counter is:

```text
x13
```

The limit value is stored in:

```text
x12
```

The final output is transferred to:

```text
x10
```
<img width="1517" height="711" alt="register write back waveforms" src="https://github.com/user-attachments/assets/b614e1d4-dc3b-416e-ad3e-a6ccb9577c30" />

---
---

## 20.1 Register Progression

The accumulator in `x14` progresses approximately as:

```text
0
1
3
6
10
15
21
28
36
45
```

This represents:

```text
1
1 + 2
1 + 2 + 3
1 + 2 + 3 + 4
...
1 + 2 + 3 + ... + 9
```

Therefore:

```text
x14 = 45
```

---

## 20.2 Final Result

Decimal:

```text
45
```

Hexadecimal:

```text
0x0000002D
```

The result is subsequently transferred to:

```text
x10
```

through:

```text
ADD x10, x14, x0
```

Therefore the write-back waveform should contain:

```text
$rf_wr_index = 10
$rf_wr_data  = 0x0000002D
```

### Important Note

`x10` does not necessarily remain at `45` for every later simulation cycle because the processor continues executing instructions. The important verification is that the value `45` is successfully calculated and written to `x10`.

### Screenshot

<img width="1511" height="726" alt="final result" src="https://github.com/user-attachments/assets/e6590499-2f59-43f3-85cd-6c230b22e71b" />


---

# 21. Complete Instruction Flow

The complete processor operation can now be summarized as:

```text
                ┌───────────────┐
                │ Program Counter│
                └───────┬───────┘
                        │
                        ▼
                ┌───────────────┐
                │ Instruction    │
                │ Memory         │
                └───────┬───────┘
                        │
                        ▼
                ┌───────────────┐
                │ Instruction    │
                │ Decode         │
                └───────┬───────┘
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
       Register File          Immediate Generator
             │                     │
             └──────────┬──────────┘
                        ▼
                ┌───────────────┐
                │ ALU           │
                │ ADD / ADDI    │
                └───────┬───────┘
                        │
                        ▼
                ┌───────────────┐
                │ Write Back    │
                └───────┬───────┘
                        │
                        ▼
                  Register File

Branch control:

        Register Values
              │
              ▼
        ┌──────────────┐
        │ Comparator   │
        └──────┬───────┘
               │
          taken_br
               │
               ▼
        Branch Target
               │
               ▼
        Program Counter
```

---

# 22. Register Usage

The program uses several RISC-V registers for different purposes.

| Register | Purpose | Expected Value / Behavior |
|---|---|---|
| `x0` | Constant zero | Always 0 |
| `x10` | Final output register | Receives 45 |
| `x12` | Loop limit | 10 |
| `x13` | Loop counter | Increases from 1 toward 10 |
| `x14` | Accumulator | Reaches 45 |

### Accumulator

```text
x14:
0 → 1 → 3 → 6 → 10 → 15 → 21 → 28 → 36 → 45
```

### Loop Counter

```text
x13:
1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10
```

### Final Output

```text
x10 = 45
```

---

# 23. Verification Summary

| Signal / Register | Expected Behavior |
|---|---|
| `$pc` | Sequential increment and branch redirection |
| `$instr` | Changes according to fetched instruction |
| `$opcode` | Identifies instruction category |
| `$imm` | Generates instruction-specific immediate |
| `$rs1` | Source register 1 |
| `$rs2` | Source register 2 |
| `$rd` | Destination register |
| `$src1_value` | First register operand |
| `$src2_value` | Second register operand |
| `$result` | ADD / ADDI arithmetic result |
| `$rf_wr_en` | Enables register write |
| `$rf_wr_index` | Selects destination register |
| `$rf_wr_data` | Data written to register |
| `$taken_br` | Indicates a taken branch |
| `$br_tgt_pc` | Branch target address |
| `x12` | 10 |
| `x13` | Loop counter |
| `x14` | Accumulated sum = 45 |
| `x10` | Receives final result = 45 |

---

# 24. Waveform Verification

The waveform analysis is an important part of the Day 04 implementation.

The following signals were observed:

```text
$pc
$instr
$opcode
$imem_rd_addr
$imem_rd_data
$imm
$is_add
$is_addi
$is_blt
$taken_br
$br_tgt_pc
$rf_wr_en
$rf_wr_index
$rf_wr_data
```

The waveform demonstrates the complete processor execution sequence:

```text
Instruction Fetch
       ↓
Instruction Decode
       ↓
Operand Read
       ↓
Arithmetic Operation
       ↓
Register Write-Back
       ↓
Branch Comparison
       ↓
PC Redirection
       ↓
Next Instruction
```

---

# 25. Final Result

The processor successfully performs the accumulation:

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9
```

Therefore:

```text
Result = 45
```

Hexadecimal:

```text
0x0000002D
```

The accumulator register reaches:

```text
x14 = 45
```

and the result is transferred to:

```text
x10 = 45
```
<img width="1522" height="722" alt="image" src="https://github.com/user-attachments/assets/b2fac295-483d-4cab-b856-f884b989c5d8" />

The corresponding register write-back is:

```text
$rf_wr_index = 5'b01010
$rf_wr_data  = 32'h0000002D
```

---

# 26. Day 04 Evidence

The following screenshots document the complete implementation.

| No. | Screenshot | Evidence |
|---:|---|---|
| 01 | Program Counter | PC reset and sequential operation |
| 02 | Instruction Memory | Instruction memory connection |
| 03 | Instruction Fetch | PC-to-instruction relationship |
| 04 | Instruction Type Decode | R/I/S/B/U/J classification |
| 05 | Immediate Generation | Immediate extraction |
| 06 | Register Fields | `rs1`, `rs2`, `rd` extraction |
| 07 | Register Validity | Valid source/destination fields |
| 08 | Instruction Decode | ADD, ADDI and branch decoding |
| 09 | Register File Read | Register operand retrieval |
| 10 | ADD / ADDI | Arithmetic execution |
| 11 | Register Write-Back | Destination register update |
| 12 | Branch Decision | BLT comparison and target |
| 13 | PC Feedback | Branch-controlled PC selection |
| 14 | Instruction/Branch Waveform | Complete control-flow verification |
| 15 | Register Bank / Final Result | Final accumulated value |

---

# 27. What Was Implemented

The Day 04 processor includes the following functional blocks:

- [x] Program Counter
- [x] Reset handling
- [x] Instruction Memory
- [x] Instruction Fetch
- [x] RISC-V instruction type classification
- [x] Immediate generation
- [x] Register field extraction
- [x] Register validity detection
- [x] Instruction decode
- [x] Register file read
- [x] ADD execution
- [x] ADDI execution
- [x] Register file write-back
- [x] Branch instruction decode
- [x] BLT comparison
- [x] Branch target calculation
- [x] Branch-controlled PC selection
- [x] Waveform verification
- [x] Register-bank verification
- [x] Final result verification

---

# 28. Limitations

This processor is an **educational RISC-V CPU implementation**, not a complete production processor.

The demonstrated execution path primarily implements:

```text
ADD
ADDI
BLT
```

along with the supporting instruction decoding, register-file, immediate-generation and branch-control infrastructure.

Although several RISC-V instruction categories are decoded, not every instruction is fully implemented in the execution datapath.

The processor also does not include a dedicated halt instruction in this exercise. Therefore, simulation continues after the final result is generated.

The final result should therefore be verified from the register write-back activity and waveform rather than expecting the simulation to stop automatically.

---

# 29. Key Concepts Learned

### Program Counter

The PC determines which instruction is fetched next.

### Instruction Memory

Instruction memory provides the processor with the RISC-V program.

### Instruction Decode

The processor separates an instruction into opcode, register fields, function fields and immediate information.

### Register File

The register file provides operands and stores the results produced by the processor.

### ALU Operation

ADD and ADDI demonstrate arithmetic execution using either two register operands or a register and immediate value.

### Write-Back

The calculated result is written into the destination register.

### Branch Control

The BLT instruction allows the processor to change the normal sequential PC flow.

### PC Feedback

Branch feedback allows the processor to repeatedly execute the loop.

### Waveform Analysis

Makerchip waveforms provide cycle-by-cycle visibility into the processor's internal operation.

---

# 30. Final Conclusion

Day 04 provided practical experience in constructing a simple RISC-V CPU using Transaction-Level Verilog and the Makerchip IDE.

The implementation started with a basic Program Counter and progressively introduced instruction memory, instruction decoding, immediate generation, register-file access, arithmetic execution, write-back logic and branch control.

The most important concept demonstrated in this exercise is that a processor is not a single block. It is a collection of interconnected datapath and control components that work together across clock cycles.

The completed flow can be summarized as:

```text
FETCH
  ↓
DECODE
  ↓
READ OPERANDS
  ↓
EXECUTE
  ↓
WRITE BACK
  ↓
BRANCH CHECK
  ↓
UPDATE PC
  ↓
FETCH NEXT INSTRUCTION
```

The processor successfully executes the accumulation loop and produces:

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45
```

with:

```text
Decimal : 45
Hex     : 0x0000002D
Binary  : 00000000 00000000 00000000 00101101
```

The accumulated value reaches **x14**, and the final result is transferred to **x10**.

This exercise establishes the foundation for understanding more advanced processor concepts such as complete ALU implementation, additional RISC-V instructions, memory operations, pipeline control, hazards, forwarding and eventually a more complete RISC-V processor.

---

# 31. Repository Structure

A clean repository structure for this Day 04 work is:

```text
Day-04-RISC-V-CPU/
│
├── README.md
│
├── code/
│   └── day4_riscv_cpu.tlv
│
├── screenshots/
│   ├── 01-program-counter.png
│   ├── 02-instruction-memory.png
│   ├── 03-instruction-fetch.png
│   ├── 04-instruction-type-decode.png
│   ├── 05-immediate-generation.png
│   ├── 06-register-fields.png
│   ├── 07-register-validity.png
│   ├── 08-instruction-decode.png
│   ├── 09-register-file-read.png
│   ├── 10-add-addi.png
│   ├── 11-register-writeback.png
│   ├── 12-branch-decision.png
│   ├── 13-pc-branch-feedback.png
│   ├── 14-instruction-branch-waveform.png
│   └── 15-register-bank-final-result.png
│
└── docs/
    └── verification-notes.md
```

---

# 32. Quick Project Summary

```text
Project       : RISC-V CPU Design using TL-Verilog
Workshop      : RISC-V Based MYTH Workshop
Day           : Day 04
Platform      : Makerchip IDE
HDL           : TL-Verilog
Architecture  : RISC-V RV32I
Main Features : PC, IMEM, Decode, RF, ADD, ADDI, BLT
Verification  : Makerchip Waveform
Final Result  : 45 (0x0000002D)
Accumulator   : x14
Output        : x10
```

---

# 33. Author

**Pravallika G**

RISC-V Based MYTH Workshop  
Day 04 – RISC-V CPU Design with TL-Verilog
