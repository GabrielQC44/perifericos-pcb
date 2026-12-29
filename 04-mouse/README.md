# Mouse

![Placa](imagenes/vista-3d.png)

Placa para un mouse con cable USB-C, con sensor óptico PMW3360 y un RP2040. Tiene clic izquierdo y derecho, dos botones laterales, uno de DPI, rueda con clic y dos LED RGB. Mide 54 × 81 mm.

[Esquemático en PDF](esquematico.pdf) · [Lista de materiales](lista-de-materiales.csv) · [Cara superior](imagenes/cara-superior.png) · [Cara inferior](imagenes/cara-inferior.png)

## Notas

Los clics principales usan los dos contactos del interruptor, el abierto y el cerrado. Así el firmware sabe cuándo terminó de moverse y no hace falta esperar unos milisegundos para filtrar los rebotes.

El sensor va a 1,9 V y no aguanta más de 2,1 V. Por eso tiene su propio regulador, aunque sus señales van a 3,3 V.

La placa tiene que ser de 1,6 mm: el grosor fija la distancia entre el sensor, la lente y la mesa. Debajo quedan 2,9 mm libres, así que todas las piezas van arriba.

El eje de la rueda queda a 10 mm sobre la placa. La rueda y su eje son solo un modelo para la vista 3D.

## Falta

- Firmware
- Carcasa, base con el hueco de la lente y rueda
- Comprobar que se consiguen el PMW3360 y la lente LM19-LSI
- Gerbers
