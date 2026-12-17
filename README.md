## Controlador grblHAL LPC176x

Un controlador grblHAL para procesadores NXP LPC1768 y LPC1769.

Basado sueltamente en el [grbl-LPC oficial](https://github.com/gnea/grbl-LPC).

Consulte la página Wiki para [compilar grblHAL](https://github.com/grblHAL/core/wiki/Compiling-GrblHAL) para instrucciones sobre cómo importar el proyecto, configurar el driver y compilar.

Las opciones disponibles del driver pueden encontrarse [aquí](src/my_machine.h).

__Actualización 2020-12-11:__
* Se añadió el mapa de inicialización inicial para la placa Bigtreetech SKR V1.3 Turbo.

__Actualización 2020-11-21:__
* Se añadió el mapa de inicialización inicial para la placa [BTT SKR V1.4 Turbo](https://www.bigtree-tech.com/products/btt-skr-v1-4-skr-v1-4-turbo-32-bit-control-board.html).
* Se añadió la polling de los interruptores de límite, permitiendo límites duros posibles.

Se añadió una opción de compilación para crear un archivo _Firmware.bin_ que pueda ser usado para programar mediante el bootloader DFU de Smoothieboard.  
Seleccione la configuración _BL_0x4000_ del desplegable del tool de compilación para compilar, y la programación puede hacerse entonces mediante transferencia SD:  
![Config](media/LPC176x_config.png)  
_Firmware.bin_ se encuentra en la carpeta del proyecto _BL_0x4000_ después de una compilación exitosa.

__Actualización 2020-01-01:__

* Se añadió el archivo [mapa](./Re-ARM%20Shield%20pin%20mappings/ramps_1.6_map.md) para [Ramps 1.6](https://reprap.org/wiki/RAMPS_1.6) en la placa [Re-ARM](https://www.panucatt.com/Re_ARM_for_RAMPS_p/ra1768.htm) hackeado para programación vía Segger J-Link. Mejorado el manejo de asignación de pines y algunos bugs solucionados. Las comunicaciones USB y SD parecen funcionar correctamente para esta placa, sin embargo solo se ha hecho pruebas limitadas.

__Actualización 2019-08-08:__

* Se cambió el IDE a [MCUXpresso v11](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE) y se enlazó contra la plataforma de desarrollo [LPCOpen](https://www.nxp.com/design/microcontrollers-developer-resources/lpcopen-libraries-and-examples/lpcopen-software-development-platform-lpc17xx:LPCOPEN-SOFTWARE-FOR-LPC17XX) libraries. EEPROM I2C en [OM13085 LPCXpresso board](https://www.nxp.com/design/microcontrollers-utilities/lpcxpresso-board-for-lpc1769-with-cmsis-dap-probe:OM13085) y SD card compatibles. 
---

#### Mapas de inicialización:

|                                                                                                                     |N_AXIS|Ganged axes<sup>1</sup>|EEPROM<sup>2</sup>|SD card |Modbus|I2C Keypad|Encoders|Digital I/O|Analog I/O|
|---------------------------------------------------------------------------------------------------------------------|------|-----------------------|------------------|--------|------|----------|--------|-----------|----------|
|Generic                                                                                                              |max 5 |no                     |external          |external|no    |no        | -      | -         | -        |
|[BOARD_RAMPS_16](https://reprap.org/wiki/RAMPS_1.6)                                                                  |max 5 |no                     |external          |external|no    |no        | -      | -         | -        |
|[BOARD_BTT_SKR_13](https://duckduckgo.com/?t=ffsb&q=btt+skr+1.3&ia=web)                                              |max 5 |no                     |external          |onboard |no    |no        | -      | -         | -        |
|[BOARD_BTT_SKR_14_TURBO](https://www.bigtree-tech.com/products/btt-skr-v1-4-skr-v1-4-turbo-32-bit-control-board.html)|max 5 |no                     |external          |onboard |no    |no        | -      | -         | -        |
|[BOARD_MKS_SBASE_13](https://github.com/makerbase-mks/MKS-SBASE)                                                     |max 5 |no                     |external          |onboard |no    |no        | -      | -         | -        |
|[SMOOTHIEBOARD](https://smoothieware.org/smoothieboard)                                                              |max 5 |no                     |external          |onboard |no    |no        | -      | -         | -        |

<sup>1</sup> Cada uno habilitado reduce N_AXIS en una. Actualmente el archivo de mapa de placa debe editarse para habilitar ejes ganged/auto squared.

<sup>2</sup> I<sup>2</sup>C EEPROM \(or FRAM\) es [opcional](https://github.com/grblHAL/Plugin_EEPROM/blob/master/README.md) y debe agregarse externamente. Se recomienda FRAM cuando se [agrega el plugin Odometer](https://github.com/grblHAL/Plugin_odometer/blob/master/README.md) al build.

---
2021-04-28