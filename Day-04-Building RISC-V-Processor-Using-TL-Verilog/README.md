## Day 4 – Building a Simple RISC-V Processor Using TL-Verilog
## 1. Introduction

Day 4 focuses on building a simple RISC-V processor using TL-Verilog in the Makerchip platform. It explains the internal architecture of a processor and the working of its major components, such as the Program Counter (PC), Instruction Memory, Instruction Decoder, Register File and Arithmetic Logic Unit (ALU).

The implementation follows a step-by-step approach, covering instruction fetching, decoding, immediate generation, register-file operations, ALU execution and result write-back. It also introduces conditional branching to control the flow of program execution.

The **Sum of 1 to 9** program is used to test the processor by performing repeated additions and branch operations. Makerchip simulation and waveform visualization help verify the functionality of the processor and observe its internal signals.
## 2.RISC-V Processor Architecture

A RISC-V processor consists of different functional blocks that work together to execute instructions. Each block performs a specific operation, such as fetching, decoding, processing and storing data.

### Main Components

1. **Program Counter (PC):** Holds the address of the current instruction.
2. **Instruction Memory (IMem):** Stores and provides instructions to the processor.
3. **Instruction Decoder (Dec):** Identifies the instruction type and generates control signals.
4. **Register File (RF):** Stores register values and provides source operands.
5. **ALU:** Performs arithmetic and logical operations.
6. **Data Memory (DMem):** Handles data read and write operations.
7. **Adders:** Calculate the next instruction address and branch target address.
8. **MUX:** Selects the appropriate data or address based on control signals.

### Working Principle

The processor fetches an instruction from instruction memory using the PC. The decoder identifies the instruction, and the register file provides the required operands. The ALU performs the operation, and the result is written back into the register file or transferred to data memory. Branch logic controls the next instruction address.
## 3.Program Counter (PC)

### Objective
The Program Counter (PC) stores the address of the instruction to be executed. It normally increments by 4 bytes to fetch the next instruction. During reset, the PC is initialized to zero.

### Implementation

The following TL-Verilog code implements the Program Counter:

```verilog
$reset = *reset;

$pc[31:0] = (>>1$reset) ? 32'd0 :
            (>>1$pc + 32'd4);
```

### Working Principle

- `$reset` receives the reset signal.
- `$pc` stores the current instruction address.
- `32'd0` initializes the PC to zero.
- `32'd4` increments the PC by 4 bytes.
- `>>1` accesses the signal value from the previous cycle.

### Expected Output

During normal execution, the PC follows this sequence:

```text
0 → 4 → 8 → 12 → 16 → 20 → ...
```

### Waveform Analysis

The Makerchip waveform shows the PC increasing by 4 at each clock cycle after reset. This confirms that the processor generates sequential instruction addresses correctly.
<img width="1908" height="911" alt="pc" src="https://github.com/user-attachments/assets/b4dc3fc3-2eff-4fbd-b8a1-898f1e6cbb63" />
## 4.Instruction Memory

### Objective

Instruction Memory (IMem) stores the RISC-V instructions that the processor executes. It receives the instruction address from the Program Counter (PC) and provides the corresponding instruction.

### Important Signals

| Signal | Description |
|---|---|
| `$imem_rd_en` | Enables instruction memory reading |
| `$imem_rd_addr` | Specifies the instruction memory address |
| `$imem_rd_data` | Provides the fetched instruction |

### Instruction Memory Instantiation

The instruction memory is enabled using the following macro:

```verilog
m4+imem(@1)
```

### Address Calculation

Each RISC-V instruction occupies 32 bits (4 bytes). Therefore, the PC address is converted into an instruction memory index using the appropriate PC bits.

```text
Instruction size = 4 bytes
Memory index = PC address / 4
```

### Working Principle

1. The PC generates the instruction address.
2. The instruction memory receives the address.
3. The read enable signal activates instruction fetching.
4. The instruction memory provides the corresponding instruction through `$imem_rd_data`.

### Expected Result

The instruction memory fetches instructions according to the PC address and supplies them to the processor for further decoding and execution.
<img width="1907" height="822" alt="fetch part1" src="https://github.com/user-attachments/assets/399c2e84-f0db-4d88-83b9-0c39f9f69ab1" />
## 5. Program Counter and Instruction Fetch

### Objective

The Program Counter (PC) and Instruction Memory (IMem) work together to fetch instructions from memory. The PC provides the instruction address, and the instruction memory returns the corresponding 32-bit instruction.

### Working Principle

1. The PC generates the address of the next instruction.
2. The address is converted into an instruction memory index.
3. Instruction memory reads the instruction.
4. The fetched instruction is stored in `$instr` for further decoding.

### Important Signals

| Signal | Description |
|---|---|
| `$pc` | Holds the current instruction address |
| `$imem_rd_addr` | Selects the instruction memory location |
| `$imem_rd_data` | Provides the fetched instruction |
| `$instr` | Holds the fetched instruction |

### Instruction Fetch Flow

```text
     $pc
      |
      v
$imem_rd_addr
      |
      v
$imem_rd_data
      |
      v
   $instr
```

### Expected Result

The processor successfully fetches instructions from memory according to the PC address. These instructions are then passed to the decoding stage for further processing.
<img width="1900" height="935" alt="fetch part2" src="https://github.com/user-attachments/assets/1d647003-b9af-4d1f-98d6-42fbc2e21843" />
## 6. Instruction Fetch and Instruction-Type Identification

### Objective

The processor fetches a 32-bit instruction from instruction memory using the Program Counter (PC). It then identifies the instruction type before decoding and executing it.

### Instruction Fetch

The fetched instruction is obtained using:

```verilog
$instr[31:0] = $imem_rd_data[31:0];
```
### Six Basic RISC-V Instruction Formats

| Format | Description |
|---|---|
| R-Type | Register-to-register operations |
| I-Type | Immediate operations and load instructions |
| S-Type | Store instructions |
| B-Type | Conditional branch instructions |
| U-Type | Upper immediate operations |
| J-Type | Jump instructions |

### Instruction-Type Identification

The processor identifies instruction formats by examining bits `[6:2]` of the instruction.

```verilog
$is_i_instr = $instr[6:2] ==? 5'b0000x ||
              $instr[6:2] ==? 5'b001x0 ||
              $instr[6:2] ==? 5'b11001;

$is_r_instr = $instr[6:2] ==? 5'b01011 ||
              $instr[6:2] ==? 5'b011x0 ||
              $instr[6:2] ==? 5'b10100;

$is_s_instr = $instr[6:2] ==? 5'b0100x;
$is_b_instr = $instr[6:2] ==? 5'b11000;
$is_j_instr = $instr[6:2] ==? 5'b11011;
$is_u_instr = $instr[6:2] ==? 5'b0x101;
```

The `==?` operator performs pattern matching, where `x` represents a don't-care bit.
### Conclusion

Instruction fetching and type identification help the processor obtain instructions from memory and recognize their formats for further processing.
<img width="1912" height="936" alt="opcode instruction format" src="https://github.com/user-attachments/assets/9f893f1f-4709-4517-b9ca-4b4d47e87ff9" />
## 7. Immediate Generation

Immediate generation extracts constant values from instruction bits and converts them into 32-bit values based on the instruction type.

### Implementation
```verilog
$imm[31:0] =
    $is_i_instr ? {{21{$instr[31]}}, $instr[30:20]} :
    $is_s_instr ? {{21{$instr[31]}}, $instr[30:25], $instr[11:7]} :
    $is_b_instr ? {{20{$instr[31]}}, $instr[7],
                   $instr[30:25], $instr[11:8], 1'b0} :
    $is_u_instr ? {$instr[31:12], 12'b0} :
    $is_j_instr ? {{12{$instr[31]}}, $instr[19:12],
                   $instr[20], $instr[30:21], 1'b0} :
                  32'b0;
```

### Explanation
- **I-type:** Extracts and sign-extends the 12-bit immediate.
- **S-type:** Combines immediate bits from two instruction fields.
- **B-type:** Reconstructs the branch offset.
- **U-type:** Places the immediate in the upper 20 bits.
- **J-type:** Reconstructs the jump offset.

Sign extension preserves the value when converting it to 32 bits. B-type and J-type offsets end with `0` for alignment.

**Immediate Generation in Makerchip**
<img width="1903" height="916" alt="immediate" src="https://github.com/user-attachments/assets/d5c7adb9-8153-4274-bf49-2e3a6bbf6cc3" />
## 8. Instruction Field Extraction and Validity Checks

The processor extracts important fields from the 32-bit instruction.

### Instruction Fields
```verilog
$opcode[6:0]  = $instr[6:0];
$rd[4:0]      = $instr[11:7];
$funct3[2:0]  = $instr[14:12];
$rs1[4:0]     = $instr[19:15];
$rs2[4:0]     = $instr[24:20];
$funct7[6:0]  = $instr[31:25];
```

| Field | Purpose |
|---|---|
| `opcode` | Identifies the operation |
| `rd` | Destination register |
| `funct3` | Specifies the operation |
| `rs1`, `rs2` | Source registers |
| `funct7` | Additional operation details |

### Validity Checks

Validity signals identify which fields are used by each instruction type.
## 9. Instruction Decoding

### Objective
Instruction decoding identifies the exact operation using the `opcode`, `funct3`, and `funct7` fields.

### Implementation
```verilog
$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};

$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_bne  = $dec_bits ==? 11'bx_001_1100011;
$is_blt  = $dec_bits ==? 11'bx_100_1100011;
$is_bge  = $dec_bits ==? 11'bx_101_1100011;
$is_bltu = $dec_bits ==? 11'bx_110_1100011;
$is_bgeu = $dec_bits ==? 11'bx_111_1100011;

$is_addi = $dec_bits ==? 11'bx_000_0010011;
$is_add  = $dec_bits ==? 11'b0_000_0110011;
```

### Explanation
- Branch instructions use the same opcode but different `funct3` values.
- `ADD` and `ADDI` are identified using different opcode patterns.
- The `==?` operator supports wildcard matching using `x` bits.
```verilog
$opcode_valid = $is_r_instr || $is_i_instr || $is_s_instr ||
                $is_b_instr || $is_u_instr || $is_j_instr;

$rd_valid = $is_r_instr || $is_i_instr ||
            $is_u_instr || $is_j_instr;

$funct3_valid = $is_r_instr || $is_i_instr ||
                $is_s_instr || $is_b_instr;

$rs1_valid = $is_r_instr || $is_i_instr ||
             $is_s_instr || $is_b_instr;

$rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;

$funct7_valid = $is_r_instr;
```

These signals ensure that the processor uses only the fields required by each instruction.
## 10. Register File Read

### Objective
The register file stores 32 registers, each 32 bits wide. The processor reads source-register values after decoding the instruction.

### Implementation
```verilog
$rf_rd_en1 = $rs1_valid;
$rf_rd_index1[4:0] = $rs1;

$rf_rd_en2 = $rs2_valid;
$rf_rd_index2[4:0] = $rs2;

$src1_value[31:0] = $rf_rd_data1;
$src2_value[31:0] = $rf_rd_data2;
```

### Explanation
The register file has two read ports:
- **Read port 1:** Reads the value from `rs1`.
- **Read port 2:** Reads the value from `rs2`.

Read-enable signals depend on register-field validity. ADD uses both source registers, while ADDI uses only `rs1` and gets its second operand from the immediate.


### Register File Macro

The MYTH workshop provides a register-file macro, so we connect its signals instead of creating the register array manually.

| Signal | Purpose |
|---|---|
| `reset` | Reset control |
| `wr_en` | Write enable |
| `wr_index` | Destination address |
| `wr_data` | Data to write |
| `rd_en` | Read enable |
| `rd_index` | Source address |
## 11. ALU Operation

### Objective
The ALU performs arithmetic operations based on the instruction decoded by the processor. This implementation supports ADD and ADDI.

### Implementation
```verilog
$result[31:0] =
    $is_addi ? ($src1_value + $imm) :
    $is_add  ? ($src1_value + $src2_value) :
               32'b0;
```

### Explanation
- **ADD:** Adds two register values (`rs1 + rs2`).
- **ADDI:** Adds a register value and an immediate (`rs1 + immediate`).

The decoder selects the correct operands. In the Sum of 1 to 9 program, ADD calculates the sum, while ADDI increments the counter.
| `rd_data` | Read output |
<img width="1906" height="918" alt="alu" src="https://github.com/user-attachments/assets/05ea5290-7dcd-4547-a933-13d4de5f1045" />
## 12. Register File Write-Back

### Objective
After execution, the ALU result is stored in the destination register for future use.

### Implementation
```verilog
$rf_wr_en = $rd_valid && ($rd != 5'd0);
$rf_wr_index[4:0] = $rd;
$rf_wr_data[31:0] = $result;
```

### Explanation
- `rf_wr_en` enables writing.
- `rf_wr_index` selects the destination register.
- `rf_wr_data` carries the ALU result.

The processor writes only when the destination register is valid and not `x0`, because RISC-V register `x0` always contains zero.
<img width="1906" height="926" alt="register file write" src="https://github.com/user-attachments/assets/6cf72c03-5be5-4217-8fc9-e1aacbd3e452" />
## 13. Conditional Branching and Program Counter Redirection

### Objective
The PC normally increments by 4 to execute the next instruction. Conditional branching changes the PC when a specified condition is satisfied.

### Supported Branch Instructions

| Instruction | Condition |
|---|---|
| BEQ | Equal |
| BNE | Not equal |
| BLT | Less than (signed) |
| BGE | Greater than or equal (signed) |
| BLTU | Less than (unsigned) |
| BGEU | Greater than or equal (unsigned) |

### Branch Decision
The processor compares two source-register values to determine whether the branch is taken.

```verilog
$taken_br =
    ($is_beq  && ($src1_value == $src2_value)) ||
    ($is_bne  && ($src1_value != $src2_value)) ||
    ($is_blt  && ($src1_value <  $src2_value)) ||
    ($is_bge  && ($src1_value >= $src2_value)) ||
    ($is_bltu && ($src1_value <  $src2_value)) ||
    ($is_bgeu && ($src1_value >= $src2_value));
```

### Branch Target and PC Update

The branch target is calculated by adding the immediate to the current PC.

```verilog
$br_tgt_pc[31:0] = $pc + $imm;

$pc[31:0] = >>1$reset ? 32'b0 :
            >>1$taken_br ? >>1$br_tgt_pc :
            (>>1$pc + 32'd4);
```

If the branch condition is true, the PC jumps to the branch target. Otherwise, it moves to the next instruction (`PC + 4`).
<img width="1901" height="927" alt="final1 (1)" src="https://github.com/user-attachments/assets/7105bc6f-849f-4dcd-9895-015a122b2dfb" />
<img width="1887" height="933" alt="final2" src="https://github.com/user-attachments/assets/8f80683b-6481-4e3a-b8f7-570e08158b35" />
<img width="1907" height="922" alt="final3" src="https://github.com/user-attachments/assets/1d227c16-acf7-4bec-8320-bc14058d03ff" />

## 14. Integration of Processor Components

The instruction memory and register-file macros are instantiated to connect the processor components.

```verilog
m4+imem(@1)
m4+rf(@1, @1)
```

Data memory is not required because this program does not use load or store instructions.

```verilog
//m4+dmem(@4)
m4+cpu_viz(@4)
```

The CPU visualization macro displays the processor's internal operation in Makerchip.

## 15. Simulation Results and Waveform Analysis

The processor is tested using the **Sum of 1 to 9** program.

###  Intermediate Sum

Register `r14` (`a4`) stores the intermediate sum during each loop iteration.

| Counter | Sum |
|---:|---:|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |

The waveform confirms that the sum reaches `0x2D` (45).
### Program Counter and Internal Signals

The PC normally increments by 4. When the BLT condition is satisfied, it redirects to the loop instruction.

### Final Processor Visualization

The final Makerchip view displays the integrated processor blocks, including fetch, decode, register file, ALU and branching.
### Final Result Verification

The final result is stored in register `a0` (`x10`).

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45
45 = 0x2D
```

```verilog
*passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);
*failed = 1'b0;
```

A successful simulation confirms the expected result.
<img width="1916" height="908" alt="image" src="https://github.com/user-attachments/assets/7204b37f-8a7c-43bc-a67e-e2851663460e" />

## 16. Debugging – I-Type Detection

The earlier pattern is too broad and can incorrectly match B-type instructions.

**Earlier pattern:**
```verilog
$is_i_instr = ... || $instr[6:2] ==? 5'b1100x;
```

**Corrected pattern:**
```verilog
$is_i_instr = ... || $instr[6:2] ==? 5'b11001;
```

The corrected pattern identifies the JALR opcode more accurately.

## 17. Key Learning Outcomes

- Understand RISC-V processor architecture.
- Implement instruction fetch and decoding.
- Generate immediate values and access registers.
- Perform ALU operations and write-back.
- Implement conditional branching and PC redirection.
- Verify results using Makerchip waveforms.

## 18. Conclusion

Day 4 demonstrates the integration of major RISC-V processor components using TL-Verilog. The completed processor executes the Sum of 1 to 9 program and stores the expected result, **45 (`0x2D`)**, in register `x10`.
