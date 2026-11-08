# Executable Blocks
A ShmMem segment can be made executable. Binary code, a "blob" written in assembler or C, is then stored in it like any other value, and run as a native thread inside the Gambas program with [ShmThread](https://github.com/justlostintime/ShmMem/wiki/ShmMem-Datatypes-%E2%80%90-ShmThread). This is meant for in memory JIT code and for very fast functions working on shared data.

**Be careful:** the code runs inside your program, with no checks. A bad blob crashes the whole program, and it can overwrite any memory of the process.

The project provides templates for blobs in assembler and C, with the scripts that build them, in the `templates` directory. The example `Examples/vTestApps/Executable_Shared_Segments/TestExecutableBlocks.module` loads and runs all of them.

# Making an executable segment
Pass True as the isExecutable parameter (the fifth) when the segment is created:
```
Dim smem As New ShmMem(1280000, "test", 3000, 2.2, True)   ' length, name, symbols, lock timeout, executable
```
The segment is mapped with execute permission, and gets the permissions &O770 instead of &O660.

# Loading and running a blob
Store the binary in a variable and create a ShmThread on it:
```
With smem
    !a = File.Load("templates/pthreadPassString.bin")      ' the binary is stored in the segment
    Dim a As New ShmThread(smem, "a")                       ' a thread running the code of variable a
    a.Execute("Hello from Gambas\n")                        ' run it, wait for it to finish
End With
```
A ShmThread can also be created:
* on a virtual address in the segment: `New ShmThread(smem, VirtualAddress)`
* on new memory: `New ShmThread(smem, "", 4000)` allocates 4000 bytes for the program, then copy the code into it with `e[0] = File.Load("templates/pthreadPassStruct.bin")`.

## Execute
* Execute(Optional arg As Pointer = Null, WaitToComplete As Boolean = True) As Variant
* Starts the code as a new pthread. The code starts at the first byte of the blob, with arg as its only argument, in register rdi (the x86-64 C calling convention).
* WaitToComplete = True waits for the thread and returns its result. With False it returns at once: call WaitComplete() before reading anything the thread writes.
* WaitComplete(), Cancel() and Kill() are described on the [ShmThread](https://github.com/justlostintime/ShmMem/wiki/ShmMem-Datatypes-%E2%80%90-ShmThread) page.

## Passing data
The templates show three ways to pass data:
* **A string:** `a.Execute("message")` passes the address of the string's characters. End it with "\0" if the code looks for the end of the string.
* **A value:** `b.Execute(2)` passes the number itself, in rdi.
* **A structure:** `c.Execute(Object.Data(MyStruct))` passes the address of a Gambas structure. The code reads and writes its fields at their offsets, and by convention the first field is the result:
```
Public Struct messitup
    result As Long          ' offset 0, set by the thread
    value As Long           ' offset 8
    message As String       ' offset 16, a pointer to the characters
    writeLen As Long        ' offset 24
End Struct
```
Read the fields the thread writes only after it has finished.

# Rules for a blob
* x86-64 Linux code, position independent: the blob is loaded at any address.
* The entry point is the first byte of the blob.
* No libraries: the blob is not linked to libc or anything else, so it can not call printf, malloc or pthread functions. Use Linux system calls (the templates use write, open, close and exit).
* Everything the code needs, its data included, must be inside the blob, reached relative to the instruction pointer.
* End the thread with the exit system call (SYS_exit, 60), as the templates do. Never use exit_group (231): it ends the whole program.

# The templates
In the `templates` directory of the project:

| File | What it is |
|------|------------|
| pthreadPassString.asm | Assembler: receives a string, writes it and a log entry |
| pthreadPassValue.asm | Assembler: receives a value, writes a message that many times |
| pthreadPassStruct.asm | Assembler: receives a structure, uses its fields and sets its result |
| pthreadStruct.c | C: receives the same structure, writes the message value times and sets result and writeLen |
| buildAsm | Builds the three assembler templates |
| buildC | Builds the C template |
| linkinfo | Linker script used by buildC: puts the code at address 0 |
| thread_example.c, thread_example.s | Not a blob: a stand-alone C program using pthreads, and its assembler output, kept for reference |

The assembler templates append a line to /tmp/shm_exec.log each time they run.

## Building the assembler blobs
The assembler templates need the flat assembler, fasm (`sudo apt install fasm`). Run in the templates directory:
```
./buildAsm
```
It runs `fasm name.asm name.bin` for each template. fasm writes a flat binary directly: no linking is needed.

## Building the C blob
The C template needs gcc and binutils (ld, objcopy, objdump). Run in the templates directory:
```
./buildC
```
It does:
1. `gcc -g -fPIE -finline-functions -fno-stack-protector -c pthreadStruct.c`: position independent code, without the stack protector, which needs libc.
2. `ld -T linkinfo -o pthreadStruct.elf pthreadStruct.o --entry threadEntry -z noexecstack`: links at address 0.
3. `objcopy -O binary -j .text pthreadStruct.elf pthreadStruct.bin`: keeps only the code.
4. `objdump -d -M intel -S pthreadStruct.elf > C_dump.txt`: a disassembly, to check the result.

Rules for the C code, followed by pthreadStruct.c:
* The entry function (threadEntry) must be the first function in the file.
* Only the .text section is kept: no global or static variables, and no string constants.
* System calls are made with inline assembler, see showMsg and ThreadExit in the template.

## Running the example
The example loads the blobs from `templates/`, so run it from the project directory, after building them:
```
cd templates && ./buildAsm && ./buildC && cd ..
```
Then run TestExecutableBlocks from the IDE, or `gbx3 -s TestExecutableBlocks .` in the project directory. It runs each blob 1001 times (RepeatLoop), without waiting for the threads (WaitComplete = False), so the results it prints while the threads are still running can be 0.
