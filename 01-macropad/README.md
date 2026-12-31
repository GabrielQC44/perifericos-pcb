# Macropad 3×3

![Macropad](imagenes/carcasa.png)

Nueve teclas MX hot-swap, una perilla EC11 y un LED por tecla, con un RP2040-Zero como controlador. La placa mide 61 × 87 mm y es de dos capas.

[Esquemático en PDF](esquematico.pdf) · [Lista de materiales](lista-de-materiales.csv) · [Cara inferior](imagenes/cara-inferior.png) · [Placa sin carcasa](imagenes/vista-3d.png)

## Pines

| Señal | GPIO |
|---|---|
| COL0, COL1, COL2 | 11, 10, 9 |
| ROW0, ROW1, ROW2 | 12, 13, 14 |
| Perilla A, B, pulsador | 4, 5, 6 |
| Datos de los LED | 29 |

La matriz es COL2ROW.

## Notas

Los LED van a 5 V y necesitan al menos 3,5 V para leer un 1. El RP2040 da 3,3 V, así que hay un 74AHCT1G125 en medio.

Con los 9 LED en blanco al máximo son unos 333 mA. Cabe en un puerto USB 2.0, pero conviene bajar el brillo en el firmware.

LED4, LED5 y LED6 van en orden inverso (bajo SW6, SW5 y SW4) porque la cadena hace zigzag.

El RP2040-Zero tiene componentes por debajo, así que va sobre tiras de pines y no soldado plano.

## Carcasa

![Despiece](imagenes/despiece.png)

Son dos piezas para imprimir en 3D: [tapa](carcasa/tapa.stl) y [base](carcasa/base.stl). La tapa sujeta los interruptores y se atornilla desde abajo con seis tornillos M2×8 autorroscantes. Los dos agujeros de arriba son para llegar a BOOT y RESET con un clip.

Todavía no la he impreso.

## Falta

- Imprimirla a escala 1:1 y probar encima el módulo, un zócalo y la perilla
- Preguntar al fabricante si acepta 0,247 mm entre los contactos del LED y el corte de la placa
- Imprimir la carcasa y ajustar holguras
- Firmware y gerbers

Medidas y pines sacados del [plano del zócalo Kailh](https://atta.szlcsc.com/upload/public/pdf/source/20221101/4EDD6C60B6ADE24F38491FFDD9B635E1.pdf), el [esquema del RP2040-Zero](https://files.waveshare.com/upload/4/4c/RP2040_Zero.pdf) y la [hoja de datos del LED](https://akizukidenshi.com/goodsaffix/sk6812mini-e.pdf).
