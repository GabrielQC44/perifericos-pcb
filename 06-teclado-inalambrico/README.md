# Teclado 65 % inalámbrico

![Teclado y receptor](imagenes/vista-3d.png)

La versión sin cable del [teclado 65 %](../02-teclado-65): mismas 69 teclas en español y mismos zócalos hot-swap, con batería y un módulo nRF52840. Le quité el RGB para que la batería dure. Se conecta con su [receptor USB](../05-receptor-usb), y también puede funcionar por cable.

Mide 309 × 115 mm, a dos capas.

[Esquemático en PDF](esquematico.pdf) · [Lista de materiales](lista-de-materiales.csv) · [Cara superior](imagenes/cara-superior.png) · [Cara inferior](imagenes/cara-inferior.png)

## Pines

| Señal | Pines del nRF52840 |
|---|---|
| COL0 a COL6 | P0.24, P1.00, P0.22, P0.23, P0.20, P0.21, P0.19 |
| COL7 a COL15 | P0.12, P0.11, P1.09, P1.08, P0.08, P0.07, P0.06, P0.05, P0.04 |
| ROW0 a ROW4 | P0.17, P0.15, P0.16, P0.13, P0.14 |
| LED de estado | P0.27 |
| Reset | P0.18 |

Matriz de 5 × 16, COL2ROW. No usé ningún pin de los que el fabricante limita a baja frecuencia por estar cerca de la radio.

## Batería

Una celda LiPo de 3,7 V y 1000 mAh o más, con conector JST PH. Se carga por USB-C a unos 300 mA y el LED naranja avisa mientras carga. Con el USB conectado, el teclado se alimenta del cable y la batería queda aparte.

La placa corta por sobrecarga, sobredescarga y cortocircuito (DW01A), pero no mide la temperatura. Mejor una celda que traiga además su propia protección.

**Antes de conectarla, comprobar la polaridad con un multímetro.** Los conectores JST no siguen una norma, y muchas baterías vienen al revés. El positivo está marcado en la placa.

## Notas

El firmware tiene que poner `REGOUT0` a 3,3 V. La primera vez se graba por SWD, con los contactos de la cara inferior.

Si al conectar la batería por primera vez no enciende, enchufar el USB un momento: el circuito de protección puede arrancar bloqueado.

## Falta

- Firmware, carcasa y gerbers
- Elegir la batería y medir el consumo
- Comprobar el sentido de ON y OFF con el interruptor real
