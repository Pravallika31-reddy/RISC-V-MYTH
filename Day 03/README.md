
# Day 03 – Digital Logic Design Using TL-Verilog

## Workshop Information

| Detail | Description |
|---|---|
| Workshop | RISC-V Based MYTH Workshop |
| Instructor | Steve Hoover – Founder, Redwood EDA |
| Platform | Makerchip IDE |
| Hardware Description Language | Transaction-Level Verilog (TL-Verilog) |
| Day | 03 |

---

# 1. Introduction

Day 03 of the RISC-V Based MYTH Workshop focused on digital logic design using Transaction-Level Verilog (TL-Verilog).

The session introduced the fundamentals of digital circuits and demonstrated how hardware functionality can be described, simulated, and visualized using Makerchip IDE.

The learning progressed from basic logic gates to arithmetic circuits, multiplexers, sequential logic, pipelining, and transaction-based hardware design.

An important part of the session was understanding how hardware operations are organized across pipeline stages and how TL-Verilog helps describe these operations.

## Learning Objectives

- Understand fundamental digital logic operations.
- Explore combinational and sequential circuit design.
- Implement arithmetic operations using hardware descriptions.
- Understand signal widths and vector operations.
- Learn the basics of TL-Verilog syntax.
- Understand pipeline stages, latency, and throughput.
- Explore validity and transaction-based design.
- Compare SystemVerilog and TL-Verilog.

---

# 2. Understanding TL-Verilog

## 2.1 What is TL-Verilog?

TL-Verilog stands for Transaction-Level Verilog. It is an extension of Verilog designed to make hardware design easier, particularly when working with pipelined architectures.

Traditional RTL descriptions often require designers to manage pipeline registers and signal movement explicitly.

TL-Verilog introduces a transaction-oriented approach that helps organize signals and operations across pipeline stages.

## 2.2 Why is TL-Verilog Used?

In digital hardware, complex operations are often divided into smaller stages.

TL-Verilog helps:
- Represent pipeline stages clearly.
- Organize signals according to transactions.
- Reduce manual pipeline bookkeeping.
- Describe hardware operations in a structured way.
- Explore pipeline behavior through Makerchip visualization.

## 2.3 Introduction to Makerchip IDE

Makerchip is an online development environment used to write, simulate, and visualize hardware designs.

It provides an environment for experimenting with TL-Verilog and observing the behavior of digital circuits.

![Makerchip IDE](https://github.com/user-attachments/assets/f2000919-bb9a-4194-9b74-461de7abd5cc)

**Understanding the interface:**

- **Code Editor:** Used to write the TL-Verilog description.
- **Simulation:** Executes the design and helps verify its behavior.
- **Waveform Viewer:** Displays signal changes over time.
- **Visualization:** Helps inspect the design and its behavior.

The platform was used to implement and understand the digital logic concepts covered during the session.

---

# 3. Learning Modules

## Module 1 – Basic Digital Logic Gates

Digital logic gates are the fundamental building blocks of digital electronic circuits.

They operate on binary inputs, 0 and 1, and generate binary outputs according to Boolean expressions.

### Types of Logic Gates

| Gate | Boolean Expression | Function |
|---|---|---|
| AND | A & B | Output is 1 when both inputs are 1 |
| OR | A \| B | Output is 1 when at least one input is 1 |
| NOT | ~A | Inverts the input |
| NAND | ~(A & B) | Inverted AND operation |
| NOR | ~(A \| B) | Inverted OR operation |
| XOR | A ^ B | Output is 1 when inputs are different |
| XNOR | ~(A ^ B) | Output is 1 when inputs are equal |

### Understanding the Code

Example of a basic AND operation in TL-Verilog:

```verilog
$out = $a & $b;
```

**Line-by-line explanation:**

- `$a` represents the first input signal.
- `$b` represents the second input signal.
- `&` performs the bitwise AND operation.
- `$out` stores the result.

**How does it work?**

If both inputs are 1, the output becomes 1. For all other input combinations, the output is 0.

| A | B | AND Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Why is it used?**

Logic gates are used to construct arithmetic circuits, control circuits, processors, memory systems, and other digital hardware.

### Practical Implementation

![Logic Gates](https://github.com/user-attachments/assets/0a5820c2-40b0-434f-b8f9-22f1c3f412a3)

**Observation:**

The implementation demonstrates how different Boolean operations generate outputs based on their input combinations.

It provides the foundation for understanding more complex digital circuits.

---

## Module 2 – Boolean Operators in TL-Verilog

Boolean operators are used to perform logical and bitwise operations on signals.

### Common Operators

| Operator | Operation | Example |
|---|---|---|
| `&` | AND | `$a & $b` |
| `|` | OR | `$a \| $b` |
| `~` | NOT | `~$a` |
| `^` | XOR | `$a ^ $b` |

### Example

```verilog
$out = $a ^ $b;
```

**Explanation:**

This statement performs an XOR operation between two input signals.

The output becomes 1 when the inputs are different and 0 when they are equal.

**Why is it used?**

XOR is commonly used in adders, parity generators, error detection circuits, and comparison logic.

---

## Module 3 – Arithmetic Circuit Design

Arithmetic circuits perform mathematical operations using digital logic gates.

They are important components of the Arithmetic Logic Unit (ALU) inside a processor.

### 3.1 Half Adder

A half adder adds two single-bit binary inputs and generates two outputs:

- Sum
- Carry

The Boolean expressions are:

```verilog
$sum   = $a ^ $b;
$carry = $a & $b;
```

**Code explanation:**

- XOR calculates the sum bit.
- AND calculates the carry bit.
- Both outputs are generated from the two input signals.

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**Why is it used?**

A half adder is used as a basic building block for binary addition.

### 3.2 Full Adder

A full adder adds three binary inputs:

- A
- B
- Carry input (Cin)

It generates Sum and Carry output.

```verilog
$sum   = $a ^ $b ^ $cin;
$carry = ($a & $b) | ($b & $cin) | ($a & $cin);
```

**Code explanation:**

- The XOR operations calculate the sum.
- The AND operations identify conditions that generate a carry.
- The OR operation combines the carry conditions.

**How does it work?**

A full adder considers the two input bits and the carry received from the previous stage.

**Why is it used?**

Full adders are used in arithmetic units, processors, and multi-bit binary addition circuits.

### 3.3 Ripple Carry Adder

A ripple carry adder connects multiple full adders in sequence.

The carry generated by one full adder becomes the carry input of the next full adder.

**How does it work?**

1. The first stage adds the least significant bits.
2. It generates a sum and carry.
3. The carry moves to the next stage.
4. The process continues until all bits are added.

**Why is it used?**

It provides a simple method for performing multi-bit binary addition.

One limitation is that carry propagation through multiple stages can increase the overall delay.

---

## Module 4 – Multiplexer Design

A multiplexer (MUX) is a combinational circuit that selects one input from multiple inputs using a select signal.

### 4.1 Understanding a 2:1 MUX

A 2:1 multiplexer contains:

- Two data inputs.
- One select input.
- One output.

### Truth Table

| Select | Output |
|---|---|
| 0 | Input 0 |
| 1 | Input 1 |

### TL-Verilog Code

```verilog
$out = $sel ? $in1 : $in0;
```

### Line-by-Line Explanation

- `$out` represents the output.
- `$sel` represents the select signal.
- `?` checks the condition.
- `$in1` is selected when `$sel` is 1.
- `$in0` is selected when `$sel` is 0.
- `:` separates the two possible results.

### How Does It Work?

The select signal controls which input reaches the output.

For example:

If `$sel = 0`, the output follows `$in0`.

If `$sel = 1`, the output follows `$in1`.

### Why is a MUX Used?

Multiplexers are used in:
- Data selection circuits.
- Processor datapaths.
- Register input selection.
- Communication systems.
- ALU input selection.

### Practical Implementation

![Multiplexer](https://github.com/user-attachments/assets/53b7ff53-7f84-477d-af88-b9dc08b02b62)

**Observation:**

The output changes according to the select signal. This demonstrates how conditional expressions implement data selection in hardware.

---

## Module 5 – Combinational Calculator

A combinational circuit produces its output based on the current input values.

It does not store previous results.

A calculator circuit demonstrates how different arithmetic operations can be selected using an opcode.

### Understanding the Opcode

An opcode is a control signal that determines which operation the circuit should perform.

A 2-bit opcode can represent four different operations.

| Opcode | Operation |
|---|---|
| 00 | Addition |
| 01 | Subtraction |
| 10 | Multiplication |
| 11 | Division |

### Example TL-Verilog Code

```verilog
$mux_result = $opcode == 2'b00 ? $a + $b :
              $opcode == 2'b01 ? $a - $b :
              $opcode == 2'b10 ? $a * $b :
              ($b != 0) ? $a / $b : 0;
```

### Code Explanation

- `$opcode` determines the selected operation.
- `2'b00` selects addition.
- `2'b01` selects subtraction.
- `2'b10` selects multiplication.
- `2'b11` selects division.
- `$b != 0` checks whether the divisor is nonzero.
- The final conditional prevents an invalid division-by-zero operation.

### How Does It Work?

The circuit checks the opcode and selects the corresponding arithmetic expression.

The selected expression produces the output.

### Why is it Used?

This concept is similar to operation selection inside an ALU.

An ALU performs arithmetic and logical operations based on control signals generated by the processor.

---

## Module 6 – Signal Width and Vector Operations

Digital hardware processes information in binary form.

A signal can represent one bit or multiple bits.

The number of bits assigned to a signal is called its width.

### Example TL-Verilog Code

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

### Code Explanation

- `$in1[3:0]` represents a 4-bit input.
- `$in2[3:0]` represents another 4-bit input.
- `[3:0]` identifies the bit range.
- Both inputs are added.
- `$out[4:0]` provides a 5-bit output.

### Why is the Output 5 Bits?

The maximum unsigned value of a 4-bit number is 15.

When two 4-bit values are added:

15 + 15 = 30

The binary representation of 30 requires 5 bits.

Therefore, the output must have enough width to represent the carry and final result.

### Practical Implementation

![Vector Operations](https://github.com/user-attachments/assets/2f7c0ba0-250a-4260-95da-bdf8efeb9307)

**Observation:**

This activity demonstrates how bit ranges define signal widths and how arithmetic results may require additional bits.

**Applications:**

- ALU design.
- Arithmetic operations.
- Register design.
- Data-path implementation.
- Binary number processing.

---

## Module 7 – Sequential Logic and Flip-Flops

Sequential circuits depend on both present inputs and previously stored information.

Unlike combinational circuits, they contain memory elements.

### Important Concepts

**Clock:**

A clock is a periodic signal used to synchronize sequential operations.

**Flip-Flop:**

A flip-flop stores one bit of information and updates its state according to the clock.

**Register:**

A register is a collection of flip-flops used to store multiple bits.

**Feedback:**

Feedback occurs when a circuit uses its previous output as an input for future computation.

### Combinational vs Sequential Logic

| Combinational Logic | Sequential Logic |
|---|---|
| Depends on current inputs | Depends on current inputs and stored state |
| Does not require storage | Uses storage elements |
| No clock required for basic operation | Usually clock-controlled |
| Example: MUX | Example: Counter |

### Why is Sequential Logic Used?

It is essential for:
- Registers.
- Counters.
- Processor state.
- Memory systems.
- Pipeline stages.
- Control units.

---

## Module 8 – Fibonacci Sequence and Counter Design

The Fibonacci sequence demonstrates the use of stored values and feedback in sequential circuits.

### Fibonacci Rule

```text
F(n) = F(n-1) + F(n-2)
```

The sequence begins:

```text
0, 1, 1, 2, 3, 5, 8, 13, 21 ...
```

### How Does It Work?

1. The circuit starts with two initial values.
2. The values are added.
3. The result becomes the next sequence value.
4. Previous values are updated.
5. The process repeats across clock cycles.

### Why is it Used?

This example helps understand:
- Sequential computation.
- State storage.
- Feedback paths.
- Clock-based updates.
- Dependency on previous values.

### Practical Implementation

![Fibonacci](https://github.com/user-attachments/assets/48f25569-016c-4777-87a8-1493464f757d)

**Observation:**

The sequence is generated over successive clock cycles. The circuit uses stored values to calculate the next result.

### Counter Design

A counter is a sequential circuit that changes its stored value according to a clock signal.

For example:

```text
0 → 1 → 2 → 3 → 4 → 5 ...
```

Counters are used in timers, digital clocks, frequency dividers, and control circuits.

---

## Module 9 – Pipelining in Digital Design

Pipelining is a technique in which a large operation is divided into smaller stages.

Each stage performs a part of the complete computation.

### Why is Pipelining Needed?

A complex combinational operation can take a long time to complete.

Dividing the operation into stages can reduce the amount of combinational work performed between registers.

This can help improve the maximum operating frequency and increase throughput.

### Important Pipeline Terms

| Term | Explanation |
|---|---|
| Pipeline Stage | A section of the complete operation |
| Latency | Time taken for one transaction to complete |
| Throughput | Number of transactions completed per unit time |
| Critical Path | Longest combinational delay between sequential elements |
| Retiming | Redistributing registers or pipeline boundaries to improve timing |

### Example – Pythagoras Calculation

The Pythagoras equation is:

```text
c² = a² + b²
```

The calculation can be divided into stages:

**Stage 1:** Calculate the square of the first input.

**Stage 2:** Calculate the square of the second input.

**Stage 3:** Add the intermediate results.

### Why is This Useful?

Instead of placing all operations in one large combinational path, the computation can be distributed across multiple stages.

This helps improve timing and allows multiple transactions to be processed in an overlapping manner.

---

## Module 10 – Pipeline Retiming and Multi-Cycle Design

Pipeline retiming is the process of changing the distribution of registers or pipeline boundaries to improve timing performance while preserving the intended functionality.

### Understanding a Two-Stage Calculator

A calculator operation can be divided into two stages.

**Stage 1:**

- Receive input values.
- Perform an initial calculation.
- Pass intermediate results to the next stage.

**Stage 2:**

- Receive intermediate results.
- Complete the calculation.
- Generate the final output.

### Important Consideration

When signals move through pipeline stages, related signals must remain aligned.

For example, if an arithmetic result is delayed by one stage, its corresponding opcode must also be available at the correct stage.

Otherwise, the circuit may apply the wrong operation to the result.

### Why is It Used?

- Helps organize complex operations.
- Improves timing performance.
- Supports multi-cycle computations.
- Makes larger hardware designs easier to structure.

---

## Module 11 – Validity and Transaction Flow

In a pipeline, data moves from one stage to another.

However, not every clock cycle necessarily contains useful data.

A valid signal indicates whether a transaction contains meaningful information.

### Understanding Validity

For example:

| Clock Cycle | Data | Valid |
|---|---|---|
| 1 | Empty | 0 |
| 2 | Transaction A | 1 |
| 3 | Transaction B | 1 |
| 4 | Empty | 0 |

The valid signal helps the design identify which transactions should be processed.

### Why is Validity Important?

- Identifies meaningful data.
- Controls pipeline transaction flow.
- Helps prevent invalid results from being treated as useful outputs.
- Supports correct operation in pipelined designs.

### Additional Concepts

**Validity Propagation:** Validity information moves along with the corresponding transaction.

**Clock Gating:** A power-saving technique that controls clock activity for selected circuit regions. It is different from simply using a valid signal.

**Accumulator:** A circuit that stores a running result and updates it using new input values.

**$RETAIN:** A TL-Verilog construct used to retain a previous value under specified conditions.

### Practical Implementation

![Validity Calculator](https://github.com/user-attachments/assets/30d2a19a-e4b9-41c3-9959-2984a604e926)

**Observation:**

The validity-based design demonstrates how transaction information can be managed in a pipeline.

It helps distinguish useful computation results from invalid or empty pipeline cycles.

---

## Module 12 – Hierarchical Design and Visualization

Hierarchical design is a method of dividing a complex hardware system into smaller, organized sections.

Each section performs a specific function.

### NAV-TLV

NAV-TLV is used to navigate the TL-Verilog design structure and inspect different scopes.

### VIZ

VIZ provides a visual representation of the design and its signals.

It helps understand the relationship between different parts of a hardware description.

### Hierarchical Organization

A large hardware design can be divided into smaller blocks.

For example:

```text
Processor
    |
    |-- ALU
    |
    |-- Control Unit
    |
    |-- Register File
    |
    |-- Memory Interface
```

### Coordinate-Based Replication

Coordinate-based replication allows repeated structures to be represented in an organized manner.

It is useful when working with repeated hardware structures.

### Why is Hierarchical Design Used?

- Improves code organization.
- Makes complex designs easier to understand.
- Encourages modular design.
- Helps with debugging and design maintenance.

---

# 4. SystemVerilog vs TL-Verilog

During the workshop, TL-Verilog was introduced using Makerchip IDE. Since SystemVerilog is also widely used in RTL design, understanding the differences between these languages is important.

## 4.1 SystemVerilog

SystemVerilog is an extension of Verilog used for hardware design and verification.

It supports:
- RTL design.
- Combinational and sequential logic.
- Data types such as `logic`.
- `always_comb` and `always_ff` blocks.
- Assertions and functional coverage.
- UVM-based verification.

It is widely used in ASIC and FPGA design and verification flows.

## 4.2 TL-Verilog

TL-Verilog is an extension of Verilog that provides a transaction-oriented way to describe hardware.

It is especially useful for expressing pipelined designs.

It supports:
- Pipeline stage organization.
- Transaction-based signal flow.
- Structured pipeline descriptions.
- Simplified pipeline bookkeeping.
- Design visualization using Makerchip.

## 4.3 Code Comparison – 2:1 Multiplexer

**SystemVerilog:**

```systemverilog
module mux2 (
    input  logic a,
    input  logic b,
    input  logic sel,
    output logic y
);

always_comb begin
    if (sel)
        y = b;
    else
        y = a;
end

endmodule
```

**Explanation:**

- `module` defines the hardware block.
- `input` declares input signals.
- `output` declares the output.
- `logic` defines the signal data type.
- `always_comb` describes combinational logic.
- `if` checks the select condition.
- When `sel` is 1, `y` receives `b`.
- Otherwise, `y` receives `a`.

**TL-Verilog:**

```verilog
$out = $sel ? $b : $a;
```

**Explanation:**

- `$out` represents the output signal.
- `$sel` represents the select signal.
- `?` checks the condition.
- `$b` is selected when the condition is true.
- `$a` is selected when the condition is false.

Both examples describe the same basic MUX functionality.

## 4.4 Pipeline Description Comparison

In SystemVerilog, pipeline registers are generally described explicitly.

Example:

```systemverilog
always_ff @(posedge clk) begin
    stage1 <= input_data + 1;
    stage2 <= stage1 * 2;
end
```

**Explanation:**

- `always_ff` describes sequential logic.
- `posedge clk` triggers the block on the rising edge of the clock.
- `stage1` stores the result of the first operation.
- `stage2` stores the result using the previous registered value of `stage1`.
- Nonblocking assignments (`<=`) are used for sequential updates.

In TL-Verilog, pipeline stages are expressed using stage markers such as `@1` and `@2`.

Illustrative structure:

```verilog
|calc
    @1
        $stage1 = $in + 1;

    @2
        $out = $stage1 * 2;
```

**Explanation:**

- `|calc` introduces a named scope.
- `@1` identifies the first pipeline stage.
- `$stage1` represents an intermediate signal.
- `@2` identifies the second pipeline stage.
- `$out` represents the final result.

This illustrates the stage-oriented approach. Exact signal-scope and pipeline alignment rules depend on the complete TL-Verilog design.

## 4.5 Major Differences

| Feature | SystemVerilog | TL-Verilog |
|---|---|---|
| Design approach | Conventional RTL | Transaction-oriented |
| Syntax | Verilog-based | Extended Verilog |
| Pipeline organization | Explicit RTL registers | Pipeline stage representation |
| Sequential logic | `always_ff` and registers | Stage-based and state-related constructs |
| Verification | Assertions, coverage, UVM | Not a replacement for SystemVerilog verification |
| Common environment | ASIC and FPGA flows | Makerchip and TL-Verilog flows |
| Main strength | RTL design and verification | Simplifying pipeline-oriented descriptions |

## 4.6 Why Learn Both?

SystemVerilog is important for conventional RTL design, simulation, and functional verification.

TL-Verilog provides another way to understand hardware architecture, pipeline stages, and transaction flow.

Learning both helps build a stronger foundation for digital design, processor development, and RTL engineering.

**Important:** TL-Verilog does not replace SystemVerilog. They have different design approaches and applications.

---

# 5. Practical Work and Simulation

The Makerchip IDE was used to write and explore TL-Verilog descriptions.

The practical activities included:

- Writing Boolean expressions.
- Exploring basic logic gates.
- Implementing arithmetic operations.
- Understanding MUX selection.
- Working with signal widths.
- Exploring sequential logic.
- Understanding Fibonacci sequence generation.
- Studying pipeline stages.
- Observing transaction validity.
- Exploring design visualization.

### Understanding Simulation and Waveforms

A waveform represents how digital signals change over time.

It helps observe:
- Input signal changes.
- Output responses.
- Clock transitions.
- Sequential updates.
- Pipeline movement.
- Validity signals.

Waveforms are useful because they allow designers to verify whether a hardware design behaves as expected over time.

---

# 6. Technical Concepts to Remember

| Concept | Main Purpose |
|---|---|
| Logic Gates | Perform basic Boolean operations |
| Half Adder | Add two binary bits |
| Full Adder | Add two bits and a carry input |
| Ripple Carry Adder | Perform multi-bit addition |
| Multiplexer | Select one input from multiple inputs |
| Opcode | Select an operation |
| Signal Width | Defines the number of bits |
| Flip-Flop | Stores one bit |
| Register | Stores multiple bits |
| Counter | Changes state according to clock cycles |
| Pipelining | Divides computation into stages |
| Latency | Time taken to complete a transaction |
| Throughput | Transactions processed per unit time |
| Validity | Identifies meaningful transactions |
| Retiming | Changes pipeline boundaries to improve timing |

---

# 7. Learning Outcomes

By completing Day 03, I gained an understanding of:

1. Fundamental digital logic gates and Boolean expressions.
2. Arithmetic circuit design using adders.
3. Multiplexer operation and conditional selection.
4. Signal widths and vector-based operations.
5. Differences between combinational and sequential circuits.
6. Flip-flops, registers, counters, and feedback.
7. Fibonacci sequence generation using sequential logic.
8. Pipeline stages, latency, throughput, and critical paths.
9. Pipeline retiming and transaction alignment.
10. Validity-based data processing.
11. Hierarchical design and visualization.
12. Differences between SystemVerilog and TL-Verilog.

The session helped connect digital logic fundamentals with practical hardware description and simulation.

---

# 8. Conclusion

Day 03 provided a practical introduction to digital logic design using TL-Verilog and Makerchip IDE.

Starting from basic logic gates, the session gradually progressed towards arithmetic circuits, sequential logic, pipelining, and transaction-based design.

Understanding the differences between SystemVerilog and TL-Verilog also helped connect conventional RTL design concepts with the pipeline-oriented approach introduced during the workshop.

Overall, the session strengthened my understanding of digital hardware, RTL concepts, and the fundamentals required for processor architecture and hardware design.

---

# 9. Tools and References

- **Makerchip IDE:** https://makerchip.com/
- **Redwood EDA:** https://www.redwoodeda.com/
- **RISC-V International:** https://riscv.org/
- **Workshop:** RISC-V Based MYTH Workshop

---

**Day 03 – Completed: Digital Logic Design Using TL-Verilog**
