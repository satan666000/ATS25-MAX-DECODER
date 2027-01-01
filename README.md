# Radio KALIMAN - ATS25 Max-Decoder

![Radio KALIMAN - ATS25 Max-Decoder](https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Radio%20KALIMAN&fontSize=55&fontColor=00f2fe&animation=fadeIn&fontAlignY=38&desc=ATS25%20Max-Decoder%20DSP%20Firmware%20%7C%20ESP32%20%2B%20SI4735&descAlignY=60&descSize=18)

[![Latest release](https://img.shields.io/github/v/release/satan666000/ATS25-MAX-DECODER?style=for-the-badge&label=latest%20release)](https://github.com/satan666000/ATS25-MAX-DECODER/releases/latest)
[![Hardware](https://img.shields.io/badge/Hardware-ATS25%20Max--Decoder-203a43?style=for-the-badge&logo=espressif&logoColor=white)](https://github.com/satan666000/ATS25-MAX-DECODER)
[![DSP chip](https://img.shields.io/badge/Chip-SI4735%20DSP-2c5364?style=for-the-badge)](https://github.com/satan666000/ATS25-MAX-DECODER)
![Author](https://img.shields.io/badge/Author-KALIMAN%20%2F%20KO6EAI-ff6b6b?style=for-the-badge)
[![License](https://img.shields.io/badge/License-not%20specified-808080?style=for-the-badge)](#licencia)
[![Documentation checks](https://img.shields.io/github/actions/workflow/status/satan666000/ATS25-MAX-DECODER/documentation.yml?branch=main&label=docs%20CI&style=for-the-badge)](https://github.com/satan666000/ATS25-MAX-DECODER/actions/workflows/documentation.yml)

Firmware personalizado para el receptor multibanda ATS25 Max-Decoder, basado
en ESP32 y SI4735. Esta página reúne las funciones principales, el hardware,
las descargas disponibles y el estado actual del código fuente.

[Español](#español) · [English](#english)

## Español

### Descripción

Radio KALIMAN está orientado a la escucha de onda corta y radioafición.
Combina recepción multibanda, controles táctiles y por encoder, y opciones
de personalización de la interfaz.

### Funciones

- Recepción en bandas de radiodifusión, radioafición y CB.
- Modos FM, AM, LSB y USB; sintonía fina BFO y búsqueda de emisoras.
- Lectura de RDS en FM.
- Memorias rápidas y guardado de ajustes mediante NVS.
- Varios estilos de pantalla, paletas de color e idioma.
- Conectividad Wi-Fi y visualización de actividad HF.

### Controles

- El encoder ajusta la sintonía, el volumen o el BFO según el parámetro
  activo.
- El botón del encoder cambia entre el ajuste de parámetros y la navegación.
- La barra inferior ofrece accesos a ajustes, búsqueda, memorias e
  información.

### Hardware y conexiones

| Componente | Pin ESP32 | Interfaz o función |
| --- | ---: | --- |
| SI4735 SDA / SCL | GPIO 21 / 22 | Bus I2C |
| SI4735 RESET | GPIO 12 | Reinicio del receptor |
| Retroiluminación TFT | GPIO 14 | Control de luz |
| Silenciamiento de audio | GPIO 27 | MUTE |
| Encoder A / B | GPIO 17 / 16 | Entradas con interrupción |
| Botón del encoder | GPIO 33 | Entrada analógica |
| Control auxiliar | GPIO 32 | Salida, nivel bajo |

Pantalla: TFT de 320 × 240 con `TFT_eSPI`. El táctil resistivo usa un
controlador XPT2046.

### Descargar e instalar

1. Abre la [última versión publicada](
   <https://github.com/satan666000/ATS25-MAX-DECODER/releases/latest>)
   y descarga el archivo ZIP de esa versión.
2. Conecta el receptor por USB y usa una herramienta compatible con ESP32 para
   grabar los archivos incluidos.
3. Sigue las direcciones de memoria indicadas en `FLASH-OFFSETS.txt` dentro
   del ZIP. Confirma que el paquete corresponde a tu placa antes de grabarlo.

El paquete de firmware incluye `bootloader.bin`, `partitions.bin`,
`boot_app0.bin` y `firmware.bin`.

### Código fuente y compilación

El código disponible en este repositorio todavía no forma un proyecto
compilable por sí solo. `main.cpp` incluye `RadioNetwork.h`, `HfActivity.h`,
`FixedText.h`, `Localization.h` y `patch_init.h`, pero esos archivos y la
configuración de compilación no están incluidos aquí. Por eso, las
comprobaciones automáticas actuales validan la documentación, no compilan el
firmware ni publican versiones.

### Desarrollo

Las contribuciones pueden proponerse mediante pull requests. Cada pull
request y cada actualización enviada a `main` ejecuta automáticamente la
validación de formato de este README. Consulta el [workflow de
documentación](.github/workflows/documentation.yml).

### Licencia

Este repositorio no incluye actualmente un archivo de licencia. Consulta al
autor antes de redistribuir o reutilizar el código.

## English

### Overview

Radio KALIMAN is custom firmware for the ATS25 Max-Decoder receiver, based on
the ESP32 and SI4735. It combines multiband reception with touch and rotary
encoder controls and a customizable interface.

### Features

- Broadcast, amateur-radio, and CB band coverage.
- FM, AM, LSB, and USB modes, with BFO fine tuning and station seeking.
- FM RDS display.
- Quick presets and NVS settings persistence.
- Multiple screen styles, color palettes, and interface languages.
- Wi-Fi connectivity and HF activity display.

### Controls

- The encoder adjusts tuning, volume, or BFO, depending on the active setting.
- The encoder button switches between parameter adjustment and navigation.
- The bottom bar provides access to settings, seeking, presets, and information.

### Hardware

| Component | ESP32 pin | Interface or function |
| --- | ---: | --- |
| SI4735 SDA / SCL | GPIO 21 / 22 | I2C bus |
| SI4735 RESET | GPIO 12 | Receiver reset |
| TFT backlight | GPIO 14 | Backlight control |
| Audio mute | GPIO 27 | MUTE |
| Encoder A / B | GPIO 17 / 16 | Interrupt-driven inputs |
| Encoder button | GPIO 33 | Analog input |
| Auxiliary control | GPIO 32 | Output, low level |

Display: 320 × 240 TFT using `TFT_eSPI`. The resistive touchscreen uses an
XPT2046 controller.

### Download and installation

1. Open the [latest release](
   <https://github.com/satan666000/ATS25-MAX-DECODER/releases/latest>)
   and download that release's ZIP archive.
2. Connect the receiver over USB and use an ESP32-compatible flashing tool.
3. Follow the memory offsets in `FLASH-OFFSETS.txt` inside the archive.
   Confirm the package matches your board before flashing.

The firmware package contains `bootloader.bin`, `partitions.bin`,
`boot_app0.bin`, and `firmware.bin`.

### Source and build status

The source currently available in this repository is not a standalone
buildable project. `main.cpp` includes `RadioNetwork.h`, `HfActivity.h`,
`FixedText.h`, `Localization.h`, and `patch_init.h`, but those files and build
configuration are not included. Current automation validates documentation;
it does not compile firmware or publish releases.

### Contributions

Contributions can be submitted as pull requests. Each pull request and each
update pushed to `main` automatically runs the README formatting check. See
the [documentation workflow](.github/workflows/documentation.yml).

### License

This repository currently has no license file. Contact the author before
redistributing or reusing the source code.

---

![73 de KO6EAI / KALIMAN](https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=120&section=footer&text=73%20de%20KO6EAI%20%2F%20KALIMAN&fontSize=24&fontColor=00f2fe&fontAlignY=65)
