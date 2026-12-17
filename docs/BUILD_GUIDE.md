# Guía de compilación - GRBLHAL LPC176x

## Estructura del proyecto

```
LPC176x/
├── Debug/           <- Directorio de salida del build
├── src/            <- Archivos fuente
│   ├── main.c      <- Punto de entrada
│   ├── driver.c    <- Driver de hardware
│   ├── grbl/       <- Núcleo GRBL
│   ├── lpc_chip_175x_6x/  <- Biblioteca LPCOpen de NXP
│   └── boards/     <- Mapeos de pines de la placa
├── linkscripts/    <- Plantillas de scripts del enlazador
└── Debug/makefile  <- Makefile generado por Eclipse CDT
```

## Comandos de compilación

### Compilación limpia
```bash
make clean
make -j4 all
```

### Salida detallada
Añada `V=1` para ver los comandos del compilador:
```bash
make V=1 all
```

### Compilación incremental
```bash
make all
```

## Artefactos de compilación

| Archivo | Descripción |
|------|-------------|
| `GRBL Driver LPC176x.axf` | Binario ELF con información de depuración (~2.4 MB) |
| `GRBL Driver LPC176x.map` | Archivo de mapa de memoria |
| `GRBL Driver LPC176x.bin` | Binario para flashear (~278 KB) |

## Flags del compilador

El Makefile usa:
- `-mcpu=cortex-m3` - Núcleo Cortex-M3
- `-mthumb` - Conjunto de instrucciones Thumb-2
- `-DCORE_M3` - Macro del núcleo
- `-D__LPC17XX__` - Parte LPC17xx
- `-D__CODE_RED` - Modelo de memoria Code Red
- `-D__NEWLIB__` - Biblioteca C Newlib
- `-D__USE_LPCOPEN` - Uso de biblioteca LPCOpen
- `-gdwarf-4` - Nivel de información de depuración 4

## Script de enlazado

Script de enlazador por defecto: `GRBL_Driver_LPC176x_Debug.ld`

Regiones de memoria:
- `MFlash512` - 512 KB flash (44% usado en configuración por defecto)
- `RamLoc32` - 32 KB SRAM (47% usado)
- `RamAHB32` - 32 KB SRAM AHB (0% usado)

## Solución de problemas de compilación

### Falta `libcr_newlib_nohost.a`
```bash
# Fix: recreate symlink
cd src/lpc_chip_175x_6x/libs/
rm libcr_newlib_nohost.a
ln -s /usr/local/mcuxpressoide-*/tools/arm-none-eabi/lib/thumb/v7-m/nofp/libcr_newlib_nohost.a \
      libcr_newlib_nohost.a
```

### Conflicto de `chip.h`
```bash
# Si el chip.h real existe en LPCOpen, elimina el stub
rm src/chip.h
# O si los headers de LPCOpen son incompletos, manten el stub en src/
```

### Errores de tipo desconocido
Asegúrese de que todos los headers de LPCOpen estén presentes:
```bash
ls src/lpc_chip_175x_6x/inc/*.h
```

## Pasos posteriores a la compilación (manuales)

1. Generar .bin: `arm-none-eabi-objcopy -O binary axf bin`
2. Verificar tamaño .bin: debería ser ~278 KB (no 2.4 MB con debug)
3. Verificar volcado hexadecimal: `xxd -l 16 firmware.bin`