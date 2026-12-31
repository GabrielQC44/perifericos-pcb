# Receptor USB inalámbrico

![Receptor](imagenes/vista-3d.png)

El receptor del [teclado inalámbrico](../06-teclado-inalambrico). Es una placa de 19 × 34 mm con USB-A macho y un módulo nRF52840, que ya trae la antena. La idea es que más adelante sirva también para un mouse.

[Esquemático en PDF](esquematico.pdf) · [Lista de materiales](lista-de-materiales.csv) · [Cara superior](imagenes/cara-superior.png) · [Cara inferior](imagenes/cara-inferior.png)

## Pines

| Señal | Pin |
|---|---|
| Botón BT (emparejar) | P0.27 |
| LED | P0.06 |
| Reset | P0.18 |

## Notas

El módulo se alimenta directo de los 5 V del USB, como en el circuito 8.4.2 de su hoja de datos. La salida de 3,3 V arranca a 1,8 V, así que el firmware tiene que configurar `REGOUT0`.

No lleva cristal de 32 kHz: hay que usar el oscilador interno.

El módulo viene sin cargador de arranque USB. La primera vez se graba por SWD, con los cuatro contactos de la cara inferior.

Debajo de la antena no hay cobre en ninguna de las dos caras. Tampoco conviene poner metal cerca en la carcasa.

## Falta

- Firmware, carcasa y gerbers
- Medir el alcance real
