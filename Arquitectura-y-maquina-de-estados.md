# Arquitectura y máquina de estados

El proyecto está implementado en C dentro de **STM32CubeIDE**, repartido en parejas de archivos **`.c` y `.h`** junto con los archivos base del microcontrolador (`main.c`, `main.h`, interrupciones, etc.).

## Módulos del proyecto
- **`maquina_estados.c` / `maquina_estados.h`:** controla el flujo principal del juego y las transiciones entre estados.
- **`tiempo.c` / `tiempo.h`:** gestiona la temporización y el control de tiempo de la partida.
- **`clave.c` / `clave.h`:** gestiona la generación y el manejo de la clave secreta.
- **`potenciometros.c` / `potenciometros.h`:** lectura de los potenciómetros.
- **`display_pot.c` / `display_pot.h`:** visualización de los valores de los potenciómetros en el display.
- **`validar.c` / `validar.h`:** comprobación del intento frente a la clave secreta.
- **`ledRGB.c` / `ledRGB.h`:** lógica de pistas (frío / templado / caliente / correcto) y control de LEDs.
- **`zumbador.c` / `zumbador.h`:** señales acústicas del zumbador.

## Flujo de la máquina de estados
La máquina de estados coordina la partida en función de los botones (**ON**, **OFF**, **Validar / Reset**), la validación de la clave y el temporizador, conectando los módulos anteriores durante la integración general.