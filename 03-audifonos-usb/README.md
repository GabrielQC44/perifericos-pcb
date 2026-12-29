# Placa para audífonos USB

![Placa](imagenes/vista-3d.png)

Convierte unos audífonos con cable en unos USB-C. Va dentro de la copa izquierda y lleva salida estéreo, micrófono desmontable por jack de 3,5 mm y botones de volumen y mute. Mide 54 × 47 mm.

Usa un CM108AH, que el PC ve como una tarjeta de sonido USB normal, así que no hay firmware que programar.

[Esquemático en PDF](esquematico.pdf) · [Lista de materiales](lista-de-materiales.csv) · [Cara superior](imagenes/cara-superior.png) · [Cara inferior](imagenes/cara-inferior.png)

## Conexiones

| | |
|---|---|
| J1 | USB-C |
| J2 | Altavoz izquierdo, pin 1 positivo |
| J3 | Altavoz derecho, pin 1 positivo |
| J4 | Micrófono: punta señal, anillo polarización, resto GND |

## Notas

Con altavoces de 32 Ω salen unos 49 mW por lado, y unos 24 mW con 64 Ω (calculado con los 1,25 V de la hoja de datos).

El volumen va con botones porque el chip espera pulsaciones. Una rueda necesitaría un microcontrolador aparte.

Los condensadores de salida son de 220 µF: el corte en graves queda en unos 23 Hz con 32 Ω.

## Falta

- Confirmar R5. La resistencia de 1,5 kΩ en D+ viene del circuito del CM108 original, y la hoja de datos del CM108AH no aclara si ya la trae dentro. Si es así, no se monta
- Medir el volumen máximo con los altavoces elegidos antes de ponérselos
- Comprobar que el CM108AH se consigue
- Copa, altavoces y gerbers
