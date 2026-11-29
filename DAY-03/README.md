
# Day 03 – Digital Logic Design Using TL-Verilog

**Workshop:** RISC-V Based MYTH Workshop  
**Instructor:** Steve Hoover – Founder, Redwood EDA  
**Platform:** Makerchip IDE  
**Hardware Description Language:** Transaction-Level Verilog (TL-Verilog)

---

## 1. Introduction

Day 03 of the RISC-V MYTH Workshop focused on understanding digital logic design and implementing hardware circuits using Transaction-Level Verilog (TL-Verilog).

The session started with fundamental logic gates and gradually progressed towards combinational circuits, sequential logic, pipelining, validity-based control, and hierarchical hardware design.

The practical exercises were performed using the **Makerchip IDE**, an online platform that supports TL-Verilog coding, compilation, simulation, waveform analysis, and automatic pipeline visualization.

### Learning Objectives

- Understand fundamental digital logic gates and Boolean expressions.
- Implement combinational circuits using TL-Verilog.
- Understand arithmetic circuits and multiplexers.
- Explore sequential circuits, flip-flops, and counters.
- Learn pipeline stages and retiming.
- Understand latency, throughput, and high-frequency design.
- Implement validity-based pipeline control.
- Explore clock gating and power optimization concepts.
- Understand hierarchical scopes and hardware replication.
- Use Makerchip visualization tools to analyze hardware designs.

---

## 2. Digital Logic Fundamentals

Digital logic is the foundation of digital electronic systems. It operates using two binary states:

- Logic 0 – LOW
- Logic 1 – HIGH

Logic gates are the basic building blocks used to perform Boolean operations.

### 2.1 Fundamental Logic Gates

The seven basic logic gates are:

| Gate | Boolean Expression | Function |
|---|---|---|
| AND | Y = A · B | HIGH when both inputs are HIGH |
| OR | Y = A + B | HIGH when at least one input is HIGH |
| NOT | Y = A' | Inverts the input |
| NAND | Y = (A · B)' | Complement of AND |
| NOR | Y = (A + B)' | Complement of OR |
| XOR | Y = A ⊕ B | HIGH when inputs are different |
| XNOR | Y = (A ⊕ B)' | HIGH when inputs are equal |

### 2.2 Combined Truth Table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

**NOT Gate**

| A | NOT A |
|---|---|
| 0 | 1 |
| 1 | 0 |

### 2.3 Boolean Operators in Verilog

| Operation | Operator | Example |
|---|---|---|
| Bitwise AND | `&` | `A & B` |
| Bitwise OR | `\|` | `A \| B` |
| Bitwise NOT | `~` | `~A` |
| XOR | `^` | `A ^ B` |
| XNOR | `~^` | `A ~^ B` |
| Logical AND | `&&` | `A && B` |
| Logical OR | `\|\|` | `A \|\| B` |
| Logical NOT | `!` | `!A` |
| Equality | `==` | `A == B` |
| Conditional | `?:` | `S ? A : B` |

**Bitwise vs Logical Operations**

- Bitwise operators operate on individual bits of a vector.
- Logical operators evaluate conditions and produce a single Boolean result.

---

## 3. Combinational Logic Design

A combinational circuit is a circuit whose output depends only on its current inputs.

It does not store previous values and does not require a clock for its logical operation.

Examples:
- Adders
- Multiplexers
- Encoders
- Decoders
- Comparators

### 3.1 Full Adder

A full adder is a combinational circuit that adds three single-bit inputs.

**Inputs:**
- A – First input
- B – Second input
- Cin – Carry input

**Outputs:**
- Sum – Addition result
- Cout – Carry output

**Truth Table**

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

**Boolean Expressions**

```verilog
Sum  = A ^ B ^ Cin;
Cout = (A & B) | (B & Cin) | (A & Cin);
```

**Multi-bit Adder**

Multiple full adders can be connected in cascade to construct a ripple-carry adder.

The carry output of one stage becomes the carry input of the next stage.

For example, four full adders can construct a 4-bit ripple-carry adder.

### 3.2 Multiplexer (MUX)

A multiplexer is a combinational circuit that selects one input from multiple inputs using select signals.

**2:1 Multiplexer**

Inputs: X1, X2  
Select: S  
Output: F

**Truth Table**

| S | Output |
|---|---|
| 0 | X2 |
| 1 | X1 |

**Boolean Expression**

```verilog
F = (S & X1) | (~S & X2);
```

**TL-Verilog Implementation**

```verilog
$out = $sel ? $in1 : $in2;
```

- When `$sel = 1`, the output selects `$in1`.
- When `$sel = 0`, the output selects `$in2`.

A larger multiplexer can be constructed using multiple smaller multiplexers.

### 3.3 Combinational Calculator

A combinational calculator was implemented to perform four arithmetic operations.

1. Addition
2. Subtraction
3. Multiplication
4. Division

The operation is selected using a 2-bit opcode.

**TL-Verilog Implementation**

```verilog
|calc
   @1
      $reset = *reset;

      $val1[31:0] = $rand1[3:0];
      $val2[31:0] = $rand2[3:0];
      $op[1:0] = $rand3[1:0];

      $sum[31:0]  = $val1 + $val2;
      $diff[31:0] = $val1 - $val2;
      $prod[31:0] = $val1 * $val2;

      $qout[31:0] = ($val2 != 0) ?
                     ($val1 / $val2) : 32'hDEAD_BEEF;

      $out[31:0] = ($op == 2'b00) ? $sum  :
                   ($op == 2'b01) ? $diff :
                   ($op == 2'b10) ? $prod :
                                    $qout;
```

**Opcode Mapping**

| Opcode | Operation |
|---|---|
| 00 | Addition |
| 01 | Subtraction |
| 10 | Multiplication |
| 11 | Division |

All arithmetic results are calculated in parallel. The opcode determines which result is selected as the output.

A zero-divisor check is included to avoid division by zero.

---

## 4. Makerchip IDE Introduction

Makerchip is an online hardware design platform used to write, compile, simulate, and visualize TL-Verilog designs.

### Features

- TL-Verilog code editor
- Compilation and error reporting
- Waveform simulation
- NAV-TLV pipeline diagram
- RTL and Timing Abstract views
- VIZ graphical visualization

The initial exercise involved opening the Pythagoras example and exploring the Makerchip environment.

**Screenshot – Makerchip IDE**

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f2000919-bb9a-4194-9b74-461de7abd5cc" />


---

## 5. TL-Verilog Combinational Implementations

TL-Verilog provides a simplified way of expressing hardware operations using pipeline signals.

Signals are generally represented using the `$` prefix.

### 5.1 Basic Logic Operations

**Implementation**

```verilog
$out = !$in1;          // NOT
$out = $in1 && $in2;   // Logical AND
$out = $in1 || $in2;   // Logical OR
$out = $in1 ^ $in2;    // XOR
```

These expressions demonstrate basic Boolean operations using TL-Verilog.

<img width="1920" height="969" alt="logic gates" src="https://github.com/user-attachments/assets/0a5820c2-40b0-434f-b8f9-22f1c3f412a3" />


### 5.2 Vector Operations

A vector is a group of bits represented as a single signal.

**Implementation**

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

**Signal Interpretation**

| Signal | Width | Description |
|---|---|---|
| `$in1[3:0]` | 4 bits | First operand |
| `$in2[3:0]` | 4 bits | Second operand |
| `$out[4:0]` | 5 bits | Addition result |

A 5-bit output is required because adding two 4-bit unsigned numbers can generate a carry.

**Screenshot – Vector Operations**

<img width="1920" height="918" alt="vector" src="https://github.com/user-attachments/assets/2f7c0ba0-250a-4260-95da-bdf8efeb9307" />


### 5.3 Multiplexer Implementation

```verilog
$out = $sel ? $in1 : $in2;
```

This conditional expression implements a 2:1 multiplexer.

<img width="1920" height="965" alt="mux" src="https://github.com/user-attachments/assets/53b7ff53-7f84-477d-af88-b9dc08b02b62" />


## 6. Sequential Logic Design

Sequential circuits depend on both present inputs and previously stored values.

Unlike combinational circuits, they contain memory elements and use a clock to synchronize state changes.

Examples:
- Flip-flops
- Registers
- Counters
- Shift registers

### 6.1 Clock and Flip-Flops

A flip-flop is a sequential storage element that stores one bit of information.

It captures input data at a specified clock edge.

**Important Concepts**

- Clock: Synchronizes sequential operations.
- Reset: Initializes the circuit to a known state.
- State: The currently stored value.
- Feedback: Uses a previous output as an input for the next operation.

### 6.2 Fibonacci Sequence

The Fibonacci sequence demonstrates how sequential circuits use previous values to calculate new values.

Mathematical expression:

```text
F(n) = F(n-1) + F(n-2)
```
<img width="1920" height="972" alt="fibonacci" src="https://github.com/user-attachments/assets/48f25569-016c-4777-87a8-1493464f757d" />

**TL-Verilog Implementation**

```verilog
$num[31:0] = $reset ? 1 : (>>1$num + >>2$num);
```

**Understanding the Code**

| Expression | Meaning |
|---|---|
| `$num[31:0]` | 32-bit pipeline signal |
| `$reset` | Reset condition |
| `>>1$num` | Value from one cycle earlier |
| `>>2$num` | Value from two cycles earlier |
| `?:` | Conditional operator |

The `>>` operator is used to refer to previous pipeline values.

### 6.3 Counter Circuit

A counter increments its stored value during successive clock cycles.

**TL-Verilog Implementation**

```verilog
$num[31:0] = $reset ? 0 : (>>1$num + 1);
```

**Operation**

1. Reset initializes the counter to zero.
2. The previous value is incremented by one.
3. The updated value is retained for the next cycle.


This demonstrates sequential feedback.

### 6.4 Sequential Calculator

The combinational calculator was modified to introduce feedback.

```verilog
$val1[31:0] = >>1$out;
$val2[31:0] = $rand2[3:0];
$op[1:0]    = $rand3[1:0];
```

The previous output is used as the first operand in the next cycle.

This converts the calculator into a sequential design.

---
<img width="1920" height="972" alt="sequential calculator" src="https://github.com/user-attachments/assets/fd0cf5c7-d31b-45fc-989e-3814cfa426f1" />

## 7. Pipelining and Pipeline Retiming

### 7.1 Introduction to Pipelining

Pipelining divides a large computation into smaller stages.

Each stage performs a portion of the operation, and intermediate results move between stages through pipeline registers.

**Advantages**

- Increases potential operating frequency.
- Improves transaction throughput.
- Reduces combinational delay per stage.
- Allows multiple transactions to be processed simultaneously.

### 7.2 Pythagoras Pipeline

The Pythagoras theorem is used to demonstrate a multi-stage pipeline.

Mathematical expression:

```text
c = sqrt(a² + b²)
```

The computation is divided into three stages.

| Stage | Operation |
|---|---|
| Stage 1 | Calculate a² and b² |
| Stage 2 | Add the squared values |
| Stage 3 | Calculate the square root |

**Pipeline Operation**

- Stage 1 calculates the squares.
- Stage 2 adds the intermediate results.
- Stage 3 generates the final square root.

**Screenshot – Pythagoras Pipeline**

![Pythagoras Pipeline](images/pythagoras_pipeline.png)

### 7.3 Pipeline Retiming

Pipeline retiming involves changing the distribution of operations across pipeline stages.

In TL-Verilog, `@` represents a pipeline stage.

Example:

```verilog
@1
   $aa_sq[31:0] = $aa * $aa;
```

The square operation is assigned to stage 1.

Changing the stage assignments allows operations to be distributed across different stages.

TL-Verilog automatically manages the required pipeline connections based on signal dependencies.

### 7.4 High-Frequency Design

Consider the complete Pythagoras calculation:

```text
c = sqrt(a² + b²)
```

If all operations are performed in one clock cycle, the circuit must complete:

1. Squaring the first input.
2. Squaring the second input.
3. Adding both results.
4. Computing the square root.

This creates a longer combinational path.

By dividing the calculation into three stages, the delay is distributed across the pipeline.

**Example of Pipeline Execution**

| Clock Cycle | Stage 1 | Stage 2 | Stage 3 |
|---|---|---|---|
| 1 | A | - | - |
| 2 | B | A | - |
| 3 | C | B | A |
| 4 | D | C | B |

Different transactions are processed simultaneously in different stages.

**Important Terms**

- Latency: Time taken by a transaction to travel from input to output.
- Throughput: Number of transactions completed per unit time.
- Critical Path: Longest combinational delay between sequential elements.
- Clock Period: Minimum time allowed for a synchronous stage to complete its operation.

Pipelining can improve throughput and operating frequency, but it may increase latency and hardware area.

---

## 8. Pipeline Signals and Identifiers

TL-Verilog uses specific symbols to represent pipeline scopes, hierarchical scopes, and timing relationships.

| Notation | Description |
|---|---|
| `$signal` | Pipeline signal |
| `|name` | Pipeline scope |
| `/name` | Hierarchical scope |
| `@n` | Pipeline stage |
| `?$valid` | Validity-based conditional scope |
| `*reset` | External interface signal |
| `>>1$signal` | Previous-cycle value |
| `>>2$signal` | Value from two cycles earlier |

### Pipeline Diagram Practice

A pipeline diagram was reproduced using the Makerchip environment.

The exercise involved understanding:

- Pipeline stages.
- Signal dependencies.
- Unassigned values.
- Movement of transactions across stages.

The reproduced diagram contained four unassigned values and six pipeline stages, matching the structure demonstrated during the workshop.

**Screenshot – Pipeline Diagram**

![Pipeline Diagram](images/pipeline_retiming.png)

---

## 9. Integrating Counter and Calculator Pipeline

The counter and calculator exercises were combined to understand how multiple hardware operations can work together.

The combined design demonstrates:

- Sequential state.
- Arithmetic operations.
- Counter logic.
- Pipeline stages.
- Signal dependencies.
- Waveform analysis.

This exercise helped understand how multiple functional blocks can be organized within a single hardware design.

---

## 10. Two-Cycle Calculator

The calculator was further modified by dividing the operation into two pipeline stages.

### Stage 1 – Arithmetic Operations

- Obtain the operands.
- Perform addition.
- Perform subtraction.
- Perform multiplication.
- Perform division.

### Stage 2 – Result Selection

- Check the opcode.
- Select the corresponding arithmetic result.
- Generate the final output.

**TL-Verilog Implementation**

```verilog
|calc
   @1
      $reset = *reset;

      $val1[31:0] = >>2$out;
      $val2[31:0] = $rand2[3:0];
      $op[1:0]    = $rand3[1:0];

      $sum[31:0]  = $val1 + $val2;
      $diff[31:0] = $val1 - $val2;
      $prod[31:0] = $val1 * $val2;

      $qout[31:0] = ($val2 != 0) ?
                     ($val1 / $val2) : 32'hDEAD_BEEF;

   @2
      $cal[31:0] = ($op == 2'b00) ? $sum  :
                   ($op == 2'b01) ? $diff :
                   ($op == 2'b10) ? $prod :
                                    $qout;

      $out = ($reset) ? 32'b0 : $cal;
```

The arithmetic calculations are assigned to stage 1, while the selection operation is assigned to stage 2.

**Note:** This is the conceptual two-stage datapath. The opcode and intermediate operands/results must be aligned with their corresponding transaction in the actual implementation.

**Screenshot – Two-Cycle Calculator**

![Two Cycle Calculator](images/two_cycle_calculator.png)

---

## 11. Validity in TL-Verilog

Validity indicates whether a pipeline transaction contains meaningful data.

It is particularly useful when designing pipelines because not every clock cycle necessarily contains a valid transaction.

**Syntax**

```verilog
?$valid
   @1
      // Logic for valid transactions
```

When validity is asserted, the logic inside the scope is associated with a valid transaction.

When validity is deasserted, the transaction is treated as invalid.

### 11.1 Advantages of Validity

- Identifies meaningful transactions.
- Simplifies pipeline control.
- Helps manage inactive pipeline cycles.
- Supports conditional processing.
- Helps avoid treating invalid data as meaningful results.

### 11.2 Validity and Clock Gating

Clock gating is a power optimization technique used to reduce unnecessary clock switching.

The clock drives sequential elements such as flip-flops.

Reducing unnecessary clock transitions can reduce dynamic power consumption.

**Relationship between Validity and Clock Gating**

| Validity | Clock Gating |
|---|---|
| Identifies meaningful transactions | Controls clock delivery |
| Used for transaction management | Used for power optimization |
| Controls validity-dependent logic | Controls sequential element clock activity |

Validity can provide information useful for power optimization, but validity and clock gating are not the same thing.

---

## 12. Pythagoras Pipeline with Validity

The Pythagoras pipeline was extended by introducing validity-based control.

This exercise combines pipeline stages, reset handling, and sequential accumulation.

### 12.1 TL-Verilog and SystemVerilog Sections

**TL-Verilog Version**

```verilog
\m5_TLV_version 1d: tl-x.org
```

Specifies the TL-Verilog version information.

**SystemVerilog Section**

```verilog
\SV
   `include "sqrt32.v";
   m4_include_lib(https://raw.githubusercontent.com/stevehoover/makerchip_examples/refs/heads/master/pythagoras_viz.tlv)

   m5_makerchip_module
```

The SystemVerilog section allows conventional SystemVerilog declarations and external libraries to be included.

- `sqrt32.v` provides square-root functionality.
- `m4_include_lib` includes the external visualization library.
- `m5_makerchip_module` provides Makerchip module infrastructure.

**TL-Verilog Section**

```verilog
\TLV
```

This section contains the TL-Verilog design and pipeline logic.

### 12.2 Reset Mapping

```verilog
$reset = *reset;
```

This connects the external reset interface signal to the TL-Verilog pipeline signal.

### 12.3 Pythagoras Implementation

```verilog
|calc
   ?$valid
      @1
         $aa_sq[7:0] = $aa[3:0] ** 2;
         $bb_sq[7:0] = $bb[3:0] ** 2;

      @2
         $cc_sq[8:0] = $aa_sq + $bb_sq;

      @3
         $cc[4:0] = sqrt($cc_sq);
```

**Pipeline Breakdown**

| Stage | Operation |
|---|---|
| @1 | Calculate the squares |
| @2 | Add the squared values |
| @3 | Calculate the square root |

The validity scope associates the computation with valid transactions.

### 12.4 Accumulating the Result

```verilog
@4
   $tot_dist[63:0] = $reset ? '0 :
                     $valid ? >>1$tot_dist + $cc :
                              $RETAIN;
```

This maintains an accumulated distance.

- During reset, the accumulator becomes zero.
- For a valid transaction, the new distance is added to the previous total.
- Otherwise, `$RETAIN` preserves the previous state.

### 12.5 Visualization and Logging

```verilog
m5+pythagorean_viz_and_log(1)
```

This invokes the Pythagoras visualization and logging functionality.

**Screenshot – Pythagoras with Validity**


---

## 13. Two-Cycle Calculator with Validity

The two-cycle calculator was extended using validity-based pipeline control.

The objective was to ensure that the output is considered meaningful only when the corresponding transaction is valid.

**Concepts Demonstrated**

- Two-stage calculator architecture.
- Arithmetic operations.
- Opcode-based result selection.
- Validity propagation.
- Reset handling.
- Pipeline output control.

Validity helps distinguish meaningful results from inactive pipeline cycles.

<img width="1920" height="989" alt="va;idity" src="https://github.com/user-attachments/assets/30d2a19a-e4b9-41c3-9959-2984a604e926" />


---

## 14. Makerchip Visualization – VIZ Tab

Makerchip provides graphical tools for understanding hardware simulation.

The NAV-TLV diagram is generated automatically from the pipeline scopes, stage assignments, and signal dependencies.

The VIZ tab provides a separate graphical visualization using visualization code.

### 14.1 The `\viz_js` Block

The `\viz_js` block allows custom JavaScript-based graphical visualization.

It uses Fabric.js drawing functionality to display simulation data and graphical objects.

### 14.2 Components of Visualization

| Component | Purpose |
|---|---|
| `box` | Defines visualization area |
| `init()` | Initializes graphical objects |
| `render()` | Updates objects during simulation |
| `where` | Defines visualization positioning |

### 14.3 Accessing Signal Values

```javascript
'$out'.asInt()       // Read as integer
'$valid'.asBool()    // Read as Boolean
'$out'.asHexStr()    // Read as hexadecimal
```

Previous-stage signals can also be accessed using stage references.

```javascript
'>>1$out'
```

### 14.4 Calculator Visualization Example

```javascript
@2
   $out[31:0] = ...;

   \viz_js
      box: {width: 260, height: 110, fill: "#fcf5ee", stroke: "gray"},
      init() {
         return {
            txt: new fabric.Text("", {
               left: 10, top: 10,
               fontSize: 16,
               fontFamily: "Courier New",
            })
         }
      },
      render() {
         this.obj.txt.set({text:
            "val1: " + '$val1'.asInt() + "\n" +
            "val2: " + '$val2'.asInt() + "\n" +
            "op:   " + '$op'.asInt() + "\n" +
            "out:  " + '$out'.asInt()
         })
         return []
      },
```

### 14.5 Steps to Enable Visualization

1. Complete the TL-Verilog implementation.
2. Compile the design.
3. Verify that there are no compilation errors.
4. Add the `\viz_js` block at the appropriate scope.
5. Compile again.
6. Open the VIZ tab.
7. Run the simulation and observe the changing signal values.

**Common Issue**

If Makerchip displays "This model has no visualization", check whether a valid `\viz_js` block has been included.



## 15. Hierarchical Design in TL-Verilog

Hierarchy organizes a large hardware design into smaller and reusable structures.

It allows repeated hardware operations to be represented without writing duplicate code.

### 15.1 Scope Types

| Notation | Description |
|---|---|
| `|name` | Pipeline scope |
| `/name` | Hierarchical scope |
| `@n` | Pipeline stage |

### 15.2 Distance Calculation

Consider calculating the distance from the origin:

```text
Distance = sqrt(x² + y²)
```

Instead of writing separate squaring logic for each coordinate, hierarchical replication allows the same logic to be instantiated for multiple coordinates.

**TL-Verilog Implementation**

```verilog
\TLV
   |calc
      /coord[1:0]
         @1
            $sq[9:0] = $value[3:0] ** 2;

      @2
         $cc_sq[10:0] = /coord[0]$sq + /coord[1]$sq;

      @3
         $cc[4:0] = sqrt($cc_sq);
```

### 15.3 Understanding Hierarchical Replication

```verilog
/coord[1:0]
```

Creates two coordinate instances:

```text
/coord[0]
/coord[1]
```

Each instance performs the same squaring operation independently.

This is conceptually similar to using generate constructs or arrays of module instances in conventional Verilog.

### 15.4 Accessing Hierarchical Signals

Within the same scope:

```verilog
$sq
```

Accessing signals from different scopes:

```verilog
/coord[0]$sq
/coord[1]$sq
```

These references allow results from different instances to be combined.

### 15.5 Advantages of Hierarchical Design

- Reduces repetitive code.
- Supports hardware replication.
- Improves design organization.
- Makes complex designs easier to understand.
- Improves scalability and maintainability.

## 16. Important Concepts Learned

| Topic | Concepts |
|---|---|
| Digital Logic | Logic gates, truth tables, Boolean algebra |
| Combinational Logic | Full adders, multiplexers |
| Arithmetic Circuits | Addition, subtraction, multiplication, division |
| Vector Operations | Signal widths and bit vectors |
| Sequential Logic | Clock, flip-flops, reset, feedback |
| Sequential Circuits | Fibonacci sequence and counters |
| Pipelining | Pipeline stages and registers |
| Pipeline Performance | Latency, throughput, critical path |
| Retiming | Redistribution of operations across stages |
| Validity | Transaction management |
| Power Optimization | Clock gating concepts |
| Visualization | Waveforms, NAV-TLV, VIZ |
| Hierarchical Design | Scope creation and hardware replication |

---

## 17. Key Takeaways

Day 03 provided practical experience in digital hardware design using TL-Verilog and Makerchip.

The major learning outcomes were:

1. Understanding how basic logic gates form complex digital circuits.
2. Implementing combinational circuits such as full adders and multiplexers.
3. Understanding the difference between combinational and sequential logic.
4. Learning how flip-flops and feedback enable sequential operations.
5. Understanding how pipelining improves throughput and operating frequency.
6. Exploring validity-based transaction management.
7. Understanding the relationship between validity and clock gating.
8. Using Makerchip's NAV-TLV and VIZ tools to analyze hardware.
9. Learning hierarchical design and hardware replication.

---

## 18. Conclusion

Day 03 established a foundation for understanding digital hardware architecture through practical TL-Verilog implementations.

The workshop progressed from basic logic gates to combinational circuits, sequential systems, pipelined datapaths, validity-based control, and hierarchical design.

One of the most important concepts learned was how TL-Verilog simplifies pipeline design by allowing operations to be described according to their intended stages.

The exercises performed using Makerchip helped connect theoretical digital electronics concepts with practical hardware implementation.

These concepts form an important foundation for understanding processor datapaths, control logic, and the internal organization of RISC-V processors.

---

**Workshop:** RISC-V Based MYTH Workshop  
**Day:** 03  
**Instructor:** Steve Hoover  
**Platform:** Makerchip IDE  
**Technology:** TL-Verilog
