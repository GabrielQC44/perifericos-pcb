# Teclado 65 % ISO, hot-swap y RGB

Proyecto 2 del portafolio de periféricos. **Estado: rev. 0.1, esquemático y PCB diseñados, pendientes de revisión.** Aún no hay archivos de fabricación ni firmware, y nada se ha probado en hardware.

![Vista 3D](imagenes/vista-3d.png)

| Sin keycaps | Cara inferior |
|---|---|
| ![Sin keycaps](imagenes/sin-keycaps.png) | ![Cara inferior](imagenes/cara-inferior.png) |

69 teclas en distribución ISO española, 309 × 110,4 mm, 2 capas, 1,6 mm. Todos los componentes electrónicos van en la cara inferior.

## Archivos

- `teclado65.kicad_pro`: proyecto; ábrelo con KiCad 10.
- `teclado65.kicad_sch`: hoja principal (USB, alimentación, RP2040). Enlaza `matriz.kicad_sch` y `rgb.kicad_sch`.
- `teclado65.kicad_pcb`: placa.
- `esquematico.pdf`: las tres hojas para verlas sin KiCad.
- `lista-de-materiales.csv`: piezas para **una** unidad.
- `teclado65.pretty`: huellas propias. `modelos-3d`: modelos simplificados, solo para la vista 3D.

## Quitar las keycaps en 3D

En cada tecla, el interruptor y la keycap son modelos separados. En el editor de PCB: doble clic en la tecla → pestaña **Modelos 3D** → desmarca la visibilidad de `tecla-….wrl`.

## Teclas

| Tamaño | Cantidad | Teclas |
|---|---|---|
| 1u | 59 | Resto |
| 1.25u | 4 | Mayús izq, Ctrl izq, Win, Alt |
| 1.5u | 1 | Tab |
| 1.75u | 2 | Bloq Mayús, Mayús der |
| 2u | 1 | Retroceso |
| ISO | 1 | Enter |
| 6.25u | 1 | Espacio |

Antes de comprar keycaps, comprueba que el juego incluya Mayús derecha de 1.75u y AltGr, Fn y Ctrl derecho de 1u.

## Pines del RP2040

| Señal | GPIO |
|---|---|
| COL0–COL2 | 0, 1, 2 |
| COL3–COL7 | 29, 28, 27, 26, 25 |
| COL8–COL11 | 19, 18, 17, 16 |
| COL12–COL15 | 11, 10, 9, 8 |
| ROW0–ROW4 | 24, 23, 22, 21, 20 |
| RGB_3V3 (datos LED) | 3 |

Matriz de 5 × 16 con un diodo por tecla (COL2ROW).

## Decisiones de diseño

- **RP2040 integrado.** Sigue la guía de Raspberry Pi *Hardware design with RP2040*: memoria W25Q128JVS, cristal de 12 MHz y un condensador por pin de alimentación.
- **Limitar el brillo es obligatorio.** Los 69 LED en blanco máximo pedirían 2,55 A, y el fusible es de 500 mA. El firmware debe limitarlos a unos 400 mA. Con ese consumo, la caída calculada en las pistas de +5V es de 0,1 V.
- **Capacidad en +5V.** 8 µF en total, bajo el límite USB de 10 µF.
- **Conversor de nivel 74AHCT1G125.** Lleva los datos de 3,3 V a los 5 V que piden los LED.
- **LED en serpentina.** Las filas 1, 3 y 5 van de izquierda a derecha, y las 2 y 4 al revés.

## Comprobaciones

- ERC: 0 errores y 0 avisos.
- DRC: 0 errores, 0 avisos, 0 conexiones pendientes y 0 diferencias con el esquemático.

## Antes de fabricar

- Revisar la zona del USB y del RP2040: las pistas se trazaron con un programa propio, y D+ y D− no están igualadas (25,7 y 21,0 mm hasta las resistencias). Es aceptable a los 12 Mbit/s del RP2040, pero mejorable.
- Encargar el montaje a la fábrica al menos para el RP2040 y las piezas 0402: son difíciles de soldar a mano.
- Imprimir la placa a escala 1:1 y probar encima interruptores, estabilizadores y keycaps.
- Diseñar la placa de sujeción y la carcasa. Los 8 agujeros son para tornillos M2.
