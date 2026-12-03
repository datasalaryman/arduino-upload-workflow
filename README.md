# How Arduino Uno Code Is Compiled and Uploaded

This document assumes the **classic Arduino Uno R3**, which uses an **ATmega328P** microcontroller. The Uno R4 is different: it uses a 32-bit Renesas RA4M1 with an Arm Cortex-M4 CPU rather than AVR.

## Repository guides

- [`assembly/README.md`](assembly/README.md): AVR assembly to ELF
- [`rust/README.md`](rust/README.md): Rust to AVR ELF
- [`tools/README.md`](tools/README.md): installing and using Arduino CLI, AVRDUDE, Ravedude, and the AVR GNU toolchain

## Compilation pipeline

An Arduino `.ino` sketch is not compiled to virtual-machine bytecode. It is compiled to native AVR machine code.

### 1. Arduino preprocessing

The Arduino build system:

- Concatenates the sketch's `.ino` files.
- Adds `#include <Arduino.h>`.
- Automatically generates function prototypes.
- Treats the resulting source as C++.

### 2. C/C++ compilation

`avr-g++` compiles the sketch, libraries, and Arduino core. Typical target options include:

```sh
-mmcu=atmega328p -DF_CPU=16000000L
```

Each source file is compiled into an AVR object file (`.o`).

### 3. Linking

The AVR linker combines:

- The sketch
- Included libraries
- Arduino core code such as `main()`, `digitalWrite()`, and `Serial`
- AVR startup and runtime code

The result is an **ELF executable** containing machine code, data, symbols, and debugging metadata.

### 4. Conversion for uploading

`avr-objcopy` extracts the relevant flash contents from the ELF executable and writes an **Intel HEX** (`.hex`) file.

Intel HEX is a textual container containing addresses, data bytes, and checksums. It is not an instruction set.

The complete process is:

```text
.ino
  -> Arduino preprocessing
  -> generated C++
  -> avr-g++ / avr-gcc
  -> AVR object files
  -> linker
  -> ELF executable
  -> avr-objcopy
  -> Intel HEX file
```

The exact commands can be viewed with Arduino CLI:

```sh
arduino-cli compile --fqbn arduino:avr:uno --verbose SketchName
```

## Target instruction set

The Uno R3 targets the **8-bit AVR instruction set**, specifically the implementation provided by the ATmega328P.

Important characteristics include:

- 8-bit Harvard architecture
- 32 general-purpose 8-bit registers
- Mostly 16-bit instructions, with some 32-bit instructions
- Separate program-flash and SRAM address spaces
- 32 KB flash
- 2 KB SRAM
- 1 KB EEPROM
- 16 MHz clock on a standard Uno R3
- Native instructions such as `LDI`, `MOV`, `ADD`, `RJMP`, `CALL`, `IN`, and `OUT`

For example, C++ such as:

```cpp
PORTB |= _BV(PORTB5);
```

may compile to AVR instructions that read an I/O register, set a bit, and write it back. When optimization and addressing constraints permit, the compiler may use a single `SBI` instruction.

The resulting program is therefore **native machine code**, not virtual-machine bytecode.

## How uploading works

A normal Uno R3 contains a small bootloader, usually **Optiboot**, in the upper portion of the ATmega328P's flash.

The upload sequence is approximately:

1. The Arduino IDE or `arduino-cli` invokes **`avrdude`**.
2. The Uno's USB-to-serial interface, usually an ATmega16U2, appears as a serial port.
3. Opening the port toggles DTR or RTS.
4. A capacitor converts that transition into a reset pulse for the ATmega328P.
5. After reset, Optiboot runs briefly and listens on the UART.
6. `avrdude` communicates with it using an STK500-compatible protocol, commonly described as **STK500v1**.
7. The bootloader receives flash pages and writes them into program flash using the MCU's self-programming capability.
8. When uploading finishes or times out, the bootloader jumps to the uploaded application.

A representative upload command resembles:

```sh
avrdude \
  -p atmega328p \
  -c arduino \
  -P /dev/ttyACM0 \
  -b 115200 \
  -D \
  -U flash:w:SketchName.ino.hex:i
```

The `:i` indicates that the input uses Intel HEX format.

## What is stored in flash?

The `.hex` file describes bytes to place at particular flash addresses. Those bytes include:

- AVR machine instructions
- Constants stored in flash
- Initialization data copied into SRAM during startup

The bootloader remains in a protected upper flash region. The application occupies the lower flash region and starts through the reset and runtime startup path. SRAM variables are initialized at startup; EEPROM is separate and is normally unchanged by a sketch upload.

## Uploading without the bootloader

An ISP programmer, such as another Arduino running the **Arduino as ISP** sketch, can program the ATmega328P directly:

```text
Computer -> ISP programmer -> SPI programming interface -> ATmega328P flash
```

This method:

- Does not use the serial bootloader.
- Can program flash, EEPROM, and fuse bits.
- Can reclaim the flash space normally occupied by the bootloader.
- Requires an ISP connection and may overwrite the bootloader.

## Uno R4 distinction

The **Uno R4** does not use the AVR architecture. Its Renesas RA4M1 contains a 32-bit Arm Cortex-M4 CPU, so it uses an Arm compilation and upload toolchain rather than the ATmega328P AVR pipeline described above.
