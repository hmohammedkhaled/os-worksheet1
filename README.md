# UFCFWK-15-2 Operating Systems: Worksheet 1

**Student Name:** Hafiz Khaled  
**Module:** UFCFWK-15-2 Operating Systems  
**Server:** CSCTCloud (`csctcloud.uwe.ac.uk`)  

---

## Directory Structure

```text
os-worksheet1/
├── README.md
└── src/
    ├── asm_io.asm
    ├── asm_io.inc
    ├── driver.c
    ├── task1.asm
    └── task1.o / driver.o / asm_io.o / task1

Task 1: Overview of Basic x86 Assembly and C Integration
The task was to write an x86 assembly program (task1.asm) that performed some basic arithmetic on integers stored in global memory, and output the result using functions provided by asm_io.asm. The assembly program declares an entry point asm_main, which is called from a normal C driver (driver.c).

Implementation Notes
1. C Driver (src/driver.c) The driver file is the main entry point for the C runtime system. It declares the external assembly function `asm_main` with the `cdecl` calling convention, and returns its status code: #include <stdio.h>

int __attribute__((cdecl)) asm_main(void);

int main() {
    int ret_status;
    ret_status = asm_main();
    return ret_status;
}

2. Assembly Code (src/task1.asm)
In the assembly code, it declares two 32-bit double-word integers (num1 and num2) in the .data segment. The asm_main function performs the following tasks:

Creates a normal stack frame (enter 0, 0), saves all the general-purpose registers (pusha).

Move num1 into the EAX register and add num2 to EAX.

It calls print_int to print the sum in EAX, and then calls print_nl to print a newline.

popa ; restore registers mov eax, 0 ; return code leave ; clean up stack frame ret

%include "asm_io.inc"

segment .data
    num1 dd 25          ; First integer
    num2 dd 17          ; Second integer

segment .text
    global asm_main

asm_main:
    enter 0, 0          ; Set up stack frame
    pusha               ; Save registers

    mov eax, [num1]     ; Load num1 into EAX
    add eax, [num2]     ; Add num2 to EAX

    call print_int      ; Print the result in EAX
    call print_nl       ; Print a newline character

    popa                ; Restore registers
    mov eax, 0          ; Return status 0
    leave               ; Clean up stack frame
    ret

Task 1: Building and running
To compile, assemble, link and run the program on CSCTCloud, enter the following commands in the src/ directory:
Compile the assembly source files to 32-bit ELF object files using nasm -f elf task1.asm -o task1.o and nasm -f elf asm_io.asm -o asm_io.o.

Compile the C driver to a 32 bit object file with gcc -m32 -c driver.c -o driver.o

gcc -m32 driver Link object files to make the final executable (-no-pie disables position-independent execution)o task1.o asm_io.o -o task1 -no-pie

Run the program ./task1 

Running ./task1 shows the sum of 25 and 17: 42

Task 2 – x86 Assembly Conditionals & Loops

Introduction

This task demonstrates 32-bit x86 assembly conditionals and jumps including: cmp, jle, jge, jl and jg. Further topics include: loops which reference registers; and string and array access using offset.

Task 2.1 – Input and String Looping (task2_1.asm)

Description

The program requests a users name and a number $N$. It then checks that $N$ is between 50 and 100.

String Input

Characters are entered using call read_char and stored in a 64 byte buffer in .bss. Data entry ceases when either a newline (ASCII 10) or carriage return (ASCII 13) is detected. A null (0) is added to the end of the string.

Number Range Check

The program compares $N$ using cmp. Should $N$ be ≤50 or ≥100, it transfers execution to the label invalid_range where an error message is printed.

String Output Loop

$N$ is placed in ECX and the x86 loop command is used to print “Welcome, !” $N$ times. push and pop operations are used to save and restore ECX values so that library routines do not modify the loop control variable during string input/output.

Key Code Snippet

    ; Validate range: 50 < EAX < 100
    cmp eax, 50
    jle invalid_range           ; Jump if EAX <= 50
    cmp eax, 100
    jge invalid_range           ; Jump if EAX >= 100

    ; Print welcome string N times using ECX
    mov ecx, eax                ; Set loop counter
print_welcome_loop:
    push ecx                    ; Save loop counter
    mov eax, welcome_prefix
    call print_string
    mov eax, name_buf
    call print_string
    mov eax, welcome_suffix
    call print_string
    call print_nl
    pop ecx                     ; Restore loop counter
    loop print_welcome_loop     ; Decrement ECX and repeat if ECX > 0


Build & Run Commands

nasm -f elf task2_1.asm -o task2_1.o
gcc -m32 driver.o task2_1.o asm_io.o -o task2_1 -no-pie
./task2_1


Validation and evidence

Valid case (N = 55): Outputs ‘Welcome, !’ 55 times.

Invalid case (N = 30 or 100): Outputs "Error: Number must be strictly greater than 50 and less than 100."

Task 2.2 – Array creation and summing (task2_2.asm)

Explanation

This programme illustrates how to allocate space for an array, populate it and then sum its elements.

Space Allocation: Allocates 100 double word (400 byte) entries to an array within the .bss segment: array resd 100.

Array Population: EBX acts as a byte pointer, which is increased by 4 for every 32-bit integer. The counter register (ECX) is first set to 100. The numbers 1 to 100 are then inputted to [array + ebx].

Array Summing: The offset addresses of the array are cycled through. The value of each element is added to EAX so that the sum of i (from 1 to 100) can be calculated (this equals 5050).

Key Code Snippet

    ; Initialize array with values 1 to 100
    mov ecx, 100            ; Loop count
    mov ebx, 0              ; Byte offset (0, 4, 8, ...)
    mov eax, 1              ; Initial integer value

init_loop:
    mov [array + ebx], eax  ; Write value into array
    add ebx, 4              ; Move to next dword
    inc eax                 ; Next integer value
    loop init_loop

    ; Sum all elements in array
    mov ecx, 100            ; Reset counter
    mov ebx, 0              ; Reset byte offset
    mov eax, 0              ; Accumulator

sum_loop:
    add eax, [array + ebx]  ; Add element to total
    add ebx, 4              ; Advance offset
    loop sum_loop


Build & Run Commands

nasm -f elf task2_2.asm -o task2_2.o
gcc -m32 driver.o task2_2.o asm_io.o -o task2_2 -no-pie
./task2_2


Sum of bytes 1-100 = 5050

Task 2.3 – Variable range sum

Description

Generalises on Task 2.2 to allow for variable start and end points ($S$ and $E$) of a sum.

Input & Validation

Requests start and end values for $S$ and $E$. Compares these to ensure that $1 \leq S \leq E \leq 100$ is satisfied and uses jl and jg conditional jumps for this.

Offset and Loop Determination

Offset

Determined by $(S - 1) \times 4$. Bitwise shift left (shl eax, 2) facilitates this multiplication by 4.

Loop

Number of loop repetitions is determined by $\text{count} = E - S + 1$, and is then placed into register ECX.

Sum

Values are summed from the array at address [array + ebx] for ECX number of times.

Key Code Snippet

    ; Calculate loop count: ECX = (end - start + 1)
    mov ecx, [end_val]
    sub ecx, [start_val]
    inc ecx

    ; Calculate starting byte offset: EBX = (start - 1) * 4
    mov eax, [start_val]
    dec eax
    shl eax, 2                  ; Multiply by 4
    mov ebx, eax

    mov eax, 0                  ; Clear accumulator

range_sum_loop:
    add eax, [array + ebx]
    add ebx, 4                  ; Next element offset
    loop range_sum_loop


Build & Run Commands

nasm -f elf task2_3.asm -o task2_3.o
gcc -m32 driver.o task2_3.o asm_io.o -o task2_3 -no-pie
./task2_3


Checking

For Range 1-10: returns 55.

For Range 1-100: returns 5050.

Incorrect range (for example S = 20 and E = 10): Prints an error message that reads, "Error: Invalid range! Ensure 1 <= start <= end <= 100."

---

Task 3 – Makefile

A `Makefile` was developed within the `src/` directory so that it could be used to easily build, assemble and link all of the worksheets.

Build

To build all the worksheets:

```bash

make all

Task 3: Automated Build Pipeline (Makefile)

Overview

To automate assembly, compilation, and linking across all programs, a modular Makefile was created inside the src/ directory. It uses nasm for 32-bit ELF assembly, gcc for 32-bit C driver compilation, and links target binaries with non-position-independent execution (-no-pie).

Makefile Architecture

CC = gcc
CFLAGS = -m32 -no-pie
ASM = nasm
ASMFLAGS = -f elf

TARGETS = task1 task1_2 task2_1 task2_2 task2_3

all: $(TARGETS)

# Pattern rule for assembling NASM source files
%.o: %.asm
	$(ASM) $(ASMFLAGS) $< -o $@

# Pattern rule for compiling C source files
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# Linking target binaries
task1: driver.o task1.o asm_io.o
	$(CC) $(CFLAGS) $^ -o $@

task1_2: driver.o task1_2.o asm_io.o
	$(CC) $(CFLAGS) $^ -o $@

task2_1: driver.o task2_1.o asm_io.o
	$(CC) $(CFLAGS) $^ -o $@

task2_2: driver.o task2_2.o asm_io.o
	$(CC) $(CFLAGS) $^ -o $@

task2_3: driver.o task2_3.o asm_io.o
	$(CC) $(CFLAGS) $^ -o $@

clean:
	rm -f *.o $(TARGETS)

.PHONY: all clean


Build Commands

Build All Tasks:

make all


Build an Individual Task:

make task1
make task2_3


Clean All Object Files and Executables:

make clean
