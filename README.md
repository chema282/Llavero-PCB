# PCB SMD de 2 capas — Llavero LED (KiCad)

[![KiCad](https://img.shields.io/badge/EDA-KiCad%209-314CB0.svg)](#especificaciones-de-fabricación)
[![Layers](https://img.shields.io/badge/PCB-2%20Capas%20SMD-0A7E8C.svg)](#especificaciones-de-fabricación)
[![Fabrication](https://img.shields.io/badge/Fab-JLCPCB-1B4D6E.svg)](#archivos-de-fabricación)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Diseño y fabricación de extremo a extremo de una PCB compacta de **2 capas** en **KiCad 9**, alimentada por pila de botón `CR2032` (`3 V`) con iluminación mediante 4 LEDs SMD activados por pulsador táctil. El proyecto cubre el flujo completo de diseño de hardware: esquemático, layout compacto mayoritariamente SMD, contorno personalizado (`Edge.Cuts`), gráfico vectorial en serigrafía (`F.Silkscreen`) y generación de archivos **Gerber RS-274X** y taladrado **Excellon** validados mediante fabricación real en **JLCPCB**.

## Placa fabricada

| Cara superior (`Top`) | Cara inferior (`Bottom`) |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/f82d0e79-9cce-47c6-85b2-a212447a6c8a" alt="Cara superior de la PCB SMD fabricada con serigrafía personalizada y LEDs 1206" width="460" /> | <img src="https://github.com/user-attachments/assets/abc22bf6-d1a2-4508-a39d-7b397121515f" alt="Cara inferior de la PCB SMD con portapilas CR2032 y pulsador táctil KMR2" width="460" /> |

## Especificaciones de fabricación

| Parámetro | Valor |
| :--- | :--- |
| **Herramienta EDA** | KiCad 9.0.7 (`Pcbnew`) |
| **Capas** | 2 capas de cobre (`F.Cu`, `B.Cu`) |
| **Dimensiones aproximadas** | `42,6 × 32,7 mm` (contorno personalizado en `Edge.Cuts`) |
| **Alimentación** | Pila de botón `CR2032` (`3 V DC`) |
| **Taladrado PTH** | 10 vías metalizadas (`Ø 0,30 mm`) · 2 pads THT (`Ø 0,80 mm`) |
| **Taladrado NPTH** | 1 orificio de sujeción (`Ø 2,20 mm`) |
| **Serigrafía** | Capa superior personalizada (`F.Silkscreen`) |
| **Fabricante validado** | JLCPCB |

## Lista de materiales (BOM)

Referencia completa extraída de [`Gerbers/llavero_led.csv`](Gerbers/llavero_led.csv):

| Designador | Componente | Huella (KiCad) | Montaje | Cant. |
| :--- | :--- | :--- | :---: | :---: |
| `BT1` | Portapilas `CR2032` (Keystone 1058) | `BatteryHolder_Keystone_1058_1x2032` | SMD | 1 |
| `D1–D4` | LED SMD `1206` (`3216 Metric`) | `LED_1206_3216Metric` | SMD | 4 |
| `SW1` | Pulsador táctil `C&K KMR2` (SPST-NO) | `SW_Push_1P1T_NO_CK_KMR2` | SMD | 1 |
| `R1` | Resistencia limitadora `330 Ω` | `R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | THT | 1 |
| — | Pila de botón `CR2032` (`3 V`) | — | — | 1 |

## Archivos de fabricación

La carpeta [`Gerbers/`](Gerbers/) contiene el paquete completo listo para producción (formato Gerber RS-274X + taladrado Excellon en milímetros):

| Archivo | Capa / Función |
| :--- | :--- |
| `llavero_led-F_Cu.gbr` / `llavero_led-B_Cu.gbr` | Cobre superior e inferior (`L1` / `L2`) |
| `llavero_led-F_Mask.gbr` / `llavero_led-B_Mask.gbr` | Máscara antisoldante superior e inferior |
| `llavero_led-F_Paste.gbr` / `llavero_led-B_Paste.gbr` | Pasta de soldadura (esténcil SMD) |
| `llavero_led-F_Silkscreen.gbr` | Serigrafía superior personalizada |
| `llavero_led-Edge_Cuts.gbr` | Contorno de fresado de la placa |
| `llavero_led-PTH.drl` / `llavero_led-NPTH.drl` | Taladros metalizados y no metalizados (Excellon) |
| `llavero_led.csv` | Lista de materiales exportada desde KiCad |

### Cómo mandar a fabricar

1. Comprimir en un archivo `.zip` todos los ficheros `.gbr` y `.drl` dentro de `Gerbers/`.
2. Subir el `.zip` a un fabricante estándar (p. ej., **JLCPCB** o **PCBWay**) con configuración de **2 capas** y acabado a elección.
3. Soldar los componentes SMD (`BT1`, `D1–D4`, `SW1`) y la resistencia axial (`R1`) respetando la polaridad de los LEDs y del portapilas.

## Autor

**José María López Sánchez** — Ingeniería Electrónica, Robótica y Mecatrónica (UMA)  
Portfolio: [chema282.github.io](https://chema282.github.io) · GitHub: [@chema282](https://github.com/chema282)

## Licencia

Distribuido bajo licencia [MIT](LICENSE).
