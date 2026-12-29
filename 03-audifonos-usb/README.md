# Audífonos gaming USB-C (placa de audio)

Proyecto 3 del portafolio de periféricos. **Estado: rev. 0.1, esquemático y PCB diseñados, pendientes de revisión.** Aún no hay archivos de fabricación y nada se ha probado en hardware.

![Vista 3D](imagenes/vista-3d.png)

| Cara superior | Cara inferior |
|---|---|
| ![Cara superior](imagenes/cara-superior.png) | ![Cara inferior](imagenes/cara-inferior.png) |

Es la electrónica de unos audífonos estéreo con cable, de gama de entrada y diseño propio. Mide 54 × 47 mm, tiene 2 capas y va dentro de la copa izquierda.

## Qué incluye

- USB-C y audio estéreo de 16 bits, 48 kHz.
- Micrófono desmontable por jack de 3,5 mm.
- Botones laterales: volumen +, volumen − y silenciar micrófono.
- LED rojo de micrófono silenciado y LED verde de actividad USB.
- **Sin firmware:** el CM108AH es un dispositivo de audio USB estándar.

## Archivos

- `audifonos.kicad_pro`: proyecto; ábrelo con KiCad 10.
- `audifonos.kicad_sch` y `esquematico.pdf`: esquemático.
- `audifonos.kicad_pcb`: placa.
- `lista-de-materiales.csv`: piezas para **una** unidad.
- `audifonos.kicad_sym`, `audifonos.pretty` y `modelos-3d`: símbolo, huellas y modelos propios.

## Conexiones

| Conector | Va a |
|---|---|
| J1 | Cable USB-C al PC |
| J2 | Altavoz izquierdo (pin 1 = positivo) |
| J3 | Altavoz derecho, con el cable que cruza la diadema (pin 1 = positivo) |
| J4 | Micrófono: punta = señal, anillo 1 = polarización, resto = GND |

## Decisiones de diseño

- **CM108AH.** El circuito parte de la hoja de datos del CM108AH (Rev. 2.1) y del circuito de referencia del CM108 (v1.6), de C-Media.
- **Botones y no rueda.** Las entradas de volumen del chip esperan pulsaciones; una rueda necesitaría un microcontrolador.
- **Potencia.** Con los 1,25 V eficaces de la hoja de datos salen unos 49 mW por lado a 32 Ω y 24 mW a 64 Ω.
- **Graves.** Los condensadores de 220 µF cortan a unos 23 Hz con 32 Ω y a 11 Hz con 64 Ω.
- **Ruido.** Ferritas separadas para la entrada USB y la parte analógica, y masa casi continua en la cara inferior.
- **Capacidad en +5V.** 9,7 µF, bajo el límite USB de 10 µF.

## Comprobaciones

- ERC: 0 errores y 0 avisos.
- DRC: 0 errores, 0 avisos, 0 conexiones pendientes y 0 diferencias con el esquemático.

## Antes de fabricar

- **R5 (1,5 kΩ, D+):** viene del circuito de referencia del CM108. La hoja de datos del CM108AH no dice si el chip ya la incluye; hay que confirmarlo en el prototipo o con C-Media. Si la incluye, R5 no se monta.
- **Cristal:** los condensadores son de 15 pF por el cristal elegido; la referencia usa 20 pF con otro cristal.
- **Volumen máximo:** medir el nivel sonoro con los altavoces elegidos antes de usarlos, para proteger el oído.
- Comprobar que el chip se consigue y que el jack y los botones encajan en la copa. Imprimir la placa a escala 1:1 ayuda.
- Diseñar o adaptar la copa: el sonido depende sobre todo de los altavoces, el volumen de aire y las almohadillas.
