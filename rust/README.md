# Rust to AVR ELF

This directory documents how a Rust program becomes an ELF executable for the **Arduino Uno R3's ATmega328P**.

See [`../tools/README.md`](../tools/README.md) for installation instructions and a command reference for Rust, Ravedude, AVRDUDE, Arduino CLI, and the AVR GNU toolchain.

The pipeline is:

```text
Rust source (.rs)
  -> parsing, macro expansion, and type checking
  -> Rust MIR
  -> LLVM IR
  -> LLVM AVR code generation
  -> relocatable AVR object files
  -> AVR linker
  -> executable ELF file
```

Rust's AVR support is less mature than the standard Arduino AVR-GCC toolchain. Depending on the Rust release and project template, it may require nightly Rust, a custom target specification, and rebuilding the `core` library. The exact setup should therefore follow the version of `avr-hal` or another AVR runtime used by the project.

## Typical components

A Rust AVR project commonly uses:

- `rustc`: Rust frontend and LLVM-based code generation
- Cargo: dependency resolution and build orchestration
- An AVR target such as `avr-unknown-gnu-atmega328`
- `avr-gcc`: commonly used as the final linker driver
- `avr-hal`: optional hardware-abstraction crates for AVR boards and chips
- `panic-halt` or another panic handler suitable for `no_std`
- AVR binutils such as `avr-objdump`, `avr-size`, and `avr-objcopy`

The Uno cannot host Rust's normal operating-system-backed standard library. Firmware therefore normally uses:

```rust
#![no_std]
#![no_main]
```

`no_std` uses Rust's small `core` library rather than `std`. `no_main` allows the embedded runtime or HAL to provide the device-specific entry point instead of a desktop-style Rust `main` runtime.

## 1. Rust frontend

Consider a typical `avr-hal` entry point:

```rust
#![no_std]
#![no_main]

use panic_halt as _;

#[arduino_hal::entry]
fn main() -> ! {
    let peripherals = arduino_hal::Peripherals::take().unwrap();
    let pins = arduino_hal::pins!(peripherals);
    let mut led = pins.d13.into_output();

    loop {
        led.toggle();
        arduino_hal::delay_ms(500);
    }
}
```

`rustc` first performs language-level processing:

1. Parses the source into Rust syntax structures.
2. Expands declarative and procedural macros, including attributes such as `#[arduino_hal::entry]`.
3. Resolves names and crate dependencies.
4. Checks types, lifetimes, and ownership rules.
5. Monomorphizes generic code for the concrete types used by the program.

The result is lowered into Rust's **Mid-level Intermediate Representation (MIR)**. MIR is used for borrow checking and several compiler analyses and optimizations. It is compiler IR, not code uploaded to the board.

## 2. LLVM AVR code generation

After MIR processing, `rustc` lowers the program to LLVM IR. The LLVM AVR backend then:

1. Optimizes the LLVM IR.
2. Selects ATmega328P-compatible AVR instructions.
3. Allocates the AVR CPU's registers.
4. Emits machine code and relocation records.
5. Produces one or more relocatable object files.

These `.o` files use the ELF object format and contain AVR machine code, symbols, sections, and unresolved relocations. They are not yet complete firmware images.

Compiler options supplied by the selected target tell LLVM about properties such as:

- The AVR architecture and ATmega328P CPU
- Pointer and integer layouts
- Calling conventions
- The absence of a hosted operating system
- The linker and object-file format to use

## 3. Linking

Cargo ultimately asks `rustc` to link the Rust objects and their dependencies. AVR Rust projects commonly configure `avr-gcc` as the linker because it knows how to drive the GNU AVR linker and select device-specific support files.

A typical `.cargo/config.toml` contains settings conceptually similar to:

```toml
[build]
target = "avr-unknown-gnu-atmega328"

[target.avr-unknown-gnu-atmega328]
linker = "avr-gcc"

[unstable]
build-std = ["core"]
```

The exact target name and configuration can vary between Rust versions and project templates. Some setups use a checked-in JSON target specification instead of a built-in target name.

The linker:

1. Combines the program, `core`, HAL/runtime code, panic implementation, and other dependencies.
2. Resolves symbols between the generated object files.
3. Applies relocations after assigning final addresses.
4. Places interrupt vectors, executable code, constants, and SRAM data according to the AVR memory layout.
5. Produces an **executable AVR ELF file**.

The runtime or HAL must provide embedded-specific pieces such as the reset entry point, interrupt-vector arrangement, memory initialization, and transition into the Rust entry function. There is no operating system to perform this setup.

## Building with Cargo

For a correctly configured project, the release build is normally:

```sh
cargo build --release
```

Cargo places the executable under a target-specific directory similar to:

```text
target/avr-unknown-gnu-atmega328/release/<program-name>
```

Cargo executables often have no `.elf` extension, but the file is still an ELF executable. It can be copied or renamed with an `.elf` extension if desired.

The `--release` profile is important on the ATmega328P because optimization substantially reduces code size and can eliminate abstractions. Well-designed HAL types and methods often compile to the same register operations that would be written in C or assembly.

## Inspecting the ELF file

Given an output named `target/.../release/blink`, inspect it with:

```sh
avr-size -C --mcu=atmega328p target/.../release/blink
avr-readelf -h -S -s target/.../release/blink
avr-objdump -d -S target/.../release/blink
```

- `avr-size` reports flash and SRAM usage.
- `avr-readelf` shows ELF metadata, sections, and symbols.
- `avr-objdump` shows the final AVR instructions and, when debug information is available, their relationship to source code.

## ELF versus upload format

The ELF file is the linked executable and may contain metadata that does not need to be stored on the microcontroller. A subsequent step extracts loadable bytes into Intel HEX:

```sh
avr-objcopy -O ihex -R .eeprom firmware.elf firmware.hex
```

Tools such as `ravedude`, Cargo runner configurations, or `avrdude` can automate this conversion and upload. The conversion does not recompile the Rust code; it packages the already-linked AVR machine code for transfer to the Uno's bootloader.
