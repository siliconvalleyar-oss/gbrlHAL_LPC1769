# API Reference - GRBLHAL LPC176x

## Configuration Definitions

### Board Selection (my_machine.h)

```c
// Select exactly one board!
//#define BOARD_BTT_SKR_13
//#define BOARD_BTT_SKR_14_TURBO
//#define BOARD_BTT_SKR_E3_TURBO
//#define BOARD_MKS_SBASE_13
//#define BOARD_MKS_SGEN_L
//#define BOARD_RAMPS_16
//#define BOARD_SMOOTHIEBOARD
//#define BOARD_MY_MACHINE  // Use custom_map.h
```

### Communication

```c
// USB CDC (virtual COM port)
#define USB_SERIAL_CDC           1  // Enable, comment to use UART only

// Baud rate (UART2 default)
#define SERIAL_PORT              0  // UART port number

// Bluetooth (if applicable)
#define BLUETOOTH_ENABLE         2  // Set to 2 for HC-05 module
```

### Stepper Motors

```c
// Step pulse mode
#define STEP_OUTMODE             GPIO_MAP   // or GPIO_BITBAND
#define STEP_PULSE_LATENCY       2.2f     // microseconds, default

// Direction mode
#define DIRECTION_OUTMODE        GPIO_BITBAND  // or GPIO_MAP

// Stepper enables
#define STEPPERS_ENABLE_PORT     port(0)    // GPIO0 pin 10
#define STEPPERS_ENABLE_PIN      10

// Axis count (max 5, reduces with ganged axes)
#define N_AXIS                   3  // X, Y, Z (or more with config)
```

### Limits & Homing

```c
// Limit switches
#define LIMIT_INMODE             GPIO_BITBAND
#define LIMIT_PN                 0      // GPIO0 port
#define LIMIT_PORT               port(LIMIT_PN)

// Individual limit pins
#define X_LIMIT_PIN              24
#define Y_LIMIT_PIN              26
#define Z_LIMIT_PIN              29

// Max limit pins (optional)
#define LIMIT_MAX_ENABLE         0      // Set to 1 to enable

// Limit inversion
#define LIMITS_INVERT_X          0
#define LIMITS_INVERT_Y          0
#define LIMITS_INVERT_Z          0
```

### Control Signals

```c
#define CONTROL_ENABLE         (CONTROL_HALT | CONTROL_FEED_HOLD | CONTROL_CYCLE_START)

// Individual control pins
#define RESET_PIN              0        // Aux input 2
#define FEED_HOLD_PIN          7        // Aux input 3
#define CYCLE_START_PIN        8        // Aux input 4
```

### Spindle & Coolant

```c
// Spindle PWM
#define DRIVER_SPINDLE_ENABLE  SPINDLE_PWM
#define SPINDLE_PWM_CHANNEL    PWM1_CH5   // P2.4 (MOSFET3)

// Spindle direction
#define DRIVER_SPINDLE_ENABLE  SPINDLE_DIR
#define SPINDLE_DIRECTION_PIN  P1.19      // Aux output 1

// Coolant flood
#define COOLANT_ENABLE         COOLANT_FLOOD
#define COOLANT_FLOOD_PORT     AUXOUTPUT3_PORT
#define COOLANT_FLOOD_PIN      AUXOUTPUT3_PIN

// Coolant mist
#define COOLANT_MIST_ENABLE    COOLANT_MIST
#define COOLANT_MIST_PORT      AUXOUTPUT4_PORT
#define COOLANT_MIST_PIN       AUXOUTPUT4_PIN
```

### Probes & Toolsetter

```c
#define PROBE_ENABLE            1
#define PROBE2_ENABLE           0
#define TOOLSETTER_ENABLE       1

// Probe pin
#define PROBE_PORT              port(4)   // GPIO1
#define PROBE_PIN               6
```

### EEPROM / FRAM

```c
#define EEPROM_ENABLE           0       // Disable by default
#define EEPROM_IS_FRAM          0       // Set to 1 for FRAM

// I2C EEPROM addresses
// #define EEPROM_ADDR           0x50    // 24LC16B etc.
```

### MPG (Manual Pulse Generator)

```c
#define MPG_ENABLE              0       // Disable by default
#define MPG_MODE                1       // 1=handshake, 2=CMD toggle
#define MPG_MODE_PIN            6       // Aux input 1
```

### Trinamic TMC Drivers

```c
#define TRINAMIC_ENABLE         0       // Disable by default
#define TRINAMIC_R_SENSE        110     // R sense in milliohms
#define TRINAMIC_R_REF          12      // For TMC2240

// Supported drivers:
// 2209, 2660, 5160
// Mixed drivers: TRINAMIC_MIXED_DRIVERS 1
```

### SD Card

```c
#define SDCARD_ENABLE           0       // Disable by default
#define SDCARD_ENABLE_2         2       // Enable + YModem upload

// SD SPI interface
#define SD_SPI_PORT             0       // SSP0
#define SD_CS_PN                0       // GPIO0 pin
#define SD_CS_PIN               16
```

### Auxiliary I/O

#### Aux Inputs (Probe, Reset, E-Stop, etc.)

```c
#define AUXINPUT0_PORT          port(0)   // GPIO0, pin 9
#define AUXINPUT0_PIN           9

#define AUXINPUT1_PORT          port(4)   // GPIO1, pin 6  (Probe)
#define AUXINPUT1_PIN           6

#define AUXINPUT2_PORT          port(0)   // GPIO0, pin 6  (Reset/E-Stop)
#define AUXINPUT2_PIN           6

#define AUXINPUT3_PORT          port(0)   // GPIO0, pin 7  (Feed hold)
#define AUXINPUT3_PIN           7

#define AUXINPUT4_PORT          port(0)   // GPIO0, pin 8  (Cycle start)
#define AUXINPUT4_PIN           8

#define AUXINPUT5_PORT          port(0)   // Available
#define AUXINPUT5_PIN           ? 

#define AUXINPUT6_PORT          port(0)   // Available
#define AUXINPUT6_PIN           ?

#define AUXINPUT7_PORT          port(7)   // Available
#define AUXINPUT7_PIN           ?
```

#### Aux Outputs (Spindle enable, Coolant, etc.)

```c
#define AUXOUTPUT0_PORT         port(2)   // GPIO2, pin 4  (Spindle PWM)
#define AUXOUTPUT0_PIN          4

#define AUXOUTPUT1_PORT         port(1)   // GPIO1, pin 19 (Spindle dir)
#define AUXOUTPUT1_PIN          19

#define AUXOUTPUT2_PORT         port(1)   // GPIO1, pin 18 (Spindle enable)
#define AUXOUTPUT2_PIN          18

#define AUXOUTPUT3_PORT         port(2)   // GPIO2, pin 4  (Coolant flood) - NOTE: conflict possible
#define AUXOUTPUT3_PIN          4

#define AUXOUTPUT4_PORT         port(2)   // GPIO2, pin 6  (Coolant mist)
#define AUXOUTPUT4_PIN          6

#define AUXOUTPUT5_PORT         port(2)   // Available
#define AUXOUTPUT5_PIN          ?

#define AUXOUTPUT6_PORT         port(2)   // Available
#define AUXOUTPUT6_PIN          ?

#define AUXOUTPUT7_PORT         port(7)   // Available
#define AUXOUTPUT7_PIN          ?
```

### GPIO Definitions (portmacros.h)

```c
// Digital input
#define DIGITAL_IN(gpio, bit) (!!(gpio->PIN & bit))

// Digital output
#define DIGITAL_OUT(gpio, bit, on) { if(on) gpio->SET = bit; else gpio->CLR = bit; }

// GPIO port macro
#define port(p)          portI(p)
#define portI(p)         LPC_GPIO ## p

// GPIO bit manipulation
#define P0Int (1<<0)
#define P2Int (1<<2)

// GPIO IRQ handler
#define GPIO_IRQHandler EINT3_IRQHandler
```

### System Configuration

```c
// Clock system
#define SystemCoreClock        120000000UL  // 120 MHz default
// Derived from: 12 MHz crystal * PLL40 = 480 MHz / 4 = 120 MHz

// Memory regions (linker script)
#define MFlash512              512 KB flash
#define RamLoc32               32 KB SRAM
#define RamAHB32               32 KB AHB SRAM

// Post-build
#define FLASH_SIZE_REGION      MFlash512
#define RAM_SIZE_REGION        RamLoc32 + RamAHB32
```

### Linker Memory Regions

```
MEMORY
{
  MFlash512 (Xrw) : ORIGIN = 0x00000000, LENGTH = 512*1024
  RamLoc32 (RW) : ORIGIN = 0x10000000, LENGTH = 32*1024
  RamAHB32 (RW) : ORIGIN = 0x20000000, LENGTH = 32*1024
}
```

### Error Codes (driver.c)

Common return values from `driver_init()`:
- `true` = initialization successful
- `false` = initialization failed (check config)

### Key Functions

```c
void ioports_init(pin_group_pins_t *aux_inputs, pin_group_pins_t *aux_outputs);
void gpio_int_enable(const input_signal_t *input, pin_irq_mode_t irq_mode);
bool driver_init(void);
uint32_t getElapsedTicks(void);  // Returns systick counter
```

### CMSIS Functions (from LPCOpen)

```c
void Chip_SystemInit(void);          // Call before main()
void SystemCoreClockUpdate(void);    // Update core clock var
void Chip_GPIO_Init(LPC_GPIO_T *gpio);
void Chip_IOCON_Init(LPC_IOCON_T *iocon);
void Chip_TIMER_Init(LPC_TIMER_T *timer);
void Chip_USB_Init(void);            // USB peripheral init
void Chip_SetupXtalClocking(void);   // Configure 12 MHz crystal
void Chip_SetupIrcClocking(void);    // Configure internal RC oscillator
```

### Pin Function Select (IOCON)

```c
#define IOCON_MODE_INACT        0x00   // Inactive (no pull/reset)
#define IOCON_MODE_PULLUP       0x20   // Pull-up enabled
#define IOCON_MODE_PULLDOWN     0x10   // Pull-down enabled
#define IOCON_FUNC0             0x00   // Function 0
#define IOCON_FUNC1             0x01   // Function 1
#define IOCON_FUNC2             0x02   // Function 2
#define IOCON_FUNC3             0x03   // Function 3
#define IOCON_FUNC4             0x04   // Function 4
#define IOCON_FUNC5             0x05   // Function 5
#define IOCON_FUNC6             0x06   // Function 6
#define IOCON_FUNC7             0x07   // Function 7
```

### Common Defines Pattern

```c
// Typical Smoothieboard/LPC1769 config
#define USB_SERIAL_CDC           1
#define SDCARD_ENABLE            1
#define EEPROM_ENABLE            0
#define TRINAMIC_ENABLE          0
#define PROBE_ENABLE             1
#define MPG_ENABLE               0
#define LIMIT_MAX_ENABLE         0
#define COOLANT_ENABLE           3     // Flood + Mist
#define SPINDLE_ENABLE           SPINDLE_PWM
#define STEP_OUTMODE             GPIO_BITBAND
#define DIRECTION_OUTMODE        GPIO_BITBAND
#define LIMIT_INMODE             GPIO_BITBAND
```

### Build Configuration Flags (from makefile)

```makefile
# From Debug/makefile
CFLAGS += -DDEBUG
CFLAGS += -DNO_BOARD_LIB
CFLAGS += -DCORE_M3
CFLAGS += -D__LPC17XX__
CFLAGS += -D__CODE_RED
CFLAGS += -D__NEWLIB__
CFLAGS += -D__USE_LPCOPEN
```

### Memory Usage Reference

```
Configuration       Flash (text+data)   RAM (data+bss)
Minimal (3 axes)    ~200 KB             ~10 KB
Default (3 axes)    ~278 KB             ~15.5 KB
Full features       ~350 KB             ~25 KB
With Trinamic       ~380 KB             ~20 KB
With SD card        +~20 KB             +~5 KB
With LCD            +~30 KB             +~8 KB
```

## Quick Configuration Checklist

```
[ ] Select board in my_machine.h
[ ] Set USB_SERIAL_CDC (1=enable, 0=UART only)
[ ] Enable SD card if present (SDCARD_ENABLE 1 or 2)
[ ] Configure stepper drivers (A4988, TMC2209, etc.)
[ ] Set limit switch pins and modes
[ ] Configure spindle/laser if needed
[ ] Enable probe if used
[ ] Set coolant outputs if needed
[ ] Rebuild: make clean && make -j4 all
[ ] Generate .bin: objcopy -O binary
[ ] Flash via preferred method
```