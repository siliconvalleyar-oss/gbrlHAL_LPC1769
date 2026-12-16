# Hardware Overview - GRBLHAL LPC176x

## Microcontroller: NXP LPC1769

### Core Specification
- **CPU**: ARM Cortex-M3 (rev r0)
- **Architecture**: ARMv7-M
- **Max Frequency**: 120 MHz (with PLL)
- **Flash**: 512 KB
- **SRAM**: 64 KB (32 KB AHB + 32 KB SRAM)
- **Vector Table**: Offsetable up to 1 MB

### Clock System
- **External Crystal**: 12 MHz (Smoothieboard default)
- **PLL Output**: 480 MHz (system) / 96 MHz (peripheral)
- **USB PLL**: 480 MHz for USB full-speed
- **RTC Oscillator**: 32.768 kHz (optional)

### Power Consumption
- Typical: ~150 mA at 120 MHz
- Sleep modes available (deep power-down)
- Regulated 3.3V supply required

## Memory Map

```
0x0000_0000 - 0x0007_FFFF  : Boot ROM (not usable)
0x0008_0000 - 0x0008_7FFF  : Reserved
0x1000_0000 - 0x1000_7FFF  : SRAM (64 KB total)
0x1000_8000 - 0x1000_BFFF  : Reserved
0x1000_C000 - 0x1000_CFFF  : Peripheral SROM (not usable)
0x4000_0000 - 0x4000_FFFF  : APB0 Peripherals (Timer0-3, UART0-3, etc.)
0x4001_0000 - 0x4001_FFFF  : APB1 Peripherals (SSP0-2, ADC, DAC, etc.)
0x4002_0000 - 0x4002_FFFF  : APB2 Peripherals (GPIO, GPIOINT, IOCON, etc.)
0x4004_0000 - 0x4004_FFFF  : CAN1 and CAN2
0x4005_0000 - 0x4005_FFFF  : I2C1, I2C2
0x4008_0000 - 0x4008_FFFF  : FMC (Flexible Memory Controller)
0x400C_0000 - 0x400C_FFFF  : Not used
0x5000_0000 - 0x5000_FFFF  : ENET (Ethernet), GPDMA, USB
```

## GPIO Ports (LPC1769)

| Port | Pins | Typical Use |
|------|------|-------------|
| **GPIO0** | 32 pins | Stepper step/direction, limits, probes |
| **GPIO1** | 32 pins | Usually reserved/I2C (P0.27, P0.28) |
| **GPIO2** | 32 pins | Stepper enables, spindle, coolant |
| **GPIO3** | 32 pins | Aux inputs (probe, reset, feed hold, etc.) |
| **GPIO4** | 32 pins | Aux outputs, UARTs |

### Critical Pin Notes
- **P0.27, P0.28**: Dedicated I2C SDA/SCL, no pull-up/down
- **P0.29, P0.30**: Must have same direction for USB operation
- **P0.0-P0.1**: USB D+/D- (hardware USB)

### On-Board Peripherals ( Typical Config )
- **UART0**: Console/debug (usually)
- **UART2**: Primary serial port (GRBL coms)
- **UART3**: Auxiliary serial
- **I2C0**: EEPROM/FRAM, keypad
- **SSP0**: SD card SPI interface
- **SSP1**: Optional SPI devices
- **PWM1**: Spindle speed control
- **TIMER0-3**: Stepper timing, step pulses

## Board Mapping Examples

### Bigtreetech SKR 1.3/1.4 Turbo
- Based on: Re-ARM form factor (LPC1768/1769)
- Stepper drivers: A4988 or TMC2209
- SD card: On-board
- LCD: Optional 12864
- Coolant/Flood/Mist: 2 outputs
- Probe: Aux input pin

### RAMPS 1.6 on Re-ARM
- Based on: Arduino Mega pin mapping
- Stepper drivers: A4988
- SD card: On-board (SPI)
- Endstops: All axes + Z max
- Probe: Aux input 1
- UART: Primary serial

### Generic Configuration
- Uses `generic_map.h`
- Step pins on same port (usually GPIO0)
- Direction pins on same port (usually GPIO0)
- Limits on same port (usually GPIO0)
- Flexible, requires board-specific config

## Debug & Serial

### UART Configuration
- **UART2**: Default GRBL serial port
- **Baud rate**: 115200 (default)
- **Pins**: P0.02 (TX), P0.03 (RX) - alternate function

### Debug Interfaces
- **SWD**: Serial-Wire Debug (2 pins: SWDIO, SWCLK)
- **J-Link**: Segger compatible
- **OpenOCD**: CMSIS-DAP, J-Link, ULINK

### USB CDC
- Enabled via `USB_SERIAL_CDC` define in `my_machine.h`
- Appears as virtual COM port
- Uses UART0 or dedicated USB peripheral

## Power Supply Requirements

### Minimum
- 3.3V DC on VCC pin
- Ground connection
- Stable supply (ripple < 50 mV)

### Recommended
- 5V input with on-board LDO to 3.3V
- or direct 3.3V supply
- Decoupling caps: 10 µF + 0.1 µF near VCC

## Reset Circuit
- **NRST**: Active-low reset
- **10 kΩ pull-up** to VCC (internal or external)
- **External pushbutton** for manual reset
- **Power-on reset** configured via hardware

## Jumper/Configuration Options

| Jumper | Position | Function |
|--------|----------|----------|
| XTAL_SEL | 12 MHz | External crystal selection |
| BOOT_MODE | 0 | Boot from flash (normal) |
| BOOT_MODE | 1 | Boot from SRAM/ISP (debug) |

## Temperature Range
- Operating: -40°C to +85°C (commercial)
- -40°C to +105°C (extended)
- LPC1769 junction temp: monitor via software if needed