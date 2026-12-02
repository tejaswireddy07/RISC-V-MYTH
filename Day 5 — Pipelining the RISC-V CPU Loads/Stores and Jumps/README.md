# Day 5 — Pipelining the RISC-V CPU, Hazards, Loads/Stores and Jumps

Day 5 focuses on converting the single-cycle CPU from Day 4 into a pipelined RISC-V processor using TL-Verilog in the Makerchip IDE.

This implementation introduces multiple pipeline stages, handles data and control hazards, supports load/store operations, implements jump instructions such as `jal` and `jalr`, and extends the processor to support RV32I instructions.

The design uses the Sum of 1 to 9 assembly program to verify processor functionality.

---

## 1. Why Pipeline?

In a single-cycle CPU, every instruction performs instruction fetch, decode, register read, execution and write-back within one clock cycle.

Pipelining divides these operations into multiple stages such as `@0`, `@1`, `@2`, `@3`, `@4` and `@5`.

TL-Verilog automatically inserts pipeline registers between the stages.
<img width="1912" height="870" alt="Screenshot 2026-12-01 184946" src="https://github.com/user-attachments/assets/c1f1a58b-787a-45b2-881d-93a0a4c316ef" />

### Advantages of Pipelining

- Improves instruction throughput.
- Divides processor operations into smaller stages.
- Allows multiple instructions to execute simultaneously in different stages.
- Improves overall processor performance.

### Pipeline Hazards

Pipelining introduces three important hazards.

| Hazard | Cause | Handling |
|---|---|---|
| Control Hazard | Branch or jump changes the instruction flow. | Valid signals and PC redirection. |
| Data Hazard | An instruction depends on the result of a previous instruction. | Register bypassing and forwarding. |
| Load Hazard | Loaded data becomes available after memory access. | Instruction invalidation and load recovery logic. |

---

## 2. Next-PC Logic in the Pipelined Core

The Program Counter determines the address of the next instruction.

In this implementation, the PC selection logic is written in stage `@0`.

The next PC depends on:

- Reset condition.
- Valid branch taken.
- Valid load.
- JAL instruction.
- JALR instruction.
- Normal sequential execution.

### Important Signals

| Signal | Function |
|---|---|
| `$reset` | Reset condition. |
| `$pc` | Current program counter. |
| `$inc_pc` | Incremented program counter. |
| `$valid_taken_br` | Valid branch-taken condition. |
| `$br_tgt_pc` | Branch target address. |
| `$valid_load` | Valid load instruction. |
| `$valid_jump` | Valid jump instruction. |
| `$jalr_tgt_pc` | JALR target address. |
<img width="1907" height="913" alt="Screenshot 2026-12-02 154757" src="https://github.com/user-attachments/assets/a24fadbd-3ea7-47c4-8558-a68617717ddf" />
<img width="1897" height="908" alt="Screenshot 2026-12-02 154836" src="https://github.com/user-attachments/assets/639a5aef-19bd-4ee2-8853-74dec91da2ad" />

### PC Selection Conditions

1. During reset, PC becomes zero.
2. If a valid branch is taken, PC receives the branch target.
3. If a load instruction requires recovery, PC receives the appropriate incremented address.
4. For JAL, PC receives the branch target address.
5. For JALR, PC receives the register-relative target address.
6. Otherwise, PC follows normal sequential execution using PC + 4.

The `>>3` notation accesses a signal from three pipeline stages earlier.

---

## 3. Load / Store and the Test Program

The implementation uses the Sum of 1 to 9 program.

The program initializes registers, performs addition inside a loop and stores the final result.

Two additional instructions test data memory operations.

### Store Word (SW)

`SW` stores the value from a source register into data memory.

The memory address is calculated using:

`Memory Address = rs1 + Immediate`

### Load Word (LW)

`LW` reads data from memory and writes the loaded value into the destination register.

### Important Memory Signals

| Signal | Description |
|---|---|
| `$dmem_rd_en` | Data memory read enable. |
| `$dmem_wr_en` | Data memory write enable. |
| `$dmem_addr` | Data memory address. |
| `$dmem_wr_data` | Data written into memory. |
| `$dmem_rd_data` | Data received from memory. |
| `$ld_data` | Loaded data used for writeback. |

### Memory Operation Flow

1. Calculate the memory address.
2. Enable the memory read or write operation.
3. Perform the memory operation.
4. Receive the loaded data for LW.
5. Write the loaded value into the destination register.

The instruction memory size is configured using:

`m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)`

---

## 4. Completing the RV32I Instruction Set

The implementation extends the instruction decoder and ALU to support additional RV32I instructions.

| Instruction Group | Instructions |
|---|---|
| Arithmetic / Logic (R-Type) | ADD, SUB, AND, OR, XOR, SLL, SRL, SRA, SLT, SLTU |
| Immediate (I-Type) | ADDI, ANDI, ORI, XORI, SLLI, SRLI, SRAI, SLTI, SLTIU |
| Upper Immediate (U-Type) | LUI, AUIPC |
| Branch (B-Type) | BEQ, BNE, BLT, BGE, BLTU, BGEU |
| Jump | JAL, JALR |
| Memory | LOAD, STORE |

### Instruction Decoding

The instruction decoder extracts:

- Opcode
- Funct3
- Funct7
- Source register 1 (rs1)
- Source register 2 (rs2)
- Destination register (rd)
- Immediate value

The `$dec_bits` signal combines the relevant instruction fields to identify individual instructions.

Each instruction receives a corresponding decode signal such as `$is_add`, `$is_sub`, `$is_addi`, `$is_beq` and `$is_jal`.

The ALU uses these signals to select the appropriate operation.

---

## 5. Diagram

The processor architecture contains multiple pipeline stages inside the `|cpu` hierarchy.

The implementation includes the following major components:

- Program Counter
- Instruction Memory
- Instruction Decoder
- Register File
- Arithmetic Logic Unit
- Data Memory
- Branch and Jump Control Logic
- Pipeline Validity Control

### Important Hierarchy Blocks

- `/imem` – Instruction Memory.
- `/xreg` – Register File.
- `/cpu` – Main processor hierarchy.

The CPU visualization is instantiated using:

`m4+cpu_viz(@4)`

---

## 6. Detailed TL-Verilog Code Implementation

The complete implementation uses TL-Verilog with the RISC-V shell library.

### 6.1 TL-Verilog Version and Library Inclusion

```verilog
\m4_TLV_version 1d: tl-x.org

\SV
m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
m4_makerchip_module
```

This section:

- Specifies the TL-Verilog version.
- Includes the RISC-V shell library.
- Initializes the Makerchip module.
- Provides the macros required for the processor implementation.

### 6.2 Assembly Program – Sum of 1 to 9

The assembly program initializes registers and calculates the sum of numbers from 1 to 9.

```verilog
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

m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)
```

### Register Usage

| Register | Purpose |
|---|---|
| r10 (a0) | Stores final sum. |
| r12 (a2) | Loop limit. |
| r13 (a3) | Loop counter. |
| r14 (a4) | Running sum. |
| r15 | Stores loaded result. |

The expected final result is 45.

### 6.3 Stage @0 – Program Counter and Instruction Memory

This stage handles reset, PC selection and instruction memory addressing.

```verilog
@0
$reset = *reset;

$pc[31:0] = >>1$reset ? 32'd0 :
            >>3$valid_taken_br ? >>3$br_tgt_pc :
            >>3$valid_load ? >>3$inc_pc :
            >>3$valid_jump && >>3$is_jal ? >>3$br_tgt_pc :
            >>3$valid_jump && >>3$is_jalr ? >>3$jalr_tgt_pc :
            >>1$inc_pc;

$imem_rd_en = !$reset;

$imem_rd_addr[M4_IMEM_INDEX_CNT - 1:0] =
    $pc[M4_IMEM_INDEX_CNT + 1:2];
```

### Main Operations

- Reset handling.
- Next PC selection.
- Branch redirection.
- Jump redirection.
- Instruction memory read enable.
- Instruction memory address generation.

### 6.4 Stage @1 – Instruction Fetch and Decode

This stage fetches the instruction and identifies its format.

```verilog
@1
$inc_pc[31:0] = $pc + 32'd4;

$instr[31:0] = $imem_rd_data[31:0];
```

The processor identifies different instruction formats:

- `$is_i_instr`
- `$is_r_instr`
- `$is_s_instr`
- `$is_b_instr`
- `$is_j_instr`
- `$is_u_instr`

### Immediate Generation

The `$imm` signal generates immediate values based on the instruction format.

It supports I-type, S-type, B-type, U-type and J-type immediate formats.

### Instruction Field Extraction

The following fields are extracted:

- `$funct7`
- `$rs1`
- `$rs2`
- `$funct3`
- `$rd`
- `$opcode`

### Instruction Decoding

The `$dec_bits` signal combines instruction fields.

The decoder identifies instructions such as:

- ADD and SUB
- ADDI
- AND, OR and XOR
- SLT and SLTU
- BEQ, BNE and BLT
- LUI and AUIPC
- JAL and JALR
- LOAD and STORE

### 6.5 Stage @2 – Register File Read and Operand Selection

This stage reads source operands from the register file.

```verilog
@2
$rf_rd_en1 = $rs1_valid;
$rf_rd_index1[4:0] = $rs1;

$rf_rd_en2 = $rs2_valid;
$rf_rd_index2[4:0] = $rs2;
```

### Data Forwarding Logic

```verilog
$src1_value[31:0] =
    (>>1$rf_wr_index == $rf_rd_index1) &&
    >>1$rf_wr_en ? >>1$result : $rf_rd_data1;

$src2_value[31:0] =
    (>>1$rf_wr_index == $rf_rd_index2) &&
    >>1$rf_wr_en ? >>1$result : $rf_rd_data2;
```

This logic checks whether the required source register matches the previous destination register.

If a match occurs and write enable is active, the previous result is forwarded instead of using the old register-file value.

### Target Address Calculation

```verilog
$br_tgt_pc[31:0] = $pc + $imm;

$jalr_tgt_pc[31:0] = $src1_value + $imm;
```

- Branch and JAL target use PC plus immediate.
- JALR target uses source register value plus immediate.

### 6.6 Stage @3 – ALU and Control Logic

This stage performs arithmetic, logical and comparison operations.

### ALU Operations

The `$result` signal selects the output based on the decoded instruction.

Supported operations include:

- Addition and subtraction.
- AND, OR and XOR.
- Logical left and right shifts.
- Arithmetic right shifts.
- Signed and unsigned comparisons.
- LUI and AUIPC.
- JAL and JALR return-address generation.

### Branch Evaluation

The `$taken_br` signal checks branch conditions.

Supported conditions:

- BEQ
- BNE
- BLT
- BGE
- BLTU
- BGEU

### Instruction Validity

The implementation generates:

```verilog
$valid_taken_br = $valid && $taken_br;

$valid_load = $valid && $is_load;

$valid_jump = $valid && $is_jump;
```

These signals identify valid branch, load and jump instructions.

### Hazard Control

The `$valid` signal prevents instructions affected by previous control-flow operations from performing unwanted operations.

### Register File Write Control

```verilog
$rf_wr_en = ($rd_valid && $rd != 5'b0 && $valid) ||
            >>2$valid_load;

$rf_wr_index[4:0] =
    >>2$valid_load ? >>2$rd : $rd;

$rf_wr_data[31:0] =
    >>2$valid_load ? >>2$ld_data : $result;
```

This logic selects the destination register and write data.

For normal instructions, the ALU result is selected.

For load instructions, the loaded memory data is selected.

### 6.7 Stage @4 – Data Memory Access

This stage controls data memory operations.

```verilog
@4
$dmem_rd_en = $valid_load;

$dmem_wr_en = $valid && $is_s_instr;

$dmem_addr[3:0] = $result[5:2];

$dmem_wr_data[31:0] = $src2_value;
```

### Main Operations

- Enables memory reads.
- Enables memory writes.
- Generates memory addresses.
- Provides store data.
- Handles LW and SW operations.

### 6.8 Stage @5 – Load Data and Verification

This stage receives the data returned by data memory.

```verilog
@5
$ld_data[31:0] = $dmem_rd_data;
```

### Simulation Verification

```verilog
*passed =
    |cpu/xreg[15]>>5$value ==
    (1+2+3+4+5+6+7+8+9);

*failed = 1'b0;
```

The pass condition checks whether register x15 contains the expected sum of 45.

### 6.9 Macro Instantiations

The processor uses the following macros:

```verilog
|cpu
   m4+imem(@1)
   m4+rf(@2, @3)
   m4+dmem(@4)

m4+cpu_viz(@4)
```

| Macro | Purpose |
|---|---|
| `m4+imem(@1)` | Instantiates instruction memory. |
| `m4+rf(@2, @3)` | Instantiates register file with read and write stages. |
| `m4+dmem(@4)` | Instantiates data memory. |
| `m4+cpu_viz(@4)` | Generates CPU visualization. |

---
<img width="1761" height="930" alt="Screenshot 2026-12-02 153636" src="https://github.com/user-attachments/assets/08f5f894-9f81-4a15-b66f-40531f848eb3" />
<img width="1903" height="912" alt="Screenshot 2026-12-02 153734" src="https://github.com/user-attachments/assets/065a1791-c986-4682-9dd7-7e63e6f96e54" />
<img width="1911" height="897" alt="Screenshot 2026-12-02 153915" src="https://github.com/user-attachments/assets/16db6f03-77ee-4cea-9309-f6e5d7070427" />
<img width="1908" height="921" alt="Screenshot 2026-12-02 153938" src="https://github.com/user-attachments/assets/1f0ba70f-1afd-49c9-adaf-f6b6d88061e5" />
<img width="1881" height="896" alt="Screenshot 2026-12-02 154008" src="https://github.com/user-attachments/assets/75ffa3ec-59a2-44f6-8d83-bcdc692a47fa" />

## 7. Day 5 Summary

- Converted the single-cycle CPU into a pipelined RISC-V processor.
- Distributed processor operations across multiple TL-Verilog stages.
- Implemented instruction fetching and decoding.
- Added RV32I arithmetic and logical instructions.
- Implemented register bypassing and forwarding.
- Handled data, control and load hazards.
- Implemented branch and jump instructions.
- Added load and store operations.
- Integrated instruction memory, register file and data memory.
- Verified the Sum of 1 to 9 program with an expected result of 45.

---

## 8. Tools Used

- Makerchip IDE
- TL-Verilog
- RISC-V RV32I
- SandPiper
- Verilator
- RISC-V MYTH Workshop
