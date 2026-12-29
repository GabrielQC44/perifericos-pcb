# Macropad 3×3 con perilla y RGB

Proyecto 1 del portafolio de periféricos. **Estado: rev. 0.2, esquemático y PCB diseñados, pendientes de revisión.** Aún no hay archivos de fabricación y nada se ha probado en hardware.

![Vista 3D](imagenes/vista-3d.png)

| Cara superior | Cara inferior |
|---|---|
| ![Cara superior](imagenes/cara-superior.png) | ![Cara inferior](imagenes/cara-inferior.png) |

## Archivos

- `macropad.kicad_pro`: proyecto; ábrelo con KiCad 10.
- `macropad.kicad_sch`: esquemático.
- `macropad.kicad_pcb`: placa.
- `esquematico.pdf`: el mismo esquemático para verlo sin KiCad.
- `lista-de-materiales.csv`: piezas para **una** unidad.
- `macropad.kicad_sym` y `macropad.pretty`: símbolo y huellas propias.
- `modelos-3d`: modelos simplificados, solo para la vista 3D.

## Asignación de pines

| Pin | Señal | Uso |
|---|---|---|
| GP11, GP10, GP9 | COL0, COL1, COL2 | Columnas |
| GP12, GP13, GP14 | ROW0, ROW1, ROW2 | Filas |
| GP4, GP5 | ENC_A, ENC_B | Giro de la perilla |
| GP6 | ENC_SW | Pulsador de la perilla |
| GP29 | RGB_3V3 | Datos de los LED |

Quedan libres GP0–GP3, GP7, GP8, GP15 y GP26–GP28. Los pines se eligieron por cercanía, para acortar las pistas.

## Decisiones de diseño

- **Un diodo por tecla (COL2ROW).** Evita pulsaciones fantasma al apretar varias teclas a la vez.
- **Conversor de nivel 74AHCT1G125.** A 5 V, el SK6812MINI-E pide al menos 3,5 V (0,7 × VDD) para leer un 1, y el RP2040 entrega 3,3 V.
- **Consumo.** Los 9 LED en blanco máximo suman unos 333 mA (12 mA por color más 1 mA por LED). El firmware debe limitar el brillo para dejar margen dentro de los 500 mA de un puerto USB 2.0.
- **Capacidad en +5V.** Se añaden 3,2 µF. Con los 6,6 µF del módulo quedan 9,8 µF, por debajo del límite de 10 µF de USB.
- **Antirrebote de la perilla.** Resistencias de 10 kΩ a 3,3 V y condensadores de 10 nF.
- **LED en serpentina.** LED4, LED5 y LED6 van bajo SW6, SW5 y SW4, para acortar pistas.

## Placa

- 61,1 × 87,1 mm, 2 capas, 1,6 mm de grosor. Teclas separadas 19,05 mm.
- Interruptores hot-swap con zócalos Kailh CPG151101S11-1.
- Zócalos, LED, diodos y resto de piezas pequeñas en la cara inferior; módulo y perilla en la superior.
- El RP2040-Zero va sobre tiras de pines: lleva componentes por debajo y no puede soldarse plano.
- Pistas de señal de 0,25 mm y de +5V de 0,5 mm. Masa en ambas caras.
- Seis agujeros M2: dos arriba y cuatro entre las teclas.
- Los cortes de los LED quedan a 0,247 mm de sus contactos, como en la huella oficial de KiCad. Confirmar que el fabricante lo admite.

## Comprobaciones

- DRC de KiCad: 0 errores, 0 avisos y 0 conexiones pendientes; la placa coincide con el esquemático.
- Medidas del zócalo tomadas del [plano de Kailh](https://atta.szlcsc.com/upload/public/pdf/source/20221101/4EDD6C60B6ADE24F38491FFDD9B635E1.pdf) y las del módulo, de la [wiki de Waveshare](https://www.waveshare.com/wiki/RP2040-Zero).

- ERC de KiCad: 0 errores y 0 avisos.
- Pines del RP2040-Zero comparados con el [esquema de Waveshare](https://files.waveshare.com/upload/4/4c/RP2040_Zero.pdf).
- Pines del LED comparados con su [hoja de datos](https://akizukidenshi.com/goodsaffix/sk6812mini-e.pdf) (rev. 04).

## Pendiente antes de fabricar

- Imprimir la placa a escala 1:1 y apoyar encima el módulo, un zócalo y la perilla reales.
- Comprobar que la perilla comprada encaja en la huella EC11E.
- Generar los archivos de fabricación.
- Escribir el firmware y diseñar la carcasa.
