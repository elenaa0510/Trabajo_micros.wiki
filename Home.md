# Juego de la Clave Secreta — STM32F411E-DISCO

## Descripción general
Sistema interactivo de adivinanza de una clave secreta de **4 dígitos (0–9)** implementado sobre la placa **STM32F411E-DISCO** y programado en **STM32CubeIDE** (C con arquitectura modular en archivos `.c` y `.h` coordinados mediante una máquina de estados).

En cada partida se genera una clave aleatoria de 4 dígitos. El jugador ajusta cada dígito mediante **4 potenciómetros** (leídos a través del convertidor analógico-digital ADC y mostrados en tiempo real en el display), pulsa un botón para **validar** su intento y recibe pistas visuales mediante **4 LEDs** (frío / templado / caliente / correcto) y avisos acústicos con un **zumbador**, todo ello dentro de un límite de tiempo.

## Estado actual del proyecto
- **Avance general:** En fase de integración y pruebas conjuntas.
- **Probado por separado:**
  - Lógica de pistas (*frío / templado / caliente / correcto*) validada con una clave fija y un intento predefinido.
  - Lectura de potenciómetros (mapeo a dígitos `0–9`) y visualización en display probada de forma independiente.
  - Máquina de estados diseñada a nivel de estructura.
- **En curso:**
  - Integración completa de todos los módulos `.c`/`.h` con la máquina de estados y el temporizador.
- **Funcionalidades futuras / opcionales:**
  - Visualización de la cuenta atrás en un segundo display.
  - Sistema de puntuación y ranking según número de intentos y tiempo consumido.
  - Corrección del mapeo de un potenciómetro que es de 180 grados y no de 270 grados como el resto de ellos.

## Equipo y reparto de responsabilidades
| Integrante | Responsabilidades principales |
| :--- | :--- |
| **Silvia** | Máquina de estados finitos (FSM) principal, gestión del temporizador / cuenta atrás y creación de la clave de forma aleatoria |
| **Elena** | Lectura de los 4 potenciómetros, ADC, display de los 4 dígitos y futura puntuación/ranking. |
| **Sofía** | Lógica de pistas (*frío / templado / caliente*), control de LEDs y zumbador (*buzzer*). |

## Páginas de la Wiki
- [[Hardware y pines]] — Placa, periféricos, señales y tabla de pines (lista para rellenar los pines definitivos).
- [[Reglas y logica del juego]] — Clave aleatoria, validación, pistas frío/templado/caliente y temporizador.
- [[Arquitectura y maquina de estados]] — Organización en `.c`/`.h`, estados del sistema e integración.
- [[Pruebas y funcionalidades futuras]] — Estado de pruebas actuales, integración pendiente, display de tiempo, puntuación y ranking.