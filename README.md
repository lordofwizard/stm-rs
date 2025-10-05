# STM32F103C6T6 LED Blink in Rust

A simple LED blink program for the STM32F103C6T6 microcontroller written in Rust.

## Board Specifications

- **Target**: STM32F103C6T6
- **Core**: ARM Cortex-M3 @ 72MHz
- **Memory**: 32KB Flash, 10KB SRAM

## Features

- Blinks the built-in LED (PC13) every 200ms
- Uses the STM32F1xx HAL crate
- System clock configured to 72 MHz

## Prerequisites

1. **Rust toolchain** with target support:
   ```bash
   rustup target add thumbv7m-none-eabi
   ```

2. **Cargo-binutils** (optional, for inspecting binaries):
   ```bash
   cargo install cargo-binutils
   rustup component add llvm-tools-preview
   ```

3. **Flashing tools** (choose one):
   - **probe-rs / cargo-flash** (recommended - Rust-native):
     ```bash
     # Install probe-rs tools
     curl --proto '=https' --tlsv1.2 -LsSf \
       https://github.com/probe-rs/probe-rs/releases/latest/download/probe-rs-tools-installer.sh | sh
     ```
     This installs `cargo-flash`, `cargo-embed`, and `probe-rs` tools.
   - **OpenOCD**:
     ```bash
     # Arch Linux
     sudo pacman -S openocd
     # Ubuntu/Debian
     sudo apt install openocd
     ```
   - **st-flash** from stlink:
     ```bash
     # Arch Linux
     sudo pacman -S stlink
     # Ubuntu/Debian
     sudo apt install stlink-tools
     ```

## Building

Build the project in release mode (optimized for embedded):

```bash
cargo build --release
```

The binary will be located at `target/thumbv7m-none-eabi/release/stm-rs`

## Converting to Binary Format

If you need a raw binary file (for some flashing tools):

```bash
cargo objcopy --release -- -O binary stm-rs.bin
```

## Flashing

### Using cargo-flash (Recommended - Easiest!)

Simply connect your ST-Link debugger and run:

```bash
# Flash using the chip specified in Embed.toml
cargo flash --release

# Or explicitly specify the chip
cargo flash --release --chip STM32F103T6
```

That's it! The configuration is already set up in `Embed.toml`.

**Output example:**
```
Finished `release` profile [optimized + debuginfo] target(s) in 0.05s
Flashing /home/lordofwizard/code/rust/stm-rs/target/thumbv7m-none-eabi/release/stm-rs
  Erasing ✔ 100% [####################]   1.00 KiB @  13.11 KiB/s (took 0s)
Programming ✔ 100% [####################]   1.00 KiB @  12.15 KiB/s (took 0s)
Finished in 0.16s
```

### Using OpenOCD

1. Connect your ST-Link debugger to the STM32 board
2. Flash with OpenOCD:
   ```bash
   openocd -f interface/stlink.cfg -f target/stm32f1x.cfg -c "program target/thumbv7m-none-eabi/release/stm-rs verify reset exit"
   ```

### Using st-flash

```bash
# First convert to binary
cargo objcopy --release -- -O binary stm-rs.bin

# Flash the binary
st-flash write stm-rs.bin 0x8000000
```

## Hardware Setup

The program is configured to use **PC13** as the LED pin, which is the built-in LED on most STM32F103 "Blue Pill" boards. If your board uses a different pin:

1. Modify `src/main.rs` 
2. Change `gpioc.pc13` to the appropriate GPIO pin
3. Adjust the GPIO port if needed (e.g., `gpioa`, `gpiob`, etc.)

## Troubleshooting

### Build Errors

If you encounter linker errors, ensure you have the correct target installed:
```bash
rustup target add thumbv7m-none-eabi
```

### Flashing Issues

- Ensure your ST-Link is properly connected
- Check that the board is powered
- Verify the SWDIO, SWCLK, GND, and 3.3V connections

### LED Not Blinking

- Verify the LED pin (PC13) matches your board's configuration
- Check if your board has an external LED or only uses a built-in one
- Try measuring the voltage on PC13 to confirm it's toggling

## License

This project is open source and available under the MIT License.

