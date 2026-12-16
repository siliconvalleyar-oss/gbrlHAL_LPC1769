# reporte-de-compilacion-lpc176x
## Qué se corrigió para que el firmware compile

### Problema inicial
El firmware GRBL para LPC176x no compilaba desde la consola con `arm-none-eabi-gcc` debido a cabeceras faltantes y configuración de librerías.

### Soluciones aplicadas

1. **Creación de `src/chip.h`**
   - El archivo `src/portmacros.h` incluye `#include "chip.h"` pero este no existía en el repositorio.
   - Se creó `src/chip.h` con definiciones básicas de registros GPIO (LPC_GPIO_T, bases de memoria) necesarias para que compile el código inicial.

2. **Headers de CMSIS desde MCUXpresso**
   - `src/core_cm3.h` - Definiciones del core Cortex-M3
   - `src/cmsis_version.h` - Versión CMSIS
   - `src/cmsis_compiler.h` - Macros del compilador
   - `src/cmsis_gcc.h` - Definiciones específicas GCC
   - Estos fueron copiados de `/usr/local/mcuxpressoide-25.6.136/ide/plugins/com.nxp.mcuxpresso.tools.linux_25.6.0.202501151204/tools/features/include/`

3. **Header `crp.h` de NXP**
   - `src/crp.c` incluye `<NXP/crp.h` pero este no estaba en el proyecto.
   - Se creó el directorio `src/NXP/` y se enlazó/copió `crp.h` desde la instalación de MCUXpresso.

4. **Librería newlib `libcr_newlib_nohost.a`**
   - El enlazador fallaba con: `cannot find libcr_newlib_nohost.a`
   - Se creó un enlace simbólico en `src/lpc_chip_175x_6x/libs/` apuntando a la librería instalada con MCUXpresso:
     ```
     libcr_newlib_nohost.a -> /usr/local/mcuxpressoide-25.6.136/ide/plugins/.../tools/arm-none-eabi/lib/thumb/v8-m.main+dp/softfp/libcr_newlib_nohost.a
     ```

5. **Estructura de compilación existente**
   - El proyecto ya tenía un Makefile generado por Eclipse CDT en `Debug/makefile`
   - El directorio `Debug/` contenía objetos compilados parcialmente
   - Solo fue necesario reiniciar `make -j4 all` para completar la compilación

### Resultado
- `GRBL Driver LPC176x.axf` generado exitosamente (2.4 MB, ELF 32-bit ARM)
- Todos los ~70 archivos .c compilados sin errores
- Enlace exitoso con `--gc-sections` y nueva librería

### Para recompilar
```bash
make -j4 all
```
Ejecutar desde `/mnt/disk/src/desktop_src/CNC_Firmware/LPC176x/Debug/`

### Para generar .bin (para programar via DFU-bootloader)
```bash
arm-none-eabi-objcopy -O binary GRBL\ Driver\ LPC176x.axf GRBL\ Driver\ LPC176x.bin
```