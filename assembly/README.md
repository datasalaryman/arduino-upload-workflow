# AVR Assembly to ELF

This directory documents how AVR assembly source becomes an ELF executable for the **Arduino Uno R3's ATmega328P**.

See [`../tools/README.md`](../tools/README.md) for installation instructions and a command reference for the AVR GNU toolchain, AVRDUDE, and Arduino CLI.

Assembly skips the C/C++ compiler's language translation stage, but it still requires an assembler and linker:

```text
Assembly source (.S or .s)
  -> optional C preprocessor
  -> AVR assembler
  -> relocatable ELF object (.o)
  -> AVR linker
  -> executable ELF file (.elf)
```

## Required tools

The standard GNU AVR toolchain provides:

- `avr-gcc`: compiler driver that can run the preprocessor, assembler, and linker
- `avr-as`: AVR assembler
- `avr-ld`: AVR linker
- `avr-objdump`: ELF disassembler and inspector
- `avr-readelf`: ELF metadata inspector
- `avr-size`: program and data size reporting

Using `avr-gcc` as the driver is generally preferable to invoking `avr-as` and `avr-ld` directly. It automatically selects device-specific options, startup objects, libraries, and linker configuration.

## `.S` versus `.s`

The filename extension controls preprocessing:

- `.S`, with an uppercase `S`, is passed through the C preprocessor before assembly. It can use `#include`, `#define`, and conditional compilation.
- `.s`, with a lowercase `s`, is sent directly to the assembler.

Preprocessing is useful for device register definitions and reusable macros. The preprocessor only transforms text; it does not generate AVR instructions itself.

## 1. Source and preprocessing

An assembly source file contains instruction mnemonics, labels, directives, symbols, and data. For example:

```asm
.section .text
.global main

main:
    sbi  0x04, 5       ; Set DDRB5: configure Uno pin 13 as output

loop:
    sbi  0x05, 5       ; Set PORTB5: drive pin 13 high
    rjmp loop
```

For a `.S` file, `avr-gcc` first runs the C preprocessor. The preprocessed source can be inspected with:

```sh
avr-gcc -mmcu=atmega328p -E blink.S -o blink.i
```

The important target option is:

```sh
-mmcu=atmega328p
```

It tells the tools which AVR device and instruction-set features are being targeted.

## 2. Assembly into a relocatable object

Compile the assembly source without linking:

```sh
avr-gcc -mmcu=atmega328p -c blink.S -o blink.o
```

Conceptually, `avr-gcc` preprocesses the file when necessary and invokes the AVR assembler. The assembler:

1. Parses instructions and assembler directives.
2. Encodes instructions whose values are already known.
3. Creates symbols for labels such as `main` and `loop`.
4. Records relocations for addresses that cannot be finalized yet.
5. Writes `blink.o` as a **relocatable ELF object file**.

The `.o` file can contain AVR machine code, but it is not yet a complete executable. Its sections have not all been assigned final addresses, and references to external symbols may remain unresolved.

The assembler can also be invoked directly:

```sh
avr-as -mmcu=atmega328p blink.s -o blink.o
```

Direct invocation does not apply C preprocessing and gives you responsibility for supplying the correct linker inputs later.

## 3. Linking into an executable ELF

Link the object file with the AVR-GCC driver:

```sh
avr-gcc -mmcu=atmega328p blink.o -o blink.elf
```

By default, this command also links the AVR C runtime startup object. That startup code provides the reset entry point, initializes runtime state, calls `main`, and supplies the expected interrupt-vector layout. A fully bare-metal project can replace the startup code and linker behavior, but must then provide these pieces itself.

During linking, the linker:

1. Combines input object files and any requested libraries.
2. Resolves symbol references between files.
3. Applies relocations now that final addresses are known.
4. Places sections according to the ATmega328P memory layout and linker script.
5. Writes an **executable AVR ELF file**.

Common sections include:

- `.vectors`: reset and interrupt vectors
- `.text`: executable instructions and flash-resident constants
- `.data`: initialized writable data copied from flash to SRAM at startup
- `.bss`: zero-initialized data allocated in SRAM

The ELF file is a structured development artifact. In addition to machine code and data, it may contain symbols, section metadata, relocation information, and debugging information.

## One-step build

Assembly and linking can be requested in one command:

```sh
avr-gcc -mmcu=atmega328p blink.S -o blink.elf
```

The intermediate object file still exists conceptually, even when the driver manages it as a temporary file.

## Inspecting the ELF file

```sh
avr-size -C --mcu=atmega328p blink.elf
avr-readelf -h -S -s blink.elf
avr-objdump -d -S blink.elf
```

- `avr-size` reports flash and SRAM usage.
- `avr-readelf` displays the ELF header, sections, and symbols.
- `avr-objdump` disassembles the linked machine code.

The executable ELF normally is not sent directly to Optiboot. A later packaging step extracts its loadable flash contents into Intel HEX:

```sh
avr-objcopy -O ihex -R .eeprom blink.elf blink.hex
```

That HEX file can then be uploaded with `avrdude` as described in the repository's main README.
