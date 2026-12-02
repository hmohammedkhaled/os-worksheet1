os-worksheet1/

├── README.md

└── src/

├── asm_io.asm

├── asm_io.inc

├── driver.c

├── task1.asm

└── task1.o / driver.o / asm_io.o / task1

Task 1: Basic x86 Assembly and C Integration

Overview

Task 1 is about writing a x86 assembly program named task1.asm. This program does math on two integers that live in global memory. It then shows the result by calling routines from asm_io.asm. The assembly code offers an entry point called asm_main, which the C driver driver.c calls.

Implementation Details

1. C Driver (src/driver.c)

The driver file is the part of the C runtime. It declares the external assembly function asm_main using the cdecl calling convention and returns its status code:

```c

#include <stdio.h>

int __attribute__((cdecl)) asm_main(void);

int main() {

int ret_status;

ret_status = asm_main();

return ret_status;

}

```

2. Assembly Program (src/task1.asm)

The assembly program declares two 32‑bit integers (num1 and num2) in the.data segment. The asm_main routine does the following:

- Sets up a stack frame (enter 0, 0) and saves general‑purpose registers (pusha).

- Loads num1 into the EAX register. Adds num2 to EAX.

- Calls print_int to display the sum in EAX, then calls print_nl for a line break.

- Restores registers (popa), places the exit code 0 in EAX. Cleans up the stack frame (leave, ret).

```Asm

%include "

segment.data

num1 dd 25          ; First integer

num2 dd 17          ; Second integer

segment.text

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

```

Building and Running Task 1

To compile, assemble, link and execute the program on CSCTCloud, run the following commands inside the src/ directory:

```bash

# Assemble assembly source files into 32‑bit ELF object files

nasm -f elf task1.asm -o task1.o

nasm -f elf asm_io.asm -o asm_io.o

# Compile C driver into 32‑bit object file

gcc -m32 -c driver.c -o driver.o

# Link object files into final executable (-no-pie disables position‑independent execution)

gcc -m32 driver.o task1.o asm_io.o -o task1 -no-pie

# Run the program

./task1

```

Results & Output

Running./task1 outputs the sum of 25 and 17:

```

42

```

Task 2: Loops and Conditionals in x86 Assembly

Overview

Task 2 looks at how to control program flow in 32‑bit x86 assembly. It covers jumps (cmp, jle, jge, jl, jg), looping with the loop instruction, manipulating strings and indexing arrays with relative offsets.

Task 2.1: Input Validation and String Loops (task2_1.asm)

Description & Logic

This program asks the user for a name and an iteration count N. It checks that 50 < N < 100:

- String Input: Reads characters via call read_char into a 64‑byte buffer in.bss until a newline (ASCII 10) or carriage return (ASCII 13) appears, adds a null terminator (0).

- Range Validation: Uses cmp with jumps (jle and jge) to enforce 50 < N < 100. If N ≤ 50 or N ≥ 100, execution jumps to invalid_range to show an error message.

- Loop Execution: Stores N into ECX. Uses the x86 loop instruction to repeatedly output "Welcome, <Name>!". The ECX register is saved on the stack (push ecx / pop ecx) around string I/O calls to keep the counter intact.

Key Code Snippet

```asm

; range: 50 < EAX < 100

cmp eax, 50

jle invalid_range           ; Jump if EAX <= 50

cmp eax, 100

jge invalid_range           ; Jump if EAX >= 100

```

; Print string N times using ECX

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

Verification & Screenshots

Valid Case ($N = 55$): In a case when N equals 55, the program prints "Welcome, <Name>!" fifty five times.

Invalid Case ($N = 30$ or $N = 100$): When N is 30 or 100, the program prints "Error: Number must be greater than 50 and less than 100.”.

Task 2.2: Array Allocation and Summation (task2_2.asm)

Description & Logic

This program shows how to reserve memory in a block, fill an array step by step and then add all the numbers together:

Memory Reservation: The program reserves one hundred double-word slots, totaling four hundred bytes, in the.bss section: array resd 100.

Initialization Loop: EBX acts as a byte offset, moving forward by four bytes each time because integers are 32 bits. ECX starts at one hundred. Counts the loop, writing numbers from one to one hundred into [array + ebx].

Summation Loop: The program walks through each array element, adding the values to EAX so that it ends up with the sum from one to one hundred, which equals five thousand fifty.

Key Code Snippet

; Initialize array with values 1 to 100

mov ecx, 100            ; Loop count

mov ebx, 0              ; Byte offset (0, 4, 8,...)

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

gcc -m32 driver.o task2_2.o asm_io.o -o task2_2 -pie

./task2_2

Output

The program outputs that the sum of numbers from one to one hundred equals five thousand fifty.

Task 2.3: Dynamic Range Validation and Summation (task2_3.asm)

Description & Logic

This task builds on Task 2.2. Lets the user choose which part of the array to sum, from a start index S to an end index E.

Input & Validation: The program asks the user for a start index S and an end index E. It checks that one is not less than S, S is not greater than E and E does not exceed one hundred, using comparison instructions and conditional jumps (jl, jg).

Offset & Iteration Calculation:

Initial Offset: The starting byte address is computed by taking S minus one, multiplying by four and using a shift (shl eax, 2).

Loop Count: The number of steps the loop will run is found by subtracting S from E, adding one and putting the result into ECX.

Summation: Each loop adds the array element at [array + ebx] to a running total, repeating this for ECX steps.

Key Code Snippet

; Calculate loop count: ECX = (end. Start + 1)

mov ecx, [end_val]

sub ecx, [start_val]

inc ecx

; Calculate starting byte offset: EBX = (start. 1) * 4

Mov eax, [start_val]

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

Verification & Screenshots

When the range is from one to ten, the program prints fifty five.

When the range is from one to one hundred, the program prints five thousand fifty.

If the user enters a range, for example start 20 and end 10, the program shows the error message: "Error: Invalid range! Ensure 1 <= start <= end <= 100.”
