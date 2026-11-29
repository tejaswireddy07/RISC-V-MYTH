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
