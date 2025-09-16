# Overview
This repository contain the details and code for the 32-bit MIPS32 based RISC Processor, it is implemented in 5-Stage pipelined configuration and follows Von-Newmann Architecture.
# ▫️MIPS32
- All the memory and register width is of 32 bits
- 32 general purpose register [R0 to R31]
- R0 is hardwired to logic 0.
- 32-bit program counter (special purpose register)
- No flag register (carry, zero, sign etc)
- Very few Addressing Modes
- Only Load and Store instruction can access memory
- Memory is word addressable (word size is 32-bit)
# ▫️Addressing Modes
  |  Addressing Mode          |  Example Instruction  |
  |-------------------------  |-----------------------|
  |  Register addressing      |  ADD R1,R2,R3         |
  |  Immediate addressing     |  ADDI R1,R2,300       |
  |  Base addressing          |  LW R5, 150(R7)       |
  |  PC relative addressing   |  BEQZ R3, Label       |
  |  Pseudo-direct addressing |  J Label              |
# ▫️Instruction
  Not all instruction of MIPS32 are considered in the design, for implementation sake only a few instructions are considered that is mentioned below:
 - Arithmetic and Logic Instructions (only operands)
```asm
ADD R1,R2,R3     # R1 = R2 + R3
ADD R1,R2,R0     # R1 = R2 + 0
SUB R12,R10,R8   # R12 = R10 – R8  
AND R20,R1,R5    # R20 = R1 & R5  
OR R11,R5,R6     # R11 = R5 | R6  
MUL R5,R6,R7     # R5 = R6 * R7  
SLT R5,R11,R12   # If R11 < R12, R5=1; else R5=0
```
- Arithmetic and Logic Instructions (immediate operand)

```asm
ADDI R1,R2,25    # R1 = R2 + 25  
SUBI R5,R1,150   # R5 = R1 – 150  
SLTI R2,R10,10   # If R10<10, R2=1; else R2=0
```
- Load and Store Instructions

```asm
LW R2,124(R8)    # R2 = Mem[R8+124]  
SW R5,-10(R25)   # Mem[R25-10] = R5
```
- Branch Instructions

```asm
BEQZ R1,Loop     # Branch to loop if R1=0  
BNEQZ R5,Label   # Branch to Label if R5!=0
```
- Jump Instruction

```asm
J Loop           # Brach to loop unconditionally
```
- Miscellaneous Instruction

```asm
HLT              # Halt execution
```
# ▫️Stages of Execution
The instruction execution are in the following order:
1. IF: Instruction Fetch
2. ID: Instruction Decode
3. EX: Execution / Effective Address Calculation
4. MEM: Memory Access / Branch Completion
5. WB: Register Write-back
# ▫️Pipelined Datapath
<img width="863" height="414" alt="image" src="https://github.com/user-attachments/assets/504de542-3782-41a5-ac42-6195ae382cd5" />

