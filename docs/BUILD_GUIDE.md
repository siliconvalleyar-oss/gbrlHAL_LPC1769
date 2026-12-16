# Build Guide - GRBLHAL LPC176x

## Project Structure

```
LPC176x/
├── Debug/           <- Build output directory
├── src/            <- Source files
│   ├── main.c      <- Entry point
│   ├── driver.c    <- Hardware driver
│   ├── grbl/       <- GRBL core
│   ├── lpc_chip_175x_6x/  <- NXP LPCOpen library
│   └── boards/     <- Board pin mappings
├── linkscripts/    <- Linker script templates
└── Debug/makefile  <- Eclipse CDT generated makefile
```

## Build Commands

### Clean Build
```bash
make clean
make -j4 all
```

### Verbose Output
Add `V=1` to see compiler commands:
```bash
make V=1 all
```

### Incremental Build
```bash
make all
```

## Build Artifacts

| File | Description |
|------|-------------|
| `GRBL Driver LPC176x.axf` | ELF binary with debug info (~2.4 MB) |
| `GRBL Driver LPC176x.map` | Memory map file |
| `GRBL Driver LPC176x.bin` | Binary for flashing (~278 KB) |

## Compiler Flags

The Makefile uses:
- `-mcpu=cortex-m3` - Cortex-M3 core
- `-mthumb` - Thumb-2 instruction set
- `-DCORE_M3` - Core macro
- `-D__LPC17XX__` - LPC17xx part
- `-D__CODE_RED` - Code Red memory model
- `-D__NEWLIB__` - Newlib C library
- `-D__USE_LPCOPEN` - LPCOpen library usage
- `-gdwarf-4` - Debug info level 4

## Linker Script

Default linker script: `GRBL_Driver_LPC176x_Debug.ld`

Memory regions:
- `MFlash512` - 512 KB flash (44% used at default config)
- `RamLoc32` - 32 KB SRAM (47% used)
- `RamAHB32` - 32 KB AHB SRAM (0% used)

## Troubleshooting Build Issues

### Missing `libcr_newlib_nohost.a`
```bash
# Fix: recreate symlink
cd src/lpc_chip_175x_6x/libs/
rm libcr_newlib_nohost.a
ln -s /usr/local/mcuxpressoide-*/tools/arm-none-eabi/lib/thumb/v7-m/nofp/libcr_newlib_nohost.a \
      libcr_newlib_nohost.a
```

### `chip.h` Conflict
```bash
# If real chip.h exists in LPCOpen, remove the stub
rm src/chip.h
# Or keep it if LPCOpen headers are incomplete
```

### Unknown Type Errors
Ensure all LPCOpen headers are present:
```bash
ls src/lpc_chip_175x_6x/inc/*.h
```

## Post-Build Steps (Manual)

1. Generate .bin: `arm-none-eabi-objcopy -O binary axf bin`
2. Verify .bin size: should be ~278 KB (not 2.4 MB with debug)
3. Check hex dump: `xxd -l 16 firmware.bin`