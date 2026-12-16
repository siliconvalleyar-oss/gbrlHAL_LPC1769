# CNC Functionality - GRBLHAL LPC176x

## Overview

This project implements GRBL (G-code interpreter) for NXP LPC1769 microcontroller. GRBL is a popular open-source firmware that converts G-code commands to stepper motor movements and real-time CNC control.

## Supported G-Codes

### Motion Commands

| G-Code | Description |
|--------|-------------|
| `G0` | Rapid positioning |
| `G1` | Linear interpolation (cutting move) |
| `G2` | Circular interpolation clockwise |
| `G3` | Circular interpolation counter-clockwise |
| `G38.2` | Probe downward (touch-off) |
| `G38.3` | Probe downward with feed |
| `G38.4` | Probe upward |
| `G38.5` | Probe until signal then retreat |
| `G0/G2/G3` with P parameter | Set work coordinate offset |

### Program Flow

| G-Code | Description |
|--------|-------------|
| `M0` | Program stop (optional) |
| `M1` | Program stop (conditional) |
| `M2` | End of program |
| `M30` | Program end and rewind |
| `M0/M1` with P parameter | Dwell in milliseconds |

### Spindle & Coolant

| G-Code | Description |
|--------|-------------|
| `M3` | Spindle on clockwise |
| `M4` | Spindle on counter-clockwise |
| `M5` | Spindle off |
| `M8` | Coolant flood on |
| `M9` | Coolant flood off |
| `M10` | Mist on |
| `M11` | Mist off |

### Tool Management

| G-Code | Description |
|--------|-------------|
| `M6` | Tool change |
| `M61` | Tool radius offset (not fully implemented) |
| `G10` | Set coordinate system / tool length offset |
| `G28` | Return to home position |
| `G30` | Return to secondary home |
| `G54-G59.3` | Work coordinate systems |
| `G92` | Set coordinate system offset |
| `G53` | Move in machine coordinates |

### Non-Modal Actions

| G-Code | Description |
|--------|-------------|
| `G4` | Dwell (P = milliseconds, L = seconds) |
| `G17` | XY plane (default) |
| `G18` | XZ plane |
| `G19` | YZ plane |

## Probe/Touch-Off Functionality

### Probe Support

The firmware supports Z-axis probing for:
- Tool length setting
- Workpiece surface detection
- Toolsetter touch-off

### Probe Configuration (my_machine.h)

```c
#define PROBE_ENABLE            1   // Enable probe input
#define PROBE2_ENABLE           0   // Second probe (not used)

// Probe pin configuration
#define PROBE_PORT              port(4)   // GPIO1, pin 6
#define PROBE_PIN               6       // Aux input 1

// Probe mode
// IRQ_Mode_Falling: Trigger when pin goes low
// IRQ_Mode_Rising: Trigger when pin goes high  
// IRQ_Mode_Change: Trigger on either edge
```

### Probe Workflow

1. Position Z-axis above probe target
2. Send `G38.2 Z-5 F100` (probe down at F100 mm/min)
3. Probe triggers -> machine stops
4. Z-position at trigger = workpiece surface
5. Set tool length offset: `G10 L20 Z0` (or use `$` commands)

### Probe IRQ Modes (portmacros.h)

```c
// In driver.c gpio_int_enable():
// - IRQ_Mode_Falling: LPC_GPIOINT->IO0.ENF |= bit
// - IRQ_Mode_Rising:  LPC_GPIOINT->IO0.ENR |= bit  
// - IRQ_Mode_Change:  Both registers set
```

## Tool Change (M6)

### Tool Change Sequence

1. Current tool retracts
2. Spindle stops (if M5)
3. New tool positions (manual or automatic)
4. Spindle starts (M3/M4)
5. Tool length offset applied

### Tool Data Structure (tool_change.c)

```c
typedef struct {
    float offset.values[3];  // X, Y, Z offsets
    float diameter;         // Tool diameter
    uint8_t id;             // Tool number
    uint8_t status;         // In tool changers, etc.
} tool_data_t;
```

### Tool Change Configuration (my_machine.h)

```c
#define TOOL_CHANGE_ENABLE      1   // Enable M6 support
//#define TOOL_CHANGE_MODE      0   // 0=Manual, 1=Automatic (G59.3)
```

## Pick & Place Capability

### Yes, the LPC176x GRBLHAL supports pick and place operations!

### Required Components

1. **Z-Probe/Touch-off** (already supported)
   - Detect part position
   - Set correct Z-zero
   - Compensate for tool length

2. **Endstops/Limit Switches** (already supported)
   - X, Y, Z limit detection
   - Homing cycle (G28, G30)

3. **Auxiliary I/O for End-effector Control**
   - **Suction/Gripper**: Connect to AUX OUTPUT pins
   - **Solenoid valve**: For pneumatic gripper
   - **Sensor feedback**: Read from AUX INPUT pins

### Typical Pick & Place Workflow

```
1. Home machine (G28)
2. Move to pickup location (G0 X Y)
3. Lower Z-axis (G0 Z-5)
4. Activate suction (M8 or custom output)
5. Verify pickup (sensor feedback)
6. Move to deposit location (G0 X Y)
7. Lower Z-axis (G0 Z-2)
8. Deactivate suction (M9 or custom output)
9. Raise Z-axis (G0 Z5)
10. Repeat for next part
```

### Example G-Code Program

```gcode
; Pick and place example for 2-part operation
G28 X Y Z        ; Home all axes
G0 X10 Y10       ; Move to part 1 pickup location
G0 Z-5 F100      ; Lower to touch part
M8               ; Turn on suction (or custom output)
G4 P500          ; Dwell 0.5s to ensure grip
G0 X50 Y50       ; Move to part 1 deposit location
G0 Z-2 F100      ; Lower to place position
M9               ; Turn off suction
G0 Z5 F100       ; Raise axis
G28 X Y          ; Return to home (X/Y only)
; Repeat for part 2 at different coordinates
```

### Hardware Connections for Pick & Place

| Function | LPC1769 Pin | GRBLHAL Define |
|----------|-------------|----------------|
| Suction ON | AUXOUTPUT0 (P2.4) | AUXOUTPUT0_PORT/PIN |
| Suction OFF | N/A (default low) | - |
| Gripper sensor | AUXINPUT1 (P1.6) | PROBE_PORT/PIN (reused) |
| Part presence sensor | AUXINPUT0 (P0.9) | AUXINPUT0_PORT/PIN |
| Optional: Blow-off | AUXOUTPUT1 (P1.19) | AUXOUTPUT1_PORT/PIN |

### Customizing for Pick & Place

1. **Add output defines** to `my_machine.h`:
   ```c
   #define SUCTION_ON_PORT     port(2)
   #define SUCTION_ON_PIN      4
   #define GRIPPER_SENSOR_PORT port(1)
   #define GRIPPER_SENSOR_PIN 6
   ```

2. **Add G-code handlers** (or use existing M8/M9):
   - M8 = suction on (already supported as coolant flood)
   - M9 = suction off (already supported)
   - Or define custom outputs with different codes

3. **Add probe-based verification** in `probe.c`:
   - Read sensor state after grip
   - Report success/failure

4. **Add coordinate presets** for multiple part locations
   - Use G54-G59 work coordinate systems
   - Or add custom G-code macros

### Limitations (LPC1769)

- **No built-in palette changer** (tool changer M6 supported but simple)
- **No automatic vision/camera** integration (but GPIO inputs available)
- **Maximum 3-5 axes** (X, Y, Z, optionally A, B, C)
- **Stepper speeds**: Up to ~15 KHz step rate (limited by CPU)
- **No real-time OS** (cooperative multitasking with Grbl)
- **SD card**: Optional for program storage

### Advantages (LPC1769)

- **96-120 MHz Cortex-M3**: Faster than 8-bit Arduinos
- **512 KB flash**: Larger programs
- **64 KB SRAM**: Better buffer handling
- **Hardware USB**: For PC communication
- **I2C/SPI**: For sensors and expansion
- **GRBL mature firmware**: Proven G-code parsing
- **Low cost**: LPC1769 modules ~$10-15

## Comparison: LPC1769 vs Other GRBL Platforms

| Feature | LPC1769 (this project) | Arduino Uno (ATmega328) | STM32F103 |
|---------|----------------------|------------------------|-----------|
| CPU Speed | 120 MHz | 16 MHz | 72 MHz |
| Flash | 512 KB | 32 KB | 128 KB |
| SRAM | 64 KB | 2 KB | 20 KB |
| Max Axes | 3-5 | 3 (firmware limited) | 4-5 |
| USB | CDC device | Serial only | Full Speed USB |
| I2C | Yes (2 ports) | Software only | Yes (2 ports) |
| SPI | Yes (2 ports) | Software only | Yes (2+ ports) |
| PWM channels | 2 (PWM1) | 2 timers (4 channels) | 12+ channels |
| Price | ~$10-15 | ~$3 | ~$5-8 |

## Future Enhancements

- **Pallet management**: Store multiple part coordinate sets
- **Vision integration**: Camera input via GPIO or SPI
- **Complex tool changers**: Automatic tool selection
- **Coordinate transformation**: Rotate/mirror work area
- **Real-time plotter**: Draw images/graphics
- **3D printing**: Add extrusion control (not currently supported)
- **Laser mode**: Laser power control (PWM available)