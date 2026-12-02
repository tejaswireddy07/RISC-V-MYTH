## Day-3 Digital Logic with TL-Verilog & Makerchip
## 1. Overview

Day 3 focuses on digital logic design using TL-Verilog and the Makerchip platform.

The session introduces the basic concepts of digital circuits and their implementation through hardware description languages.

The main topics covered include:

- Introduction to Makerchip IDE and TL-Verilog.
- Fundamental logic gates and Boolean operations.
- Design of combinational logic circuits.
- Implementation of counters and Fibonacci sequences.
- Arithmetic operations using calculators.
- Introduction to sequential circuit design.
- Understanding pipeline stages and data flow.
- Integration of counter and calculator pipelines.
- Two-cycle calculator implementation.
- Pipeline retiming techniques.
- High-frequency design using pipelining.
- Pythagoras pipeline implementation.
- Validity-based pipeline control.
- Hierarchical design and hardware replication.
- Simulation and waveform analysis using Makerchip.
## 2. Introduction to Logic Gates

Digital systems use two binary states: 0 (LOW) and 1 (HIGH). Logic gates perform basic operations on these values and form the foundation of digital circuit design.

### 2.1 Basic Logic Gates

The seven commonly used logic gates are AND, OR, NOT, NAND, NOR, XOR, and XNOR.

| Gate | Boolean Expression | Description |
|---|---|---|
| AND | Y = A · B | HIGH only when both inputs are HIGH. |
| OR | Y = A + B | HIGH when at least one input is HIGH. |
| NOT | Y = A' | Inverts the input value. |
| NAND | Y = (A · B)' | Inverts the AND output. |
| NOR | Y = (A + B)' | Inverts the OR output. |
| XOR | Y = A ⊕ B | HIGH when the inputs are different. |
| XNOR | Y = (A ⊕ B)' | HIGH when both inputs are equal. |

**Combined Truth Table**

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

**NOT Gate Truth Table**

| A | Output |
|---|---|
| 0 | 1 |
| 1 | 0 |

### 2.2 Boolean Operators in Verilog

Verilog provides operators to describe Boolean operations in digital circuits.

| Operation | Verilog Operator | Example |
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

**Bitwise and Logical Operators**

- Bitwise operators work on individual bits of the input.
- Logical operators check the overall condition and produce a single Boolean result.

These operators help describe the behavior of digital circuits using Verilog.
## 3. Combinational Circuit Design

A combinational circuit produces outputs based on the present input values. It does not store previous data or require a clock signal for its logical operation.

Common examples include adders, multiplexers, encoders, decoders and comparators.

### 3.1 Full Adder

A full adder performs binary addition using three single-bit inputs:

- **A, B:** Two input bits.
- **Cin:** Carry input from the previous stage.

It generates two outputs: **Sum** and **Cout (Carry output)**.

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

Connecting multiple full adders creates a multi-bit ripple-carry adder. Each stage passes its carry output to the next stage. Four connected full adders form a 4-bit ripple-carry adder.

### 3.2 Multiplexer (MUX)

A multiplexer selects one input from multiple signals and forwards it to the output according to the select signal.

For a 2:1 MUX:

- **Inputs:** X1 and X2
- **Select:** S
- **Output:** F

**Truth Table**

| S | Output |
|---|---|
| 0 | X2 |
| 1 | X1 |

**Boolean Expression**

```verilog
F = (S & X1) | (~S & X2);
```

A 2:1 MUX can be built using two AND gates, one NOT gate and one OR gate.

**TL-Verilog Implementation**

```verilog
$out = $sel ? $in1 : $in2;
```

The conditional operator selects `$in1` when `$sel` is 1 and `$in2` when `$sel` is 0.

Larger multiplexers use combinations of smaller MUX circuits. Selection can also use one-hot signals or priority-based conditions.
## 4. Makerchip IDE Setup

Makerchip is a browser-based development environment used to write, compile, simulate and debug digital circuits using TL-Verilog. It does not require a separate software installation.

### 4.1 Setup Procedure

1. Open a web browser and visit [Makerchip](https://makerchip.com/).
2. Select the **IDE** option to launch the development environment.
3. Open the **Learn** section.
4. Select the **Examples**.
5. Click **Load Pythagorean Example** to load a sample design.
6. Explore the different sections of the IDE.
<img width="1908" height="901" alt="pythagoras" src="https://github.com/user-attachments/assets/14a70344-24aa-4ad3-bab8-5c9678b4be1a" />
<img width="1911" height="510" alt="pythagoras wavefrom" src="https://github.com/user-attachments/assets/7f7801cb-a9a7-4a8a-a784-b72819ab2871" />

### 4.2 Makerchip IDE Components

- **Editor:** Used to write and modify TL-Verilog code.
- **Nav-TLV:** Displays the code structure and pipeline stages.
- **Diagram:** Shows the generated hardware circuit.
- **Log:** Displays compilation messages and errors.
- **Waveform:** Shows signal values across clock cycles.
- **Viz:** Provides graphical visualization of circuit behavior when supported by the design.

### 4.3 Basic Operations

- Write or modify code in the Editor.
- Compile the design to check for errors.
- Observe the generated circuit in the Diagram pane.
- Check signal transitions in the Waveform pane.
- Use the Log pane to identify compilation issues.

Makerchip provides an integrated environment for hardware design, simulation and verification.
## 5. Building Combinational Circuits with TL-Verilog

TL-Verilog allows digital hardware operations to be described using simple signal assignments. The following implementations demonstrate logic operations, vector arithmetic and input selection.

### 5.1 Boolean Logic Using TL-Verilog

Basic logic functions can be expressed directly using Boolean operators.

**Code Examples**

```verilog
$out = !$in1;
$out = $in1 && $in2;
$out = $in1 || $in2;
$out = $in1 ^ $in2;
```

These statements represent NOT, AND, OR and XOR operations respectively.
<img width="1910" height="913" alt="logic gates" src="https://github.com/user-attachments/assets/2664c0d0-6fe1-4d0d-bd05-2ededab0d3e9" />


### 5.2 Arithmetic on Vector Signals

TL-Verilog supports operations on multi-bit signals. The following expression adds two 4-bit input values.

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

The output uses 5 bits to accommodate the carry generated during addition.

| Signal | Width | Purpose |
|---|---:|---|
| `$in1` | 4 bits | First input |
| `$in2` | 4 bits | Second input |
| `$out` | 5 bits | Addition result |

The waveform in Makerchip helps verify the calculated output against the input values.
<img width="1898" height="912" alt="vector" src="https://github.com/user-attachments/assets/2f4d0ed4-e15f-440b-b911-d6b5af85601c" />

### 5.3 Data Selection Using a MUX

A 2:1 multiplexer forwards one of two input values according to the select signal.

**TL-Verilog Code**

```verilog
$out = $sel ? $in1 : $in2;
```

- Select value 1 forwards `$in1`.
- Select value 0 forwards `$in2`.

The conditional operator implements the selection without requiring separate gate-level statements.
<img width="1903" height="915" alt="Screenshot 2026-11-29 142640" src="https://github.com/user-attachments/assets/622900b7-bd23-40d2-902d-26fb3aec03c2" />

### 5.4 Arithmetic – Calculator Design

A four-operation calculator is implemented in Makerchip using TL-Verilog. It accepts two input operands and uses an opcode to select the required arithmetic result.

**Implementation Code**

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

        $out[31:0] = ($op == 2'b00) ? $sum :
                     ($op == 2'b01) ? $diff :
                     ($op == 2'b10) ? $prod :
                                      $qout;

*passed = *cyc_cnt > 40;
*failed = 1'b0;
```

**Input and Output Description**

| Signal | Width | Function |
|---|---:|---|
| `$rand1` | 4 bits | Generates first operand |
| `$rand2` | 4 bits | Generates second operand |
| `$rand3` | 2 bits | Generates operation code |
| `$val1`, `$val2` | 32 bits | Store operand values |
| `$op` | 2 bits | Controls operation selection |
| `$sum` | 32 bits | Addition result |
| `$diff` | 32 bits | Subtraction result |
| `$prod` | 32 bits | Multiplication result |
| `$qout` | 32 bits | Division result |
| `$out` | 32 bits | Final selected result |

**Operation Selection**

| Opcode | Selected Result |
|---|---|
| `2'b00` | Addition |
| `2'b01` | Subtraction |
| `2'b10` | Multiplication |
| `2'b11` | Division |

The design calculates the arithmetic results and uses the opcode to forward one result to `$out`. A zero-divisor check assigns `32'hDEAD_BEEF` when the second operand is zero.
<img width="1906" height="927" alt="combinational calculator" src="https://github.com/user-attachments/assets/8f8a2f29-6541-41ec-b4ec-ff9d087f28ba" />
## 6. Sequential Logic Design

Sequential circuits use stored values to determine their outputs. Unlike combinational circuits, they maintain information across clock cycles using storage elements.

### 6.1 Clock and Reset Concepts

A clock provides timing synchronization for sequential operations. Flip-flops capture and hold data at specific clock edges.

A reset signal initializes the circuit and brings it to a defined starting condition. In TL-Verilog, reset behavior can be included directly in signal assignments.

### 6.2 Fibonacci Sequence Generator

The Fibonacci circuit demonstrates how previous pipeline values contribute to the next result.

Each new value is the sum of the two preceding values.

**TL-Verilog Implementation**

```verilog
$num[31:0] = $reset ? 1 : (>>1$num + >>2$num);
```

**Signal Description**

| Expression | Purpose |
|---|---|
| `$num[31:0]` | 32-bit output signal |
| `$reset` | Initializes the sequence |
| `>>1$num` | Value from one cycle earlier |
| `>>2$num` | Value from two cycles earlier |

When reset is active, the output starts at 1. Otherwise, the circuit adds the values from the previous two cycles.

**Makerchip Simulation – Fibonacci Sequence**
<img width="1906" height="920" alt="fibonacci sequence" src="https://github.com/user-attachments/assets/446212f8-912a-4649-9a52-52db18a9208e" />


The waveform displays the generated sequence, while the Diagram view shows the pipeline stages involved in the calculation.

### 6.3 Counter Implementation

A counter increases its value by one during each clock cycle. The reset condition initializes the counter to zero.

**TL-Verilog Implementation**

```verilog
$num[31:0] = $reset ? 0 : (>>1$num + 1);
```

**Working Principle**

1. Reset initializes `$num` to zero.
2. The previous value is retrieved using `>>1$num`.
3. One is added to the previous value.
4. The updated count continues in the next cycle.

**Makerchip Simulation – Counter**
<img width="1908" height="927" alt="counter" src="https://github.com/user-attachments/assets/e906c612-e919-47dc-ad56-6e561f7395d9" />



The waveform shows the count increasing from `0001`, `0002`, `0003` and continuing in hexadecimal representation.

### 6.4 Sequential Calculator Implementation

The sequential calculator introduces feedback by using the previous output as the first operand of the next calculation.

**TL-Verilog Implementation**

```verilog
$reset = *reset;

// Previous output becomes the first operand
$val1[31:0] = >>1$out[31:0];

// Second input
$val2[31:0] = $rand2[3:0];

// Operation selection
$op[1:0] = $rand3[1:0];

// Arithmetic operations
$sum[31:0]  = $val1 + $val2;
$diff[31:0] = $val1 - $val2;
$prod[31:0] = $val1 * $val2;

// Division with zero protection
$qout[31:0] = ($val2 != 0) ?
              ($val1 / $val2) : 32'hDEAD_BEEF;

// Final result selection
$out[31:0] = $reset ? 32'b0 :
             ($op == 2'b00) ? $sum :
             ($op == 2'b01) ? $diff :
             ($op == 2'b10) ? $prod :
                              $qout;
```

**Operation Selection**

| Opcode | Operation |
|---|---|
| `2'b00` | Addition |
| `2'b01` | Subtraction |
| `2'b10` | Multiplication |
| `2'b11` | Division |

**Design Explanation**

- `$val1` receives the previous cycle's output.
- `$val2` receives a new 4-bit random input.
- `$op` determines the arithmetic operation.
- The selected result becomes the output for the next calculation.
- Reset initializes the output to zero.
- Division includes protection against a zero divisor.

**Makerchip Simulation – Sequential Calculator**
<img width="1907" height="926" alt="sequential calculator" src="https://github.com/user-attachments/assets/6c1879b4-dc96-4ac8-bdfb-24621a398edd" />



The waveform displays the changing operands, opcode and arithmetic results. The Diagram view illustrates the feedback connection between the output and the next calculation.

**Observation:** These experiments demonstrate clock-based updates, previous-cycle signal references, reset handling and feedback-based sequential datapath design.
## 7. Pipelining in Digital Design

Pipelining divides a large hardware operation into smaller processing steps. Each step performs a part of the calculation, and intermediate values move between stages through pipeline registers.

This approach reduces the logic delay within an individual stage and supports faster operation.

**Advantages of Pipelining**

- Supports higher clock frequencies.
- Increases data processing throughput.
- Allows multiple operations to execute simultaneously.
- Distributes complex computations across stages.

### 7.1 Pythagoras Pipeline Implementation

The Pythagoras pipeline demonstrates how a mathematical calculation is divided into multiple hardware stages.

**Mathematical Expression**

```text
c = sqrt(a² + b²)
```

The complete operation uses three stages:

| Stage | Processing Operation |
|---|---|
| Stage 1 | Square inputs `a` and `b` |
| Stage 2 | Add both squared values |
| Stage 3 | Find the square root of the sum |

**Working Process**

1. The first stage calculates the squares of both inputs.
2. The second stage adds the intermediate values.
3. The final stage calculates the square root and produces the result.

Intermediate values pass between stages through pipeline registers.

**Pipeline Design Views**

- **RTL View:** Shows the hardware operations and register connections.
- **Timing Abstract View:** Shows how signals move through different pipeline stages.

TL-Verilog uses stage information to establish the required connections between pipeline operations.

### 7.2 Pipeline Retiming

Pipeline retiming changes the distribution of operations across different stages to improve timing balance.

In TL-Verilog, the `@` symbol identifies the stage where an operation executes.

**Example**

```verilog
@1
    $aa_sq[31:0] = $aa * $aa;
```

Here, the squaring operation executes in stage 1.

By modifying stage assignments and their dependent signals, the design can distribute computation across different pipeline stages.

This makes timing adjustments easier without manually managing every intermediate register connection.


### 7.3 High-Frequency Design Through Pipelining

A complete Pythagoras calculation involves several operations:

```text
c = sqrt(a² + b²)
```

When all operations execute within one clock cycle, the circuit must complete both squaring operations, addition and square-root calculation before the next clock edge.

This creates a longer combinational path and requires a larger clock period.

**Pipelined Approach**

The calculation is distributed across three stages:

| Pipeline Stage | Operation |
|---|---|
| Stage 1 | Calculate `a²` and `b²` |
| Stage 2 | Add the squared results |
| Stage 3 | Calculate the square root |

Pipeline registers hold intermediate results between these stages.

**Example of Overlapping Execution**

| Clock Cycle | Stage 1 | Stage 2 | Stage 3 |
|---|---|---|---|
| 1 | A | – | – |
| 2 | B | A | – |
| 3 | C | B | A |
| 4 | D | C | B |

Different transactions occupy different stages at the same time. This allows a new transaction to enter while earlier transactions continue processing.

**Performance Considerations**

- The slowest pipeline stage determines the clock period.
- Throughput increases when the pipeline is filled.
- Multiple transactions can be processed simultaneously.
- Additional registers increase hardware area and clock power.
- Pipeline latency may increase because the calculation spans multiple stages.

Pipelining improves processing throughput by dividing computation into stages rather than executing the entire operation in one clock cycle.
## 8. Pipeline Signals and Stage Implementation

TL-Verilog uses special symbols to represent signals, pipeline stages and hierarchical structures. These notations help describe how data moves through a hardware design.

### 8.1 Important TL-Verilog Notations

| Notation | Purpose |
|---|---|
| `$signal` | Represents a pipeline signal |
| `\|name` | Defines a pipeline scope |
| `/name` | Represents a hierarchical scope |
| `@n` | Specifies a pipeline stage |
| `?$valid` | Defines a validity-based condition |
| `*reset` | Accesses the reset interface signal |
| `>>1$signal` | References a value from one cycle earlier |
| `>>2$signal` | References a value from two cycles earlier |

These symbols help describe pipeline connectivity, timing and signal relationships.

### 8.2 Pipeline Diagram Implementation

A pipeline structure is implemented using different stage declarations in Makerchip. The exercise demonstrates how signals move through multiple stages and how the NAV-TLV view represents their connections.

**TL-Verilog Implementation**

```verilog
|pipeline
    @1
        $err1 = $bad_input + $illegal_op;

    @3
        $err2 = $over_flow + $err1;

    @5
        $err3 = $divide_by_zero + $err2;
```

**Stage Description**

| Stage | Operation |
|---|---|
| `@1` | Combines `$bad_input` and `$illegal_op` |
| `@2` | Intermediate pipeline stage |
| `@3` | Adds `$over_flow` to `$err1` |
| `@4` | Intermediate pipeline stage |
| `@5` | Adds `$divide_by_zero` to `$err2` |

**Signal Flow**

- `$err1` stores the result of the first operation.
- `$err2` combines the previous result with the overflow signal.
- `$err3` combines the second result with the divide-by-zero signal.

The NAV-TLV diagram displays the pipeline stages and the connections between signals. The waveform view helps observe the signal transitions during simulation.

**Makerchip Pipeline Implementation**
<img width="1876" height="922" alt="pipeline" src="https://github.com/user-attachments/assets/896355c1-0a84-40c3-9d2b-fd84c8dc17f5" />


**Observation**

This exercise demonstrates stage declaration, signal dependency and automatic pipeline connectivity using TL-Verilog.
## 9. Integrating Counter and Calculator Pipeline

This experiment combines the calculator and counter designs within a single TL-Verilog pipeline. It demonstrates how arithmetic operations and sequential state updates work together.

### 9.1 TL-Verilog Implementation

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

        $out[31:0] = ($op == 2'b00) ? $sum :
                     ($op == 2'b01) ? $diff :
                     ($op == 2'b10) ? $prod :
                                      $qout;

        $cnt[31:0] = $reset ? 0 : (1'b1 + >>1$cnt);

*passed = *cyc_cnt > 40;
*failed = 1'b0;
```

### 9.2 Working Principle

The design contains two main operations:

**Calculator**

- `$val1` and `$val2` receive input values.
- `$op` selects the required arithmetic operation.
- Addition, subtraction and multiplication are calculated.
- Division includes a check to prevent division by zero.
- `$out` receives the result selected by the opcode.

**Counter**

- `$cnt` maintains the counter value.
- Reset initializes the counter to zero.
- `>>1$cnt` accesses the previous cycle's counter value.
- One is added to the previous value during each update.

### 9.3 Simulation and Observation

The Makerchip waveform displays the calculator inputs, opcode, arithmetic results and counter progression across clock cycles.

The Diagram view represents the calculator logic and counter pipeline connections.

**Makerchip Screenshot – Integrated Counter and Calculator**
<img width="1907" height="926" alt="integrating counter and calculator pipeline" src="https://github.com/user-attachments/assets/a3cfa057-bdd1-47a8-82ae-f9efeeacb7f7" />
**Learning Outcome:** This experiment demonstrates how arithmetic datapath operations and sequential counter logic can be combined within a single TL-Verilog design.
## 10. Two-Cycle Calculator

The calculator design is divided into two pipeline stages to distribute the operations across clock cycles.

### TL-Verilog Implementation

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

    @2
        $out[31:0] = ($op == 2'b00) ? $sum :
                     ($op == 2'b01) ? $diff :
                     ($op == 2'b10) ? $prod :
                                      $qout;
```

### Working

- **Stage 1 (`@1`):** Takes two operands and performs four arithmetic operations.
- **Stage 2 (`@2`):** Selects the required result using the 2-bit opcode.
- Division includes a zero-divisor check.
- The final output is generated in the second stage.

**Makerchip Simulation**
<img width="1907" height="926" alt="integrating counter and calculator pipeline - Copy" src="https://github.com/user-attachments/assets/65e3c2b5-1476-4ef6-b750-1c9e779d06e3" />
## 11. Validity in TL-Verilog

Validity indicates whether a pipeline transaction contains meaningful data. TL-Verilog uses `?$valid` to execute logic within a validity-controlled scope.

**Syntax**

```verilog
?$valid
    @1
        // Logic for valid transactions
```

**Benefits of Validity**
- Identifies active transactions.
- Simplifies pipeline control.
- Helps manage invalid data.
- Supports power optimization techniques.

### 11.1 Pythagoras Pipeline with Validity

This experiment combines validity control, pipeline stages and result accumulation using the Pythagoras theorem.

**Mathematical Expression**

```text
c = sqrt(a² + b²)
```

**TL-Verilog Implementation**

```verilog
$reset = *reset;

|calc
    ?$valid
        @1
            $aa_sq[7:0] = $aa[3:0] ** 2;
            $bb_sq[7:0] = $bb[3:0] ** 2;

        @2
            $cc_sq[8:0] = $aa_sq + $bb_sq;

        @3
            $cc[4:0] = sqrt($cc_sq);

    @4
        $tot_dist[63:0] = $reset ? '0 :
                          $valid ? >>1$tot_dist + $cc :
                                   $RETAIN;

m5+pythagorean_viz_and_log(1)
```

**Pipeline Stages**

| Stage | Operation |
|---|---|
| `@1` | Calculate squares of both inputs |
| `@2` | Add the squared values |
| `@3` | Calculate the square root |
| `@4` | Accumulate the calculated distance |

**Working**

- The validity scope controls the calculation for valid transactions.
- Reset initializes the accumulated distance to zero.
- Valid results are added to the previous accumulated value.
- `$RETAIN` preserves the previous value when no valid transaction is available.
- The visualization macro displays the calculation and its results.

**Makerchip Simulation – Pythagoras with Validity**
<img width="1905" height="922" alt="pythagoras pipeline with validity" src="https://github.com/user-attachments/assets/1809d211-341c-4838-b25a-988ff72dc7ea" />
## 12. Two-Cycle Calculator Using Validity

This experiment combines a two-stage calculator with validity-based control. It ensures that the output corresponds to a valid pipeline transaction.

### TL-Verilog Implementation

```verilog
$reset = *reset;

|calc
    @1
        $val1[31:0] = >>2$out;
        $val2[31:0] = $rand2[3:0];
        $op[1:0] = $rand3[1:0];

        $sum[31:0]  = $val1 + $val2;
        $diff[31:0] = $val1 - $val2;
        $prod[31:0] = $val1 * $val2;

        $qout[31:0] = ($val2 != 0) ?
                      ($val1 / $val2) : 32'hDEAD_BEEF;

        $valid = $reset ? 0 : (1'b1 + >>1$valid);
```

### Working

- **Stage 1 (`@1`):** Takes operands and performs arithmetic operations.
- **Stage 2 (`@2`):** Selects the required result using the opcode.
- `$valid` tracks valid transactions across clock cycles.
- Reset initializes the validity signal.
- The waveform displays the pipeline signals and their timing.

**Makerchip Simulation**
<img width="1907" height="916" alt="two cycle calculator with validity" src="https://github.com/user-attachments/assets/747ac944-2770-4852-b747-213161a3c0e7" />
## 13. Calculator Visualization Using VIZ

Makerchip provides a VIZ tab to display simulation results in a graphical format.

In this experiment, a calculator visualization displays the input values, selected operation and final output.

**Observed Output**

| Signal | Value |
|---|---:|
| val1 | 24 |
| val2 | 4 |
| op | 0 |
| out | 28 |

Here, opcode `0` represents addition. Therefore, the output is 24 + 4 = 28.

**Observation:**

The VIZ tab helps monitor signal values during simulation and makes the calculator's operation easier to understand.

**Makerchip VIZ Output**

<img width="1902" height="932" alt="visualization viz tab" src="https://github.com/user-attachments/assets/04e97179-ef94-48ec-acfe-d5da726cde30" />

## 15. Hierarchical Design in TL-Verilog

Hierarchical design organizes hardware into smaller reusable sections. TL-Verilog uses `/` to define hierarchical scopes.

### 15.1 Scope Notations

| Notation | Purpose |
|---|---|
| `|name` | Pipeline scope |
| `/name` | Hierarchical scope |
| `@n` | Pipeline stage |

### 15.2 Distance Calculation

The Pythagoras formula demonstrates hierarchical hardware replication.

```text
Distance = sqrt(x² + y²)
```

**TL-Verilog Example**

```verilog
|calc
    /coord[1:0]
        @1
            $sq[9:0] = $value[3:0] ** 2;

    @2
        $cc_sq[10:0] = /coord[0]$sq + /coord[1]$sq;

    @3
        $cc[4:0] = sqrt($cc_sq);
```

Two coordinate instances perform the same squaring operation independently. Their results are added, and the square root gives the final distance.

**Benefits**
- Reuses hardware logic.
- Reduces repeated code.
- Makes designs easier to organize.
- Supports scalable hardware structures.

## 16. Key Takeaways

Day 3 covers the following concepts:

- Logic gates and Boolean operations.
- Combinational and sequential circuits.
- Counters, Fibonacci and calculators.
- Pipeline stages and retiming.
- Validity-based control.
- Hierarchical design and replication.
- Makerchip waveform, NAV-TLV and VIZ visualization.

## 17. Conclusion

Day 3 provides practical experience in digital logic design using TL-Verilog and Makerchip. The exercises explain how to build combinational and sequential circuits, organize pipeline stages, manage valid transactions and create reusable hardware structures. These concepts form a foundation for understanding RISC-V processor datapaths.
