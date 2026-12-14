# Experiment 040 — Linking the ARM64 Kernel

**Date:** 14 December 2026
**Project:** MITHRIL OS
**Architecture:** ARM64 (AArch64)

## 1. Objective

Combine the ARM64 startup assembly and freestanding C kernel into a single ELF executable using the GNU Linker.

## 2. Source Files

- `boot/entry.S` — ARM64 startup assembly entry point.
- `kernel/kernel.c` — Initial freestanding kernel function.
- `linker.ld` — Kernel memory layout and entry-point definition.

## 3. Linker Script

The linker script defines:

- Entry point: `_start`
- Starting address: `0x400000`
- `.text` — executable code
- `.rodata` — read-only data
- `.data` — initialized data
- `.bss` — uninitialized data

The starting address is provisional and has not been validated against a bootloader.

## 4. Build Command

The object files were linked using:

    aarch64-linux-gnu-ld -T linker.ld -o build/mithril.elf build/entry.o build/kernel.o

The linker completed successfully without errors.

## 5. ELF Verification

The resulting file was verified using:

    file build/mithril.elf
    aarch64-linux-gnu-readelf -h build/mithril.elf
    aarch64-linux-gnu-nm build/mithril.elf
    aarch64-linux-gnu-objdump -d build/mithril.elf
    aarch64-linux-gnu-objdump -h build/mithril.elf

### ELF properties

- Format: ELF64
- Architecture: AArch64
- Type: EXEC
- Byte order: Little endian
- Entry point: 0x400000
- Linking: Static

## 6. Important Observations

- `_start` is located at `0x400000`.
- `kernel_main` is located at `0x400004`.
- Both functions are present in the linked ELF executable.
- The current `_start` instruction executes `b .`, an infinite branch.
- `kernel_main` is not yet called by `_start`.

## 7. Conclusion and Limitations

Experiment 040 successfully combined the ARM64 startup assembly object and freestanding C kernel object into one statically linked ELF executable.

**Important:** `build/mithril.elf` is not yet a bootable operating system. The startup routine does not initialize a stack or call `kernel_main`. The provisional load address and bootloader handoff requirements also remain to be established.

**Result:** ARM64 kernel linking successful.
