# Hardware y pines

## Microcontrolador y entorno
- **Placa:** STM32F411E-DISCO.
- **Entorno de programación:** STM32CubeIDE (en C, con organización en archivos `.c` y `.h` y máquina de estados).

## Periféricos del sistema
- **4 potenciómetros:** permiten seleccionar cada dígito (`0` a `9`) de la combinación a través del convertidor analógico-digital (ADC).
- **Display de combinación:** muestra en tiempo real los 4 dígitos seleccionados con los potenciómetros.
- **3 botones:**
  - Botón de **ON**.
  - Botón de **OFF**.
  - Botón de **Validar / Reset**.
- **4 LEDs de pistas:** indican la cercanía del intento respecto al valor correcto:
  - **Caliente:** a 1 posición por encima o por debajo.
  - **Templado:** a 2 posiciones por encima o por debajo.
  - **Frío:** a más de 2 posiciones.
  - **Verde:** indica estado correcto.
- **Zumbador:** avisa acústicamente si la combinación es correcta o incorrecta.
- **Display de cuenta atrás (opcional / futuro):** previsto para mostrar el tiempo restante de partida.

## Asignación de pines
La configuración de pines está planteada, pero puede cambiar durante la integración del proyecto. Queda pendiente anotar aquí los pines definitivos de la STM32F411E-DISCO una vez queden fijados al final:

- **Potenciómetros (ADC):** *(pendiente de añadir pines finales)*
- **Display de combinación:** *(pendiente de añadir pines finales)*
- **Botones (ON, OFF, Validar/Reset):** *(pendiente de añadir pines finales)*
- **LEDs (Frío, Templado, Caliente, Verde):** *(pendiente de añadir pines finales)*
- **Zumbador:** *(pendiente de añadir pines finales)*
- **Display de cuenta atrás (si se añade):** *(pendiente de añadir pines finales)*