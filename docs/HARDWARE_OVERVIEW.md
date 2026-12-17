# Descripción de hardware - GRBLHAL LPC176x

## Microcontrolador: NXP LPC1769

### Especificación del núcleo
- **CPU**: ARM Cortex-M3 (rev r0)
- **Arquitectura**: ARMv7-M
- **Frecuencia máxima**: 120 MHz (con PLL)
- **Flash**: 512 KB
- **SRAM**: 64 KB (32 KB AHB + 32 KB SRAM)
- **Tabla de vectores**: Desplazable hasta 1 MB

### Sistema de reloj
- **Cristal externo**: 12 MHz (por defecto Smoothieboard)
- **Salida PLL**: 480 MHz (sistema) / 96 MHz (periférico)
- **PLL USB**: 480 MHz para USB full-speed
- **Oscilador RTC**: 32.768 kHz (opcional)

### Consumo de energía
- Typical: ~150 mA a 120 MHz
- Modos de sueño disponibles (apagado profundo)
- Alimentación regulada a 3.3V requerida

## Mapa de memoria

```
0x0000_0000 - 0x0007_FFFF  : Boot ROM (no usable)
0x0008_0000 - 0x0008_7FFF  : Reserved
0x1000_0000 - 0x1000_7FFF  : SRAM (64 KB total)
0x1000_8000 - 0x1000_BFFF  : Reserved
0x1000_C000 - 0x1000_CFFF  : Peripheral SROM (no usable)
0x4000_0000 - 0x4000_FFFF  : Periféricos APB0 (Timer0-3, UART0-3, etc.)
0x4001_0000 - 0x4001_FFFF  : Periféricos APB1 (SSP0-2, ADC, DAC, etc.)
0x4002_0000 - 0x4002_FFFF  : Periféricos APB2 (GPIO, GPIOINT, IOCON, etc.)
0x4004_0000 - 0x4004_FFFF  : CAN1 y CAN2
0x4005_0000 - 0x4005_FFFF  : I2C1, I2C2
0x4008_0000 - 0x4008_FFFF  : FMC (Controlador de memoria flexible)
0x400C_0000 - 0x400C_FFFF  : No usado
0x5000_0000 - 0x5000_FFFF  : ENET (Ethernet), GPDMA, USB
```

## Puertos GPIO (LPC1769)

| Puerto | Pines | Uso típico |
|--------|-------|------------|
| **GPIO0** | 32 pines | Stepper step/direction, limits, probes |
| **GPIO1** | 32 pines | Generalmente reservado/I2C (P0.27, P0.28) |
| **GPIO2** | 32 pines | Stepper enables, spindle, coolant |
| **GPIO3** | 32 pines | Entradas auxiliares (probe, reset, feed hold, etc.) |
| **GPIO4** | 32 pines | Salidas auxiliares, UARTs |

### Notas críticas de pines
- **P0.27, P0.28**: Pines I2C dedicados SDA/SCL, sin pull-up/down
- **P0.29, P0.30**: Deben tener la misma dirección para operación USB
- **P0.0-P0.1**: USB D+/D- (USB hardware)

### Periféricos On-Board (Config típica)
- **UART0**: Console/debug (usualmente)
- **UART2**: Puerto serial principal (GRBL coms)
- **UART3**: Serial auxiliar
- **I2C0**: EEPROM/FRAM, keypad
- **SSP0**: Interfaz SPI SD card
- **SSP1**: Dispositivos SPI opcionales
- **PWM1**: Control de velocidad del spindle
- **TIMER0-3**: Timing del stepper, pulsos step

## Ejemplos de mapping de placa

### Bigtreetech SKR 1.3/1.4 Turbo
- Basado en: Form factor Re-ARM (LPC1768/1769)
- Drivers de stepper: A4988 o TMC2209
- SD card: On-board
- LCD: Opcional 12864
- Coolant/Flood/Mist: 2 outputs
- Probe: Pin de entrada auxili

### RAMPS 1.6 on Re-ARM
- Basado en: Mapeo de pines Arduino Mega
- Drivers de stepper: A4988
- SD card: On-board (SPI)
- Endstops: Todos los ejes + Z max
- Probe: Aux input 1
- UART: Serial principal

### Configuración Genérica
- Usa `generic_map.h`
- Pines step en mismo puerto (usualmente GPIO0)
- Pines direction en mismo puerto (usualmente GPIO0)
- Limits en mismo puerto (usualmente GPIO0)
- Flexible, requiere config específica de placa

## Depuración & Serial

### Configuración UART
- **UART2**: Puerto serial por defecto de GRBL
- **Baud rate**: 115200 (por defecto)
- **Pines**: P0.02 (TX), P0.03 (RX) - función alternada

### Interfaces de depuración
- **SWD**: Serial-Wire Debug (2 pines: SWDIO, SWCLK)
- **J-Link**: Compatible Segger
- **OpenOCD**: CMSIS-DAP, J-Link, ULINK

### USB CDC
- Habilitado mediante define `USB_SERIAL_CDC` en `my_machine.h`
- Aparece como COM virtual
- Usa UART0 o periférico USB dedicado

## Requisitos de alimentación

### Mínimo
- 3.3V DC en pin VCC
- Conexión a tierra
- Suministro estable (ripple < 50 mV)

### Recomendado
- Entrada 5V con LDO onboard a 3.3V
- o suministro directo a 3.3V
- Capacitores de desacoplamiento: 10 µF + 0.1 µF cerca de VCC

## Circuito de reset
- **NRST**: Reset activo bajo
- **10 kΩ pull-up** a VCC (intero o externo)
- **Botón externo** para reset manual
- **Reset por encendido** configurado por hardware

## Jumpers/ Opciones de configuración

| Jumper | Posición | Función |
|--------|----------|----------|
| XTAL_SEL | 12 MHz | Selección cristal externo |
| BOOT_MODE | 0 | Boot desde flash (normal) |
| BOOT_MODE | 1 | Boot desde SRAM/ISP (debug) |

## Rango de temperatura
- Operación: -40°C a +85°C (comercial)
- -40°C a +105°C (extendido)
- Temperatura de junction LPC1769: monitorear vía software si es necesario