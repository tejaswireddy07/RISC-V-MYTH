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
