# Quick Start - GRBLHAL LPC176x

## Prerequisites

- NXP LPC1769 board (e.g., Bigtreetech SKR 1.3/1.4, Re-ARM, generic)
- Segger J-Link or OpenOCD debugger
- SD card (for bootloader method)
- ARM GNU Toolchain (already configured)

## Building the Firmware

```bash
# From the project root
cd Debug
make -j4 all
```

This generates `GRBL Driver LPC176x.axf` (ELF with debug info).

## Generating .bin for Flashing

```bash
arm-none-eabi-objcopy -O binary \
  "GRBL Driver LPC176x.axf" \
  "GRBL Driver LPC176x.bin"
```

## Flashing Methods

### Method 1: SD Card Bootloader (Smoothieboard DFU)
1. Copy `GRBL Driver LPC176x.bin` to SD card as `firmware.bin`
2. Insert SD card into board
3. Power cycle - board will auto-program

### Method 2: J-Link / Segger
```bash
LinkServer flash LPC1769 "GRBL Driver LPC176x.axf"
```

### Method 3: OpenOCD
```bash
openocd -f interface/cmsis-dap.cfg -f target/lpc17xx.cfg \
  -c "program GRBL Driver LPC176x.axf verify reset exit"
```

## Configuration

Edit `src/my_machine.h` to select your board:
- `#define BOARD_BTT_SKR_13` - Bigtreetech SKR 1.3
- `#define BOARD_BTT_SKR_14_TURBO` - Bigtreetech SKR 1.4 Turbo
- `#define BOARD_RAMPS_16` - RAMPS 1.6 on Re-ARM
- `#define BOARD_MY_MACHINE` - Custom pin mapping

Default configuration uses `generic_map.h` with:
- 3 axes (X, Y, Z)
- GPIO-based step/direction
- UART communication
- SD card support (optional)
- Endstop inputs

## System Clock

The firmware targets 120 MHz system clock:
- External 12 MHz crystal
- PLL multiplies to 480 MHz
- Peripheral clocks derived from PLL
- See `src/sysctl_17xx_40xx.c` for clock configuration