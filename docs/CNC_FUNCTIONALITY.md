# Funcionalidad CNC - GRBLHAL LPC176x

## Visión general

Este proyecto implementa GRBL (interprete de G-code) para el microcontrolador NXP LPC1769. GRBL es un firmware de código abierto popular que convierte los comandos G-code a movimientos de motores paso a paso y control CNC en tiempo real.

## G-Codes admitidos

### Comandos de movimiento

| G-Code | Descripción |
|--------|-------------|
| `G0` | Posicionamiento rápido |
| `G1` | Interpolación lineal ( movimiento de corte) |
| `G2` | Interpolación circular en sentido horario |
| `G3` | Interpolación circular en sentido antihorario |
| `G38.2` | Sondeado hacia abajo (touch-off) |
| `G38.3` | Sondeado hacia abajo con alimentación |
| `G38.4` | Sondeado hacia arriba |
| `G38.5` | Sondeo hasta señal y luego retroceso |
| `G0/G2/G3` con parámetro P | Establecer offset de coordenada de trabajo |

### Flujo de programa

| G-Code | Descripción |
|--------|-------------|
| `M0` | Parada del programa (opcional) |
| `M1` | Parada del programa (condicional) |
| `M2` | Fin del programa |
| `M30` | Fin del programa y rewind |
| `M0/M1` con parámetro P | Retardo en milisegundos |

### Spindle & Coolant

| G-Code | Descripción |
|--------|-------------|
| `M3` | Spindle en sentido horario |
| `M4` | Spindle en sentido antihorario |
| `M5` | Spindle apagado |
| `M8` | Fluido de refrigeración encendido |
| `M9` | Fluido de refrigeración apagado |
| `M10` | Mist encendida |
| `M11` | Mist apagada |

### Gestión de herramientas

| G-Code | Descripción |
|--------|-------------|
| `M6` | Cambio de herramienta |
| `M61` | Offset de radio de herramienta (no totalmente implementado) |
| `G10` | Establecer sistema de coordenadas / offset de longitud de herramienta |
| `G28` | Retornar a posición home |
| `G30` | Retornar a home secundaria |
| `G54-G59.3` | Sistemas de coordenadas de trabajo |
| `G92` | Establecer offset de sistema de coordenadas |
| `G53` | Mover en coordenadas de máquina |

### Acciones no modales

| G-Code | Descripción |
|--------|-------------|
| `G4` | Retardo (P = milisegundos, L = segundos) |
| `G17` | Plano XY (por defecto) |
| `G18` | Plano XZ |
| `G19` | Plano YZ |

## Funcionalidad de sonda/touch-off

### Soporte de sonda

El firmware soporta el sondaje del eje Z para:
- Establecer longitud de herramienta
- Detección de superficie de pieza
- Touch-off de toolsetter

### Configuración de sonda (my_machine.h)

```c
#define PROBE_ENABLE            1   // Enable probe input
#define PROBE2_ENABLE           0   // Second probe (not used)

// Configuración de pin de sonda
#define PROBE_PORT              port(4)   // GPIO1, pin 6
#define PROBE_PIN               6       // Aux input 1

// Modo de sonda
// IRQ_Mode_Falling: Trigger cuándo el pin baja
// IRQ_Mode_Rising: Trigger cuándo el pin sube  
// IRQ_Mode_Change: Trigger en cualquier borde
```

### Flujo de trabajo de sonda

1. Posicionar Z-axis sobre objetivo de sonda
2. Enviar `G38.2 Z-5 F100` (sondear hacia abajo a F100 mm/min)
3. Sonda triggers -> máquina se detiene
4. Z-position en trigger = superficie de pieza
5. Establecer offset de longitud de herramienta: `G10 L20 Z0` (o usar comandos `$`)

### Modos IRQ de sonda (portmacros.h)

```c
// En driver.c gpio_int_enable():
// - IRQ_Mode_Falling: LPC_GPIOINT->IO0.ENF |= bit
// - IRQ_Mode_Rising:  LPC_GPIOINT->IO0.ENR |= bit  
// - IRQ_Mode_Change:  Both registers set
```

## Cambio de herramienta (M6)

### Secuencia de cambio de herramienta

1. Herramienta actual se retrae
2. Spindle se detiene (si M5)
3. Nueva herramienta se posiciona (manual o automática)
4. Spindle comienza (M3/M4)
5. Offset de longitud de herramienta aplicado

### Estructura de datos de herramienta (tool_change.c)

```c
typedef struct {
    float offset.values[3];  // X, Y, Z offsets
    float diameter;         // Diámetro de la herramienta
    uint8_t id;             // Número de herramienta
    uint8_t status;         // En cambiadores de herramienta, etc.
} tool_data_t;
```

### Configuración de cambio de herramienta (my_machine.h)

```c
#define TOOL_CHANGE_ENABLE      1   // Enable M6 support
//#define TOOL_CHANGE_MODE      0   // 0=Manual, 1=Automático (G59.3)
```

## Capacidad de pick & place

### Sí, el GRBLHAL LPC176x soporta operaciones de pick & place!

### Componentes requeridos

1. **Z-Sonde/touch-off** (ya implementado)
   - Detectar posición de pieza
   - Establecer Z-zero correcto
   - Compensar longitud de herramienta

2. **Endstops/Limit switches** (ya implementado)
   - Detección de límites X, Y, Z
   - Ciclo de homing (G28, G30)

3. **I/O auxiliares para control de end-effector**
   - **Succión/Gripper**: Conectar a pines AUX OUTPUT
   - **Válvula solenoide**: Para gripper neumático
   - **Sensor retroalimentación**: Leer de pines AUX INPUT

### Flujo de trabajo típico pick & place

```
1. Homing machine (G28)
2. Mover a ubicación pickup (G0 X Y)
3. Bajar Z-axis (G0 Z-5)
4. Activar succión (M8 o salida personalizada)
5. Verificar pickup (sensor retroalimentación)
6. Mover a ubicación deposit (G0 X Y)
7. Bajar Z-axis (G0 Z-2)
8. Desactivar succión (M9 o salida personalizada)
9. Levantar Z-axis (G0 Z5)
10. Repetir para siguiente parte
```

### Ejemplo de programa G-code

```gcode
; Pick and place example for 2-part operation
G28 X Y Z        ; Homing all axes
G0 X10 Y10       ; Mover a ubicación pickup de parte 1
G0 Z-5 F100      ; Lower to touch part
M8               ; Turn on suction (or custom output)
G4 P500          ; Dwell 0.5s to ensure grip
G0 X50 Y50       ; Mover a ubicación deposit de parte 1
G0 Z-2 F100      ; Lower to place position
M9               ; Turn off suction
G0 Z5 F100       ; Raise axis
G28 X Y          ; Return to home (X/Y only)
; Repeat for part 2 at different coordinates
```

### Conexiones hardware para pick & place

| Función | Pin LPC1769 | GRBLHAL Define |
|---------|-------------|----------------|
| Suction ON | P2.4 (AUX0) | AUXOUTPUT0_PORT/PIN |
| Suction OFF | N/A (default low) | - |
| Gripper sensor | P1.6 (AUX1) | PROBE_PORT/PIN (reutilizado) |
| Sensor pieza | P0.9 (AUX0) | AUXINPUT0_PORT/PIN |
| Optional: Blow-off | P1.19 (AUX1) | AUXOUTPUT1_PORT/PIN |

### Personalización para pick & place

1. **Añade defines de salida** en `my_machine.h`:
   ```c
   #define SUCTION_ON_PORT     port(2)
   #define SUCTION_ON_PIN      4
   #define GRIPPER_SENSOR_PORT port(1)
   #define GRIPPER_SENSOR_PIN 6
   ```

2. **Añade handlers de G-code** (o usa los existentes M8/M9):
   - M8 = suction on (ya soportado como coolant flood)
   - M9 = suction off (ya soportado)
   - O define salidas personalizadas con distintos códigos

3. **Añade verificación basada en probe** en `probe.c`:
   - Leer estado sensor después grip
   - Reportar éxito/fallo

4. **Añade preset de coordenadas** para múltiples ubicaciones de parte
   - Usar sistemas de coordenadas G54-G59
   - O añade macros G-code personalizadas

### Limitaciones (LPC1769)

- **No changers de paleta integrado** (cambio de herramienta M6 soportado pero simple)
- **No integración automática de visión/cámara** (aunque GPIO disponibles)
- **Máximo 3-5 ejes** (X, Y, Z, opcional A, B, C)
- **Velocidades de stepper**: Hasta ~15 KHz step rate (limitado por CPU)
- **No OS en tiempo real** (multitarea cooperativa con Grbl)
- **SD card**: Optional para almacenamiento de programas

### Ventajas (LPC1769)

- **96-120 MHz Cortex-M3**: Mucho más rápido que Arduinos 8-bit
- **512 KB flash**: Programas más grandes
- **64 KB SRAM**: Mejor manejo de buffers
- **Hardware USB**: Para comunicación PC
- **I2C/SPI**: Para sensores y expansión
- **GRBL firmware maduro**: Parsing de G-code probado
- **Precio bajo**: Módulos LPC1769 ~$10-15

## Comparación: LPC1769 vs Otras plataformas GRBL

| Característica | LPC1769 (este proyecto) | Arduino Uno (ATmega328) | STM32F103 |
|---------|----------------------|------------------------|-----------|
| CPU Speed | 120 MHz | 16 MHz | 72 MHz |
| Flash | 512 KB | 32 KB | 128 KB |
| SRAM | 64 KB | 2 KB | 20 KB |
| Max Axes | 3-5 | 3 (limitado por firmware) | 4-5 |
| USB | CDC device | Serial only | Full Speed USB |
| I2C | Yes (2 ports) | Software only | Yes (2 ports) |
| SPI | Yes (2 ports) | Software only | Yes (2+ ports) |
| PWM channels | 2 (PWM1) | 2 timers (4 channels) | 12+ channels |
| Price | ~$10-15 | ~$3 | ~$5-8 |

## Mejoras futuras

- **Pallet management**: Almacenar múltiples sets de coordenadas de parte
- **Integración de visión**: Entrada de cámara vía GPIO o SPI
- **Cambio automático de herramientas**: Selección automática de herramienta
- **Transformación de coordenadas**: Rotar/espejar área de trabajo
- **Plotter en tiempo real**: Dibujar imágenes/graficos
- **Impresión 3D**: Añadir control de extrusión (no soportado actualmente)
- **Modo láser**: Control de potencia láser (PWM disponible)