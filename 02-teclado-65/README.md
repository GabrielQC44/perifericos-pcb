# Teclado 65 % ISO

![Teclado](imagenes/vista-3d.png)

69 teclas en distribución española, con zócalos hot-swap y RGB por tecla. Esta vez el RP2040 va directamente en la placa, con su memoria, cristal y regulador. Mide 309 × 110 mm, a dos capas, con toda la electrónica por debajo.

![Sin keycaps](imagenes/sin-keycaps.png)

[Esquemático en PDF](esquematico.pdf) · [Lista de materiales](lista-de-materiales.csv) · [Cara inferior](imagenes/cara-inferior.png)

## Pines

| Señal | GPIO |
|---|---|
| COL0 a COL2 | 0, 1, 2 |
| COL3 a COL7 | 29, 28, 27, 26, 25 |
| COL8 a COL11 | 19, 18, 17, 16 |
| COL12 a COL15 | 11, 10, 9, 8 |
| ROW0 a ROW4 | 24, 23, 22, 21, 20 |
| Datos de los LED | 3 |

Matriz de 5 × 16, COL2ROW.

## Keycaps

Casi todas son de 1u (59). El resto: 1.25u en Mayús izquierda, Ctrl izquierdo, Win y Alt; 1.5u en Tab; 1.75u en Bloq Mayús y Mayús derecha; 2u en Retroceso; Enter ISO y espacio de 6.25u.

Ojo al comprar el juego: Mayús derecha es de 1.75u, y AltGr, Fn y Ctrl derecho son de 1u. No todos los sets los traen.

## Notas

Los 69 LED en blanco al máximo pedirían 2,55 A y el fusible es de 500 mA. **El firmware tiene que limitar el brillo**, a unos 400 mA como mucho.

La cadena de LED va en zigzag: filas 1, 3 y 5 de izquierda a derecha, 2 y 4 al revés.

El circuito del RP2040 sigue la guía *Hardware design with RP2040* de Raspberry Pi.

En KiCad, el interruptor y la keycap son modelos 3D separados. Para ocultar una keycap: propiedades de la tecla, Modelos 3D, desmarcar `tecla-*.wrl`.

## Falta

- Igualar D+ y D− (25,7 y 21,0 mm). A 12 Mbit/s debería funcionar igual, pero se puede mejorar
- Probar interruptores, estabilizadores y keycaps sobre una impresión 1:1
- Placa de sujeción, carcasa, firmware y gerbers

El RP2040 y las piezas 0402 son difíciles de soldar a mano; mejor pedirlas montadas.
