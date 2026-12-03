# Arduino Uno Command-Line Tools

This guide is a quick reference for installing and using the command-line tools discussed in this repository. It assumes a classic **Arduino Uno R3** with an **ATmega328P**.

## Which tool should I use?

| Task | Recommended tool |
|---|---|
| Compile an Arduino `.ino` sketch | `arduino-cli` |
| Install Arduino board cores and libraries | `arduino-cli` |
| Detect Arduino boards and ports | `arduino-cli` |
| Upload an Arduino-generated HEX file | `arduino-cli` |
| Upload an arbitrary AVR ELF or HEX file directly | `avrdude` |
| Assemble and link AVR assembly | `avr-gcc` and AVR binutils |
| Build Rust AVR firmware | Cargo and `rustc` |
| Integrate Rust build, upload, and serial output | `ravedude` |

## Installation location

For manually installed user programs on Linux, prefer:

```text
~/.local/bin
```

Check whether it is already in `PATH`:

```sh
case ":$PATH:" in
  *":$HOME/.local/bin:"*) echo "~/.local/bin is in PATH" ;;
  *) echo "~/.local/bin is not in PATH" ;;
esac
```

If necessary, add this to the shell configuration file, such as `~/.profile`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Cargo-installed programs normally go in `~/.cargo/bin`. Arduino CLI is not a Rust program and should not be installed from an unofficial similarly named crate.

## Arduino CLI

Arduino CLI is the official all-in-one tool for Arduino sketch compilation, board and library management, board detection, and uploads.

### Install

Install the official binary in `~/.local/bin`:

```sh
mkdir -p "$HOME/.local/bin"

curl -fsSL \
  https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh |
  BINDIR="$HOME/.local/bin" sh
```

To pin the version documented when this guide was written:

```sh
curl -fsSL \
  https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh |
  BINDIR="$HOME/.local/bin" sh -s 1.6.0
```

Confirm the installation:

```sh
arduino-cli version
```

### Install Uno support

The AVR platform supplies the Uno board definition, compiler toolchain, upload recipe, and a compatible AVRDUDE installation:

```sh
arduino-cli core update-index
arduino-cli core install arduino:avr
arduino-cli core list
```

### Find the board and port

```sh
arduino-cli board list
```

Typical ports are `/dev/ttyACM0` on Linux, `/dev/cu.usbmodem...` on macOS, and `COM3` on Windows. The Uno R3 FQBN is:

```text
arduino:avr:uno
```

### Compile a sketch

```sh
arduino-cli compile \
  --fqbn arduino:avr:uno \
  --output-dir build \
  ./SketchName
```

Add `--verbose` to display the underlying compiler and linker commands:

```sh
arduino-cli compile \
  --fqbn arduino:avr:uno \
  --output-dir build \
  --verbose \
  ./SketchName
```

### Upload an existing HEX file

```sh
arduino-cli upload \
  --fqbn arduino:avr:uno \
  --port /dev/ttyACM0 \
  --input-file /full/path/to/firmware.hex \
  --verify
```

For a normal bootloader upload, use the application `.hex`, not a `.with_bootloader.hex` image.

Arduino CLI's `--input-file` option works for the Uno's single HEX artifact. Some other board platforms require multiple related output files; for those platforms, use matching `compile --output-dir` and `upload --input-dir` directories.

### Compile and upload a sketch

```sh
arduino-cli compile --fqbn arduino:avr:uno ./SketchName
arduino-cli upload --fqbn arduino:avr:uno --port /dev/ttyACM0 ./SketchName
```

### Useful management commands

```sh
arduino-cli core list
arduino-cli core upgrade
arduino-cli lib search Servo
arduino-cli lib install Servo
arduino-cli lib list
arduino-cli monitor --port /dev/ttyACM0 --config baudrate=115200
```

Close the serial monitor before uploading if it prevents the uploader from opening the port.

## AVRDUDE

AVRDUDE directly communicates with AVR bootloaders and hardware programmers. Arduino CLI invokes a platform-provided copy of AVRDUDE for Uno uploads, but a system installation is useful for direct control.

### Install on Debian or Ubuntu

```sh
sudo apt install avrdude
```

Confirm the installation:

```sh
avrdude -?
```

### Upload through the Uno bootloader

```sh
avrdude \
  -c arduino \
  -p atmega328p \
  -P /dev/ttyACM0 \
  -b 115200 \
  -D \
  -U flash:w:firmware.hex:i
```

Important options:

- `-c arduino`: use the Arduino-compatible serial bootloader protocol
- `-p atmega328p`: target the Uno R3 microcontroller
- `-P`: select the serial port
- `-b 115200`: use the standard Uno Optiboot upload baud rate
- `-D`: disable a full chip erase, preserving the bootloader workflow
- `-U flash:w:firmware.hex:i`: write Intel HEX data to flash

Add verbosity when diagnosing an upload:

```sh
avrdude -v -v -v -v \
  -c arduino -p atmega328p -P /dev/ttyACM0 -b 115200 -D \
  -U flash:w:firmware.hex:i
```

Do not copy Uno-specific parameters to another board without checking its MCU, bootloader protocol, and baud rate.

## AVR GNU toolchain

The AVR GNU toolchain provides the compiler driver, assembler, linker, binary utilities, AVR C library, and device startup files.

### Install on Debian or Ubuntu

```sh
sudo apt install gcc-avr binutils-avr avr-libc
```

Confirm the tools:

```sh
avr-gcc --version
avr-as --version
avr-objcopy --version
```

### Assemble and link

```sh
avr-gcc -mmcu=atmega328p -c firmware.S -o firmware.o
avr-gcc -mmcu=atmega328p firmware.o -o firmware.elf
```

### Inspect an ELF file

```sh
avr-size -C --mcu=atmega328p firmware.elf
avr-readelf -h -S -s firmware.elf
avr-objdump -d -S firmware.elf
```

### Convert ELF to Intel HEX

```sh
avr-objcopy -O ihex -R .eeprom firmware.elf firmware.hex
```

See [`../assembly/README.md`](../assembly/README.md) for the complete assembly-to-ELF explanation.

## Rust and Cargo

Install Rust using `rustup` if `cargo` and `rustc` are not already available. AVR Rust projects often require a nightly toolchain and a project-specific target configuration; follow the version requirements of the project or `avr-hal` template.

Check the installed tools:

```sh
rustc --version
cargo --version
rustup show
```

A configured project is normally built with:

```sh
cargo build --release
```

See [`../rust/README.md`](../rust/README.md) for the Rust-to-ELF compilation pipeline.

## Ravedude

Ravedude integrates AVRDUDE and a serial console into the Cargo workflow. It is useful for Rust firmware, but it does not replace Arduino CLI's `.ino` compilation, board-core management, or library management.

### Install prerequisites on Debian or Ubuntu

```sh
sudo apt install avrdude libudev-dev pkg-config
```

### Install with Cargo

```sh
cargo +stable install --locked ravedude
```

Confirm the installation:

```sh
ravedude --version
```

### Configure a Rust AVR project

Configure Ravedude as Cargo's AVR runner in `.cargo/config.toml`:

```toml
[target.'cfg(target_arch = "avr")']
runner = "ravedude"
```

Create `Ravedude.toml` next to `Cargo.toml`:

```toml
[general]
board = "uno"
open-console = true
serial-baudrate = 57600
```

The serial baud rate is the firmware console rate, not the bootloader upload rate. It must match the baud rate configured by the program.

Build, upload, and open the configured console with:

```sh
cargo run --release
```

If automatic port detection fails, add the port to `Ravedude.toml`:

```toml
[general]
board = "uno"
port = "/dev/ttyACM0"
```

## Linux serial permissions

Inspect the serial device's owning group:

```sh
ls -l /dev/ttyACM0
```

On Debian and Ubuntu it is commonly `dialout`. Add the current user to that group if necessary:

```sh
sudo usermod -aG dialout "$USER"
```

Log out and back in for the new group membership to take effect. Do not solve persistent serial permission problems by running the entire build and upload workflow as root.

## Quick workflows

### Arduino sketch

```sh
arduino-cli compile --fqbn arduino:avr:uno --output-dir build ./SketchName
arduino-cli upload --fqbn arduino:avr:uno --port /dev/ttyACM0 --input-dir build
```

### Existing HEX file

```sh
arduino-cli upload \
  --fqbn arduino:avr:uno \
  --port /dev/ttyACM0 \
  --input-file firmware.hex
```

For direct control:

```sh
avrdude -c arduino -p atmega328p -P /dev/ttyACM0 -b 115200 -D \
  -U flash:w:firmware.hex:i
```

### Rust AVR project

With Ravedude configured as the Cargo runner:

```sh
cargo run --release
```
