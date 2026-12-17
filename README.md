# rei

> *"The Instructioneer wasn't given a file to assemble."*

A tiny, work-in-progress x86-64 assembler written in Go. Built for fun, learning, and the absolute joy of turning human-readable mnemonics into raw bytes (and ELF objects).

## What can it do?

Right now, `rei` is capable of:

- Assembling Intel-style x86-64 assembly with sections, labels, and decimal/hex/octal immediates
- Emitting 64-bit ELF object files (`.o`) with symbols, or raw machine code (`.bin`)
- Handling **two** whole instructions: `mov` and `add` (see [TODO.md](TODO.md) for what is and isn't implemented)

## Quick start

```sh
go build ./cmd/rei
```

Write some assembly (`hello.asm`):

```nasm
section .text

_start:
    mov rax, 42
    add rax, 0x10
```

Summon the Instructioneer:

```sh
# Emit a 64-bit ELF object file (hello.o)
./rei hello.asm

# Or emit raw machine code (hello.bin)
./rei --binary hello.asm

# Pick your own output path
./rei -o out.o hello.asm
```
