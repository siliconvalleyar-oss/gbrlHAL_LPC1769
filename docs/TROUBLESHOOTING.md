# Troubleshooting - GRBLHAL LPC176x

## Common Build Issues

### 1. `libcr_newlib_nohost.a` Symlink Error
**Symptom**: Linker error about VFP register arguments mismatch
**Error**: `uses VFP register arguments, GRBL Driver LPC176x.axf does not`
**Cause**: Using softfp/v8-m library for Cortex-M3 without FPU
**Fix**:
```bash
cd src/lpc_chip_175x_6x/libs/
rm libcr_newlib_nohost.a
ln -s /opt/mcuxpressoide-*/tools/arm-none-eabi/lib/thumb/v7-m/nofp/libcr_newlib_nohost.a \
      libcr_newlib_nohost.a
```

### 2. `chip.h` Shadowing Warning
**Symptom**: Compiler warns about shadowing, or hardware registers undefined
**Error**: `LPC_GPIOINT undeclared` or similar
**Cause**: `src/chip.h` exists and hides `src/lpc_chip_175x_6x/inc/chip.h`
**Fix**:
```bash
# Check which is real
ls -la src/chip.h
ls -la src/lpc_chip_175x_6x/inc/chip.h

# If LPCOpen real exists, remove the stub
rm src/chip.h

# If LPCOpen is incomplete, keep src/chip.h with minimal definitions
```

### 3. objcopy Generates Huge .bin
**Symptom**: `.bin` file is 2.4 MB instead of ~278 KB
**Cause**: `.axf` includes .debug_section from `-g3 -gdwarf-4`
**Fix**:
```bash
# Always regenerate .bin this way
arm-none-eabi-objcopy -O binary \
  "GRBL Driver LPC176x.axf" \
  "GRBL Driver LPC176x.bin"

# Verify size
ls -la "GRBL Driver LPC176x.bin"
# Should be ~278 KB (284472 bytes)
```

### 4. Flash Fits But Verify Fails
**Symptom**: Programming succeeds but machine doesn't run
**Cause**: Wrong memory offset or bootloader conflict
**Check**:
- LPC1769 has 512 KB flash at address 0x0000_0000
- Bootloader at 0x7C00 (28 KB) if using Smoothie DFU
- Application starts at 0x0000_0000 or 0x7C00+ depending on config
- Verify `MFlash512` region in map file

### 5. Stepper Motors Not Turning
**Symptom**: No movement, LEDs maybe work
**Checks**:
- `#define STEPPER_TIM 1` - Timer1 used (LPC1769 Timer 1)
- `#define PULSE_TIM 0` - Timer0 used for pulse generation
- `STEP_PULSE_LATENCY` - Calibrated for ~10 µs (default 2.2)
- `SYSTEM_CORE_CLOCK` - Should be ~120 MHz
- GPIO port/pin assignments in `my_machine.h`

### 6. Endstops Not Triggering
**Symptom**: Limits reported as always triggered or never triggered
**Checks**:
- `LIMIT_INMODE` - GPIO_BITBAND or GPIO_SHIFT
- `LIMIT_PORT` - Which GPIO port (usually GPIO0)
- `X_LIMIT_PIN`, `Y_LIMIT_PIN`, `Z_LIMIT_PIN` - Pin numbers
- Pull-up/pull-down configuration
- Invert settings in `Configuration.h` (GRBL side)

### 7. SD Card Not Detected
**Symptom**: `SDCARD_ENABLE` on but no card init
**Checks**:
- `SD_SPI_PORT` - Usually SSP0 (GPIO0)
- `SD_CS_PN` - Chip select pin number
- SPI mode and clock speed
- Card voltage (3.3V only for LPC1769)
- `diskio.c` error codes

### 8. USB Not Enumerating
**Symptom**: No COM port appears, or GRBL won't connect
**Checks**:
- `USB_SERIAL_CDC` define enabled
- USB clock enabled in `Chip_USB_Init()`
- P0.27/P0.28 I2C pins must not conflict
- USB VID/PID configuration
- `libusbd_175x_6x_lib.a` linked correctly

### 9. HardFault on Startup
**Symptom**: Board resets immediately or enters infinite loop
**Checks**:
- Vector table at address 0x0000_0000
- Stack pointer initialized from `_vStackTop`
- Reset handler `ResetISR` at address 0x0000_0004
- Memory protection unit (MPU) settings
- HardFault handler in `cr_startup_lpc175x_6x.c`

### 10. Grbl Commands Not Responding
**Symptom**: `$$` shows defaults, but `$G` doesn't work
**Checks**:
- Baud rate matches between Grbl and terminal
- UART pins correct (P0.02/TX, P0.03/RX)
- No other device on USB/Serial
- `RESET_PIN` configured correctly
- `CYCLE_START_PIN`, `FEED_HOLD_PIN` not conflicting

## Diagnostic Commands

### Check Build Artifacts
```bash
ls -la "GRBL Driver LPC176x.axf"
ls -la "GRBL Driver LPC176x.bin"
arm-none-eabi-size "GRBL Driver LPC176x.axf"
```

### Check Memory Usage
```bash
grep -A 20 "Memory region" "GRBL Driver LPC176x.map"
```

### Verify .bin Integrity
```bash
# First 16 bytes should be valid code
xxd -l 16 "GRBL Driver LPC176x.bin"

# Should not start with 0x00 or 0xFF patterns
# Should have recognizable THUMB instructions
```

### Debug Reset
```bash
# J-Link command file (jlink_script.jlink)
r
load
g

# OpenOCD reset
reset init
resume
```

## When to Rebuild

Rebuild if:
- Changing board definition (`my_machine.h`)
- Adding/removing axis drivers
- Changing spindle/laser configuration
- Adding new peripherals (probe, thermistor, etc.)
- Fixing stepper timing issues
- Adding/removing features (SD, LCD, Ethernet, etc.)

**Never modify `.axf` or `.bin` directly - always rebuild from source.**