# Day 5 – Pipelined RISC-V CPU Design using TL-Verilog

**Workshop:** RISC-V MYTH  
**Design Environment:** Makerchip IDE  
**Hardware Description Language:** TL-Verilog  
**Architecture:** RISC-V RV32I  
**Project:** Pipelined RISC-V CPU Design and Verification

---

## 1. Introduction

Day 5 focused on extending the RISC-V CPU developed during Day 4. In Day 4, we developed the basic CPU functionality, including the Program Counter (PC), instruction fetching, instruction decoding, register-file access, ALU operations, and branch control.

In Day 5, the design was extended into a pipelined RISC-V processor. The main objective was to understand how instructions are processed across multiple pipeline stages and how the processor handles data dependencies, branch redirection, jumps, memory operations, and pipeline hazards.

The implementation was performed using TL-Verilog in the Makerchip IDE. Each lab introduced a specific feature, and the previous implementation was extended step by step until the final pipelined CPU was completed.

## 2. Objectives

- Understand the concept of instruction pipelining.
- Study the execution of instructions across multiple pipeline stages.
- Implement valid-signal generation and pipeline control.
- Handle data dependencies using register forwarding.
- Implement branch redirection and instruction squashing.
- Extend the ALU to support arithmetic, logical, and shift operations.
- Implement JAL and JALR jump instructions.
- Implement Load and Store operations using data memory.
- Verify the complete pipelined CPU using a RISC-V test program.

## 3. Development Environment

| Component | Description |
|---|---|
| IDE | Makerchip |
| HDL | TL-Verilog |
| Architecture | RISC-V RV32I |
| Instruction Memory | IMEM |
| Register File | RF |
| Data Memory | DMEM |
| Simulation | Makerchip simulation and waveform visualization |
| Verification | Testbench using `*passed` and `*failed` |

## 4. Understanding the Pipeline

A pipeline allows multiple instructions to be processed simultaneously at different stages. Instead of completing one instruction before starting another, the processor overlaps instruction execution.

The CPU design uses the following stages:

| Stage | Function |
|---|---|
| @0 | Program Counter and instruction-memory addressing |
| @1 | Instruction fetching, decoding, and immediate generation |
| @2 | Register-file reading and operand forwarding |
| @3 | ALU execution, branch decision, and register write control |
| @4 | Data-memory read and write operations |
| @5 | Loaded-data handling |

**Why pipelining is required:**

Pipelining improves instruction throughput by allowing different instructions to occupy different stages at the same time. However, it introduces challenges such as data dependencies, control hazards, and memory-operation timing. These were addressed in the following labs.

---

## 5. Lab-wise Implementation

### Lab 1 – Understanding the Pipeline Waterfall Diagram (P1)

**Objective:** Understand how instructions overlap during execution.

The waterfall diagram was used to understand how multiple instructions move through different pipeline stages. Each instruction occupies a different stage at a particular time.

**Concepts learned:**
- Instruction-level parallelism.
- Pipeline stages.
- Overlapping instruction execution.
- Timing relationships between instructions.

**Implementation:** This lab was mainly conceptual. The waterfall diagram helped us understand the pipeline before modifying the processor code.

**Screenshot:**  

<img width="1486" height="707" alt="5-1" src="https://github.com/user-attachments/assets/61573848-16ce-463e-b7a7-15f1a3650827" />


### Lab 2 – Generating the Valid Signal (P2)

**Objective:** Introduce a valid signal to control instruction execution.

In a pipelined processor, not every instruction entering the pipeline should necessarily be treated as valid. A valid signal identifies whether an instruction is allowed to proceed.

The initial implementation used a three-cycle valid pattern to safely introduce instruction execution into the pipeline.

```tlv
@3
$start = >>1$reset && !$reset;
$valid = $reset ? 1'b0 : $start ? 1'b1 : >>3$valid;
```

**Explanation:**
- `$start` identifies the beginning of valid execution.
- `$valid` indicates whether the current instruction is valid.
- Reset prevents instructions from being treated as valid during initialization.

**Expected observation:** The valid signal becomes active after reset and follows the intended pipeline timing.

**Screenshot:**  

<img width="1526" height="723" alt="5-2" src="https://github.com/user-attachments/assets/ab3c0000-19c3-48fe-8fc8-59643631bd41" />


### Lab 3 – Register Write Control and Program Counter Update (P3)

**Objective:** Ensure that only valid instructions update the register file and Program Counter.

In a pipeline, an invalid or squashed instruction must not modify architectural state. Therefore, register writes and branch redirection must be controlled using valid signals.

Important code:

```tlv
// Register write enable
$rf_wr_en = $rd_valid && $rd != 5'd0 && $valid;

// Valid branch indication
$valid_taken_br = $valid && $taken_br;

// Program counter increment
@0
$inc_pc[31:0] = $pc + 32'd4;
```

**Explanation:**
- `$rf_wr_en` prevents invalid instructions from writing into registers.
- `$rd != 5'd0` prevents writes to the zero register.
- `$valid_taken_br` identifies a valid taken branch.
- `$inc_pc` calculates the next sequential instruction address.

**Screenshot:**  

<img width="1528" height="722" alt="5-3" src="https://github.com/user-attachments/assets/3c692b89-4954-42f1-b493-3b89fce146a3" />


### Lab 4 – Partitioning the CPU into Pipeline Stages (P4)

**Objective:** Organize the CPU logic into separate pipeline stages.

The CPU functionality was distributed across the pipeline stages. This made the design easier to understand and allowed the processor to execute multiple instructions simultaneously.

The main stage organization was:

- @0 – PC and instruction-memory address generation.
- @1 – Instruction fetching, decoding, and immediate extraction.
- @2 – Register-file read operations.
- @3 – ALU execution, branch decision, and register write control.
- @4 and @5 – Added later for memory operations.

The following macros connect the processor to the required hardware blocks:

```tlv
|cpu
   m4+imem(@1)
   m4+rf(@2, @3)
```

**Explanation:**
- `m4+imem(@1)` connects instruction memory at stage @1.
- `m4+rf(@2, @3)` connects the register file for reading at @2 and writing at @3.

**Screenshot:**  

<img width="1530" height="722" alt="5-4" src="https://github.com/user-attachments/assets/c615b5a1-bab4-4241-a596-08e015398c0f" />


### Lab 5 – Register Forwarding (P5)

**Objective:** Resolve data dependencies between instructions.

A data dependency occurs when an instruction requires a value that is being produced by an earlier instruction. If the required value has not yet been updated in the register file, the processor may read an old value.

Register forwarding solves this problem by directly supplying the recently calculated result to the dependent instruction.

Important code:

```tlv
@2
$src1_value[31:0] =
   (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index1)) ?
   >>1$rf_wr_data : $rf_rd_data1;

$src2_value[31:0] =
   (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index2)) ?
   >>1$rf_wr_data : $rf_rd_data2;
```

**Explanation:**
- The processor compares the source register addresses with the previous register-write address.
- If they match and the previous instruction writes a valid result, the forwarded value is selected.
- Otherwise, the value read from the register file is used.

**Result:** Data dependencies can be handled without unnecessarily waiting for the register-file update.

**Screenshot:**  

<img width="1522" height="727" alt="5-5" src="https://github.com/user-attachments/assets/315eff9f-4fc8-4810-a0fd-431d3c6b66bb" />

### Lab 6 – Branch Redirection and Instruction Squashing (P6)

**Objective:** Handle control hazards caused by taken branch instructions.

A branch decision is available only after the branch instruction reaches its execution stage. By that time, subsequent instructions may already have entered the pipeline.

If a branch is taken, instructions fetched from the incorrect sequential path must be invalidated. This process is called instruction squashing.

Important code:

```tlv
// Invalidate instructions following a taken branch
@3
$valid = !(>>1$valid_taken_br || >>2$valid_taken_br);

// Redirect the Program Counter
@0
$pc[31:0] = >>1$reset ? 32'b0 :
            >>3$valid_taken_br ? >>3$br_tgt_pc :
            >>1$inc_pc;
```

**Explanation:**
- `$valid_taken_br` indicates a valid branch that is taken.
- The previous branch-valid signals are checked to invalidate instructions already in the pipeline.
- The PC is redirected to `$br_tgt_pc` when the branch is taken.

**Expected observation:** The processor returns to the branch target instead of continuing along the incorrect sequential path.

**Screenshot:** 

<img width="1533" height="718" alt="5-6" src="https://github.com/user-attachments/assets/fe2ae68f-fa3c-469f-983a-241b729dab4c" />

### Lab 7 – Implementing the Complete ALU Operations (P7)

**Objective:** Extend the ALU to support the required RISC-V arithmetic, logical, comparison, and shift instructions.

The ALU was extended to perform:
- Addition and subtraction.
- AND, OR, and XOR.
- Logical left and right shifts.
- Arithmetic right shifts.
- Signed and unsigned comparisons.
- Immediate-based operations.

Example ALU code:

```tlv
$sltu_rslt[31:0] = {31'b0, $src1_value < $src2_value};
$sltiu_rslt[31:0] = {31'b0, $src1_value < $imm};

$result[31:0] =
   $is_andi ? $src1_value & $imm :
   $is_ori  ? $src1_value | $imm :
   $is_xori ? $src1_value ^ $imm :
   $is_addi ? $src1_value + $imm :
   $is_add  ? $src1_value + $src2_value :
   $is_sub  ? $src1_value - $src2_value :
   $is_sll  ? $src1_value << $src2_value[4:0] :
   $is_srl  ? $src1_value >> $src2_value[4:0] :
   $is_sltu ? $sltu_rslt :
   32'bx;
```

The complete implementation also included the other decoded ALU operations, including SRA, SRAI, SLT, SLTI, LUI, and AUIPC.

**Explanation:** The decoder identifies the instruction type and the ALU selects the corresponding operation. The result is then made available for register write-back or address calculation.

**Screenshot:**  

<img width="1527" height="726" alt="5-7" src="https://github.com/user-attachments/assets/70c6cc24-560e-46b3-b7b9-5f4ef60f784a" />


### Lab 8 – Implementing JAL and JALR Instructions (P8)

**Objective:** Add jump instruction support to the pipelined processor.

The RISC-V jump instructions change the normal sequential execution flow.

- **JAL:** Jump to a PC-relative target address and save the return address.
- **JALR:** Jump to an address calculated from a source register and an immediate value.

Important code:

```tlv
// JALR target address
@3
$jalr_tgt_pc[31:0] = $src1_value + $imm;

// Valid jump indication
$valid_jump = $valid && ($is_jal || $is_jalr);
```

The jump control signals were also included in the pipeline-valid logic to squash instructions fetched from the wrong path.

**Explanation:** The processor calculates the target address and redirects the PC when a valid jump is executed.

**Screenshot:**  

<img width="1533" height="716" alt="5-8" src="https://github.com/user-attachments/assets/2ac3cef0-5ac1-4e4b-97eb-424033a537b2" />


### Lab 9 – Implementing Load and Store Instructions (P9)

**Objective:** Connect data memory to the processor and implement memory read and write operations.

This lab extended the CPU with a data-memory interface.

**Store instructions:** Transfer data from a register into memory.

**Load instructions:** Read data from memory and transfer it into a destination register.

Important code:

```tlv
// Identify load instructions
$is_load = $is_lb || $is_lh || $is_lw ||
           $is_lbu || $is_lhu;

// Identify a valid load
$valid_load = $valid && $is_load;

// Data memory interface
@4
$dmem_wr_en = $is_s_instr && $valid;
$dmem_addr[3:0] = $result[5:2];
$dmem_wr_data[31:0] = $src2_value;
$dmem_rd_en = $valid_load;

// Capture memory output
@5
$ld_data[31:0] = $dmem_rd_data;
```

Register write-back was extended so that loaded data could be written into the destination register:

```tlv
$rf_wr_en = ($rd_valid && $valid && $rd != 5'd0)
            || >>2$valid_load;

$rf_wr_index[4:0] = >>2$valid_load ? >>2$rd : $rd;

$rf_wr_data[31:0] = >>2$valid_load ? >>2$ld_data : $result;
```

The data-memory macro was added:

```tlv
m4+dmem(@4)
```

**Explanation:**
- `$dmem_wr_en` enables memory writes.
- `$dmem_rd_en` enables memory reads.
- `$dmem_addr` selects the memory location.
- `$dmem_wr_data` provides the value to be stored.
- `$ld_data` captures the value returned by data memory.
- The register-file write logic selects loaded data when the instruction is a load.

**Expected result:** The value 45 is stored into memory and then loaded back into register `x15`.

**Screenshot:**  

<img width="1516" height="717" alt="Screenshot 2026-12-02 164125" src="https://github.com/user-attachments/assets/6e86befd-a1b7-41ff-b587-ec380398c595" />

### Lab 10 – Final Pipelined CPU Verification (P10)

**Objective:** Verify the complete processor after integrating all the pipeline features.

The final test program performs the following operations:

1. Initializes the sum register.
2. Initializes the loop counter.
3. Sets the loop limit to 10.
4. Adds the counter value to the accumulated sum.
5. Increments the counter.
6. Uses BLT to repeat the loop while the counter is less than 10.
7. Copies the final sum into register `x10`.
8. Stores the result into data memory.
9. Loads the stored result into register `x15`.
10. Executes a JAL instruction.

The mathematical result is:

`1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45`

The final testbench condition is:

```tlv
*passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
*failed = 1'b0;
```

**Explanation:** The testbench checks whether register `x15` contains the expected value 45. If the comparison succeeds, the test passes.

**Screenshot:**  

<img width="1526" height="703" alt="Screenshot 2026-12-02 164547" src="https://github.com/user-attachments/assets/65888239-01ed-495f-93a9-b78f903f37b5" />

<img width="1523" height="718" alt="Screenshot 2026-12-02 164733" src="https://github.com/user-attachments/assets/1d265b45-0190-4d88-b663-7b25315192bf" />

---

## 6. Errors Encountered and Their Corrections

During the implementation, several syntax, pipeline-scope, and simulation issues were encountered. These errors helped us understand the importance of TL-Verilog syntax and pipeline-stage organization.

### Error 1 – Multiple Assignments to `$valid`

**Error message:**

```text
RISKY_ERROR (MULT-ASSIGN)
Multiple assignments to |cpu$valid
```

**Cause:** The `$valid` signal was assigned in more than one location.

**Correction:** The valid-signal logic was consolidated into one assignment in the appropriate pipeline stage. Branch, load, and jump hazard conditions were combined into that assignment.

### Error 2 – Pipeline Scope Error

**Error message:**

```text
FATAL_ERROR (NO-PIPE)
Stage scope must be within explicit pipeline scope.
```

**Cause:** A pipeline stage or macro was placed outside the explicit `|cpu` pipeline scope.

**Correction:** The IMEM, RF, and DMEM macros were placed inside the CPU pipeline scope.

### Error 3 – Indentation Error

**Error message:**

```text
SYNTAX_ERROR (INDENT)
Indentation is not a multiple of 3.
```

**Cause:** TL-Verilog uses structured indentation to identify pipeline and stage scopes.

**Correction:** The code indentation was corrected using multiples of three spaces:

- 3 spaces for `|cpu`.
- 6 spaces for pipeline stages and macros.
- 9 spaces for signals inside a stage.

### Error 4 – Verilator Did Not Recognize TL-Verilog Directives

**Error message:**

```text
Define or directive not defined: `tlv
```

**Cause:** TL-Verilog source was being processed directly as Verilog.

**Correction:** The source was processed through the Makerchip/SandPiper TL-Verilog flow before Verilator simulation.

### Error 5 – Immediate Value Width Warning

**Error message:**

```text
Too many digits for 32 bit number
```

**Cause:** The branch immediate was written in a binary representation that produced a width warning.

**Correction:** The immediate representation and instruction encoding were checked against the assembler macro's expected format.

### Error 6 – Syntax Error in Generated HDL

**Cause:** A syntax or indentation problem in the TL-Verilog source can propagate into the generated SystemVerilog.

**Correction:** The original TL-Verilog source and the reported preprocessed line were checked. The correction was made in the source rather than directly editing generated HDL.

### Error 7 – Unused Signal Warning

**Warning:**

```text
UNUSED-SIG
```

**Cause:** A signal such as `$funct7` was declared but was not used in a particular implementation stage.

**Correction:** The decoder and ALU signal usage were checked. An unused-signal warning was distinguished from a compilation-stopping error.

---

## 7. Final Verification and Expected Results

The final test program calculates the sum of integers from 1 to 9, stores the result in data memory, and loads it back into register `x15`.

| Register / Memory | Expected value | Meaning |
|---|---:|---|
| `x10` | 45 | Final sum |
| `x14` | 45 | Accumulated sum |
| `x15` | 45 | Loaded result |
| Memory word 1 | 45 | Stored result |
| `x7` | `0x2C` | JAL return address |

**Expected verification result:**

```text
*passed = 1
```

The value 45 is equal to `0x2D` in hexadecimal.

**Note:** The final register and memory values should be confirmed in the actual simulation waveform. A simulation-completed message alone does not establish that every testbench condition passed.

| Signal | What it represents | What to check in the waveform |
|---|---|---|
| `clk` | Clock signal | Repeated clock transitions during simulation |
| `reset` | CPU reset | Reset is asserted initially and then released |
| `imem_rd_addr` | Instruction-memory read address | Address changes as instructions are fetched |
| `instr` | Current instruction | Instruction values change during program execution |
| `result` | ALU result | Values change according to the operation being executed |
| `src1_value`, `src2_value` | ALU source operands | Operand values correspond to the instruction inputs |
| `rf_wr_en` | Register-file write enable | Goes high when a result is written to a destination register |
| `rf_wr_data` | Register-file write data | Carries the value being written back |
| `taken_br` | Branch decision | Indicates whether the branch condition is true |
| `valid_taken_br` | Valid branch decision | Confirms that a branch is taken by a valid instruction |
| `dmem_wr_en` | Data-memory write enable | Pulses when a store instruction writes to memory |
| `dmem_wr_data` | Data sent to data memory | The observed waveform shows `0x0000002D` during the store operation |
| `dmem_rd_en` | Data-memory read enable | Should assert for the load instruction |
| `dmem_rd_data` | Data returned from data memory | Check that the loaded value is returned correctly |

## 8. Conclusion

Day 5 extended the basic RISC-V processor developed in Day 4 into a pipelined CPU using TL-Verilog.

The implementation covered pipeline organization, valid-signal generation, register forwarding, branch redirection, instruction squashing, ALU operations, jump instructions, and data-memory access.

The debugging process also provided practical experience with TL-Verilog indentation rules, pipeline scopes, signal assignments, instruction encoding, and the Makerchip simulation flow.

By completing the labs, we gained a better understanding of how a pipelined RISC-V processor executes instructions, handles dependencies and control hazards, and performs memory operations.

---

# 9. Complete Final TL-Verilog Code

The following section contains the integrated final implementation for the Day 5 pipelined RISC-V CPU.
`
\m4_TLV_version 1d: tl-x.org

\SV
   m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
   m4_makerchip_module

\TLV

   //================================
   // TEST PROGRAM: SUM 1 TO 9
   //================================

   m4_asm(ADD, r10, r0, r0)
   m4_asm(ADD, r14, r10, r0)
   m4_asm(ADDI, r12, r10, 1010)
   m4_asm(ADD, r13, r10, r0)
   m4_asm(ADD, r14, r13, r14)
   m4_asm(ADDI, r13, r13, 1)
   m4_asm(BLT, r13, r12, 1111111111000)
   m4_asm(ADD, r10, r14, r0)
   m4_asm(SW, r0, r10, 10000)
   m4_asm(LW, r15, r0, 10000)
   m4_asm(JAL, r7, 0)

   m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)

   //================================
   // CPU PIPELINE
   //================================

   |cpu
      @0
         $reset = *reset;

         $pc[31:0] = >>1$reset ? 32'd0 :
                     >>3$valid_taken_br ? >>3$br_tgt_pc :
                     >>3$valid_load ? >>3$inc_pc :
                     >>3$valid_jump && >>3$is_jal ? >>3$br_tgt_pc :
                     >>3$valid_jump && >>3$is_jalr ? >>3$jalr_tgt_pc :
                     >>1$inc_pc;

         $imem_rd_en = !$reset;
         $imem_rd_addr[M4_IMEM_INDEX_CNT - 1:0] = $pc[M4_IMEM_INDEX_CNT + 1:2];

      @1
         $inc_pc[31:0] = $pc + 32'd4;
         $instr[31:0] = $imem_rd_data[31:0];

         // Instruction type decoding
         $is_i_instr = ($instr[6:2] ==? 5'b0000x) ||
                       ($instr[6:2] ==? 5'b001x0) ||
                       ($instr[6:2] ==? 5'b11001) ||
                       ($instr[6:2] ==? 5'b11100);

         $is_r_instr = ($instr[6:2] ==? 5'b01011) ||
                       ($instr[6:2] ==? 5'b011x0) ||
                       ($instr[6:2] ==? 5'b10100);

         $is_s_instr = ($instr[6:2] ==? 5'b0100x);
         $is_b_instr = ($instr[6:2] ==? 5'b11000);
         $is_j_instr = ($instr[6:2] ==? 5'b11011);
         $is_u_instr = ($instr[6:2] ==? 5'b0x101);

         // Immediate generation
         $imm[31:0] = $is_i_instr ? {{21{$instr[31]}}, $instr[30:20]} :
                      $is_s_instr ? {{21{$instr[31]}}, $instr[30:25], $instr[11:7]} :
                      $is_b_instr ? {{20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0} :
                      $is_u_instr ? {$instr[31:12], 12'b0} :
                      $is_j_instr ? {{12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0} :
                      32'b0;

         $funct7_valid = $is_r_instr;
         ?$funct7_valid
            $funct7[6:0] = $instr[31:25];

         $rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;
         ?$rs2_valid
            $rs2[4:0] = $instr[24:20];

         $rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         ?$rs1_valid
            $rs1[4:0] = $instr[19:15];

         $funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         ?$funct3_valid
            $funct3[2:0] = $instr[14:12];

         $rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;
         ?$rd_valid
            $rd[4:0] = $instr[11:7];

         $opcode[6:0] = $instr[6:0];
         $dec_bits[10:0] = {$funct7[5], $funct3, $opcode};

         // Instruction decoding
         $is_lui   = $dec_bits ==? 11'bx_xxx_0110111;
         $is_auipc = $dec_bits ==? 11'bx_xxx_0010111;
         $is_jal   = $dec_bits ==? 11'bx_xxx_1101111;
         $is_jalr  = $dec_bits ==? 11'bx_000_1100111;

         $is_beq   = $dec_bits ==? 11'bx_000_1100011;
         $is_bne   = $dec_bits ==? 11'bx_001_1100011;
         $is_blt   = $dec_bits ==? 11'bx_100_1100011;
         $is_bge   = $dec_bits ==? 11'bx_101_1100011;
         $is_bltu  = $dec_bits ==? 11'bx_110_1100011;
         $is_bgeu  = $dec_bits ==? 11'bx_111_1100011;

         $is_load  = $dec_bits ==? 11'bx_xxx_0000011;

         $is_sb    = $dec_bits ==? 11'bx_000_0100011;
         $is_sh    = $dec_bits ==? 11'bx_001_0100011;
         $is_sw    = $dec_bits ==? 11'bx_010_0100011;

         $is_addi  = $dec_bits ==? 11'bx_000_0010011;
         $is_slti  = $dec_bits ==? 11'bx_010_0010011;
         $is_sltiu = $dec_bits ==? 11'bx_011_0010011;
         $is_xori  = $dec_bits ==? 11'bx_100_0010011;
         $is_ori   = $dec_bits ==? 11'bx_110_0010011;
         $is_andi  = $dec_bits ==? 11'bx_111_0010011;

         $is_slli  = $dec_bits ==? 11'b0_001_0010011;
         $is_srli  = $dec_bits ==? 11'b0_101_0010011;
         $is_srai  = $dec_bits ==? 11'b1_101_0010011;

         $is_add   = $dec_bits ==? 11'b0_000_0110011;
         $is_sub   = $dec_bits ==? 11'b1_000_0110011;
         $is_sll   = $dec_bits ==? 11'b0_001_0110011;
         $is_slt   = $dec_bits ==? 11'b0_010_0110011;
         $is_sltu  = $dec_bits ==? 11'b0_011_0110011;
         $is_xor   = $dec_bits ==? 11'b0_100_0110011;
         $is_srl   = $dec_bits ==? 11'b0_101_0110011;
         $is_sra   = $dec_bits ==? 11'b1_101_0110011;
         $is_or    = $dec_bits ==? 11'b0_110_0110011;
         $is_and   = $dec_bits ==? 11'b0_111_0110011;

         $is_jump = $is_jal || $is_jalr;

      @2
         // Register file read
         $rf_rd_en1 = $rs1_valid;
         $rf_rd_index1[4:0] = $rs1;

         $rf_rd_en2 = $rs2_valid;
         $rf_rd_index2[4:0] = $rs2;

         // Register forwarding
         $src1_value[31:0] =
            (>>1$rf_wr_index == $rf_rd_index1) && >>1$rf_wr_en ?
            >>1$rf_wr_data : $rf_rd_data1;

         $src2_value[31:0] =
            (>>1$rf_wr_index == $rf_rd_index2) && >>1$rf_wr_en ?
            >>1$rf_wr_data : $rf_rd_data2;

         $br_tgt_pc[31:0] = $pc + $imm;
         $jalr_tgt_pc[31:0] = $src1_value + $imm;

      @3
         // ALU
         $sltu_rslt[31:0] = $src1_value < $src2_value;
         $sltiu_rslt[31:0] = $src1_value < $imm;

         $result[31:0] =
            $is_andi  ? $src1_value & $imm :
            $is_ori   ? $src1_value | $imm :
            $is_xori  ? $src1_value ^ $imm :
            ($is_addi || $is_load || $is_s_instr) ? $src1_value + $imm :
            $is_slli  ? $src1_value << $imm[5:0] :
            $is_srli  ? $src1_value >> $imm[5:0] :
            $is_and   ? $src1_value & $src2_value :
            $is_or    ? $src1_value | $src2_value :
            $is_xor   ? $src1_value ^ $src2_value :
            $is_add   ? $src1_value + $src2_value :
            $is_sub   ? $src1_value - $src2_value :
            $is_sll   ? $src1_value << $src2_value[4:0] :
            $is_srl   ? $src1_value >> $src2_value[4:0] :
            $is_sltu  ? $sltu_rslt :
            $is_sltiu ? $sltiu_rslt :
            $is_lui   ? {$imm[31:12], 12'b0} :
            $is_auipc ? $pc + $imm :
            $is_jal   ? $pc + 32'd4 :
            $is_jalr  ? $pc + 32'd4 :
            $is_srai  ? {{32{$src1_value[31]}}, $src1_value} >> $imm[4:0] :
            $is_slt   ? ($src1_value[31] == $src2_value[31]) ? $sltu_rslt : {31'b0, $src1_value[31]} :
            $is_sra   ? {{32{$src1_value[31]}}, $src1_value} >> $src2_value[4:0] :
            $is_slti  ? ($src1_value[31] == $imm[31]) ? $sltiu_rslt : {31'b0, $src1_value[31]} :
            32'bx;

         // Branch decision
         $taken_br =
            $is_beq  ? ($src1_value == $src2_value) :
            $is_bne  ? ($src1_value != $src2_value) :
            $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bltu ? ($src1_value < $src2_value) :
            $is_bgeu ? ($src1_value >= $src2_value) :
            1'b0;

         // Pipeline validity
         $valid_taken_br = $valid && $taken_br;
         $valid_load = $valid && $is_load;
         $valid_jump = $valid && $is_jump;

         $valid = !(>>1$valid_taken_br || >>2$valid_taken_br ||
                    >>1$valid_load || >>2$valid_load ||
                    >>1$valid_jump || >>2$valid_jump);

         // Register write
         $rf_wr_en = ($rd_valid && $rd != 5'b0 && $valid) || >>2$valid_load;

         $rf_wr_index[4:0] = >>2$valid_load ? >>2$rd : $rd;
         $rf_wr_data[31:0] = >>2$valid_load ? >>2$ld_data : $result;

      @4
         // Data memory interface
         $dmem_rd_en = $valid_load;
         $dmem_wr_en = $valid && $is_s_instr;

         $dmem_addr[3:0] = $result[5:2];
         $dmem_wr_data[31:0] = $src2_value;

      @5
         // Load data
         $ld_data[31:0] = $dmem_rd_data;

         // Final verification
         *passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
         *failed = 1'b0;

      // CPU macros must remain inside pipeline scope
      m4+imem(@1)
      m4+rf(@2, @3)
      m4+dmem(@4)

   m4+cpu_viz(@4)

\SV
endmodule

---

**Project Status:** Day 5 implementation and final verification documentation.

**Tools Used:** Makerchip, TL-Verilog, SandPiper, and Verilator.
