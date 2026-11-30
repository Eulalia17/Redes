# Actividad: Análisis técnico de dispositivos físicos de red

## **1- Inspección física e identificación**

### 1.1- Fabricante y modelo exacto

* Fabricante: Cisco Systems, Inc.
* Familia: Cisco Catalyst 2960-X Series.
* Modelo exacto (PID): `WS-C2960X-24PS-L` (visible en la etiqueta de código de barras superior trasera y en la etiqueta inferior del chasis).

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

### 1.2- Número de serie y revisión de hardware

* Revisión de hardware (VID): `V06` (figura junto al PID en la etiqueta trasera como `WS-C2960X-24PS-L V06`).
* Número de serie (S/N): En la etiqueta central trasera se distingue el prefijo `FCW...` (formato estándar de 11 caracteres de Cisco, por ejemplo `FCW2238...`), aunque la resolución de la foto trasera difumina los últimos dígitos.
*   Otros identificadores visibles en etiquetas:

    * Dirección MAC base: `7C:21:0D:62:82:00` (etiqueta inferior derecha de la parte trasera).
    * CLEI Code: `CMMZ200ARA`.
    * TAN (Top Assembly Number): `68-100472-04 D0` (etiqueta inferior izquierda).



### 1.3- Tipo de dispositivo y finalidad

* Tipo: Switch (conmutador) de red gestionable de Capa 2 con capacidades básicas de enrutamiento estático (licencia _LAN Base_).
* Finalidad: Interconectar equipos dentro de una red de área local (LAN) empresarial o de campus, segmentar el tráfico mediante VLANs, gestionar calidad de servicio (QoS) y suministrar alimentación eléctrica a través del cable de red (PoE+ / IEEE 802.3at, hasta 370 W totales) a dispositivos como puntos de acceso Wi-Fi, teléfonos IP o cámaras de videovigilancia. Además, permite apilamiento físico (_FlexStack-Plus_) de hasta 8 unidades.



### 1.4- Dimensiones y características físicas

* Dimensiones (Ancho × Profundidad × Alto): $$ $44,5\text{ cm} \times 36,8\text{ cm} \times 4,5\text{ cm}$ $$ ($$ $17,5'' \times 14,5'' \times 1,75''$ $$).
* Chasis: Carcasa metálica de acero en acabado gris oscuro/antracita en la parte superior y frontal, con base galvanizada plateada.
*   Conectividad frontal:

    * 24 puertos RJ-45 Gigabit Ethernet ($$ $10/100/1000\text{ Mbps}$ $$) con soporte PoE+ (distribuidos en dos bloques de 12 puertos).
    * 4 ranuras SFP de $$ $1\text{ Gbps}$ $$ para enlaces ascendentes (_uplinks_) de fibra óptica o cobre (dispuestas en dos columnas dobles a la derecha).
    * Puertos de gestión/consola (izquierda): Puerto de consola USB mini-Tipo B y dos puertos USB Tipo A para almacenamiento/configuración.


* Panel trasero:
  * Toma de corriente alterna (AC) estándar IEC C14 ($$ $100\text{--}240\text{ V}\sim$ $$, $$ $8\text{--}4\text{ A}$ $$, $$ $50\text{--}60\text{ Hz}$ $$).
  * Conector de alimentación redundante DC (RPS) de 20 pines ($$ $+12\text{ V} \text{ DC} @ 11,25\text{ A}$ $$, $$ $-53\text{ V} \text{ DC} @ 7,3\text{ A}$ $$) para sistemas como el _Cisco RPS 2300_.
  * Rejilla de ventilación con patrón de panal y tapa metálica extraíble en el lateral izquierdo para instalar el módulo de apilamiento _FlexStack-Plus_.
  * En la parte trasera izquierda también incluye el puerto de consola RJ-45 y el puerto Ethernet de gestión fuera de banda (`MGMT`).

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>



### 1.5- Peso y formato

* Peso: $$ $5,8\text{ kg}$ $$ ($$ $12,8\text{ lb}$ $$) sin embalaje.
* Formato: Montaje en rack de 19 pulgadas, ocupando 1U de altura. En las imágenes tiene instaladas las dos orejetas metálicas laterales (_rack-mount brackets_) con sus respectivos tornillos.

<figure><img src="../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>





### 1.6- Estado físico y antigüedad aproximada

* Estado físico: Bueno en general. El chasis no presenta abolladuras estructurales ni óxido; muestra únicamente roces superficiales leves en la tapa superior propios de su manipulación o instalación en armario rack. Las etiquetas reglamentarias y los puertos RJ-45 y SFP se conservan íntegros y limpios. Incluye una etiqueta adicional de _Fujitsu_ en la base, habitual cuando el equipo ha sido suministrado o mantenido a través de un integrador.
* Antigüedad aproximada: La serie Catalyst 2960-X se comercializó entre 2013 y 2021 (su fin de soporte oficial está fijado en octubre de 2027). Por el formato de la etiqueta trasera con códigos QR pequeños y la revisión de hardware `V06` (además del rango de serial `FCW22...`), esta unidad fue fabricada alrededor de 2018–2019 (aproximadamente 7–8 años de antigüedad).

<figure><img src="../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>



### 1.7- Indicadores luminosos (LED): qué representa cada uno

En el frontal (extremo izquierdo, junto al logotipo de Cisco y el botón _Mode_, además de los LEDs individuales sobre cada puerto) se encuentran los siguientes indicadores:

* LEDs de estado del sistema (bloque izquierdo):
  * `SYST` (Sistema): Apagado (sin corriente), verde fijo (funcionamiento normal), ámbar parpadeante/fijo (fallo en el POST o error de sistema).
  * `RPS` (Fuente redundante): Apagado (RPS no conectado/apagado), verde fijo (RPS listo), ámbar (RPS en espera o con fallo).
  * `STAT` (Estado de puerto — modo por defecto): Indica que los LEDs de cada puerto muestran actividad y enlace (verde fijo: enlace activo; verde parpadeante: tráfico; ámbar: bloqueado por STP o error).
  * `DUPLX` (Dúplex): Cuando se selecciona este modo, los LEDs de puerto en verde indican modo _Full-Duplex_ y apagados indican _Half-Duplex_.
  * `SPEED` (Velocidad): Indica la velocidad de cada puerto (apagado: $$ $10\text{ Mbps}$ $$; verde fijo: $$ $100\text{ Mbps}$ $$; verde parpadeante: $$ $1000\text{ Mbps}$ $$).
  * `POE` (Alimentación PoE+): Indica el estado de entrega eléctrica por puerto (verde fijo: entregando PoE; ámbar: fallo de PoE o presupuesto de $$ $370\text{ W}$ $$ excedido).
  * `STACK` (Apilamiento): Indica el estado de los miembros del _stack_ y de los enlaces _FlexStack_ si está apilado.
* LEDs de gestión (junto a los puertos de consola):
  * `CONSOLE` / `USB`: Indica qué puerto de consola está activo actualmente (el mini-USB frontal o el RJ-45 trasero).
  * `MGMT`: Indica enlace y actividad en el puerto de gestión Ethernet dedicado.
* LEDs individuales por puerto (triángulos amarillos/verdes junto a los RJ-45 y SFP): Muestran el estado individual de cada interfaz según el modo seleccionado (`STAT`, `SPEED`, `DUPLX` o `POE`).

<figure><img src="../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>



### 1.8- Botones, interruptores y elementos de control

* Botón `MODE` (panel frontal izquierdo): Es el único pulsador físico del equipo. Cumple dos funciones principales:
  1. Pulsación corta: Alterna cíclicamente la información que muestran los LEDs de los puertos entre _Status_ (`STAT`), _Duplex_ (`DUPLX`), _Speed_ (`SPEED`), _PoE_ (`POE`) y _Stack_ (`STACK`).
  2. Pulsación prolongada (durante el arranque o \~10 segundos): Permite iniciar el modo _Express Setup_ (configuración inicial rápida) o entrar en el modo de recuperación de contraseñas / cargador de arranque (_ROMMON_).
* Interruptor de encendido físico: No dispone de interruptor _On/Off_ en la parte trasera ni delantera; el equipo se enciende automáticamente en cuanto se conecta el cable de alimentación AC o la fuente redundante RPS.

<figure><img src="../../.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>



## **2- Análisis de interfaces y conexiones**

### 2.1- Inventario y clasificación de todos los puertos físicos

| Interfaz / Conector                             | Cantidad | Ubicación                     | Función / Categoría                                                     |
| ----------------------------------------------- | -------- | ----------------------------- | ----------------------------------------------------------------------- |
| Puertos Ethernet RJ-45 (Gi1/0/1 a Gi1/0/24)     | 24       | Frontal (centro-derecha)      | Acceso / Downlink (conexión de usuarios y dispositivos finales PoE+).   |
| Ranuras ópticas/cobre SFP (Gi1/0/25 a Gi1/0/28) | 4        | Frontal (extremo derecho)     | Enlace ascendente / Uplink hacia el núcleo (core) o distribución.       |
| Puerto de consola USB mini-Tipo B               | 1        | Frontal (extremo izquierdo)   | Administración local fuera de banda (acceso directo a CLI).             |
| Puertos USB Tipo A                              | 2        | Frontal (izquierda)           | Almacenamiento externo (copias de seguridad de IOS/configuración).      |
| Puerto de consola RJ-45 (RS-232)                | 1        | Posterior (extremo izquierdo) | Administración local fuera de banda (acceso directo a CLI).             |
| Puerto Ethernet de gestión (MGMT)               | 1        | Posterior (extremo izquierdo) | Administración remota dedicada fuera de banda (Out-of-Band).            |
| Bahía de módulo FlexStack-Plus                  | 1        | Posterior (lateral izquierdo) | Apilamiento físico (Stacking) (actualmente cubierta por tapa metálica). |
| Toma de corriente alterna IEC C14 (AC)          | 1        | Posterior (extremo derecho)   | Alimentación eléctrica principal del equipo.                            |
| Conector RPS de 20 pines (DC)                   | 1        | Posterior (centro-derecha)    | Alimentación eléctrica redundante de respaldo.                          |

### 2.2- Velocidades, estándares soportados y diferenciación de conectores

Puertos de acceso: RJ-45 (24 puertos)

* Tipo de conector: 8P8C (RJ-45) hembra apantallado, organizados en dos bloques de 12 puertos (numerados en vertical: 1-2, 3-4... hasta 23-24). En el interior se observa la placa hija vertical (_daughterboard_) encargada de la etapa de aislamiento magnético (transformadores de pulso) y control PoE de estos 24 puertos.
* Velocidades: $$ $10 / 100 / 1000\text{ Mbps}$ $$ con negociación automática (_Auto-Negotiation_) y detección automática de cruce de pares (_Auto-MDIX_), permitiendo usar cables directos o cruzados indistintamente.
* Estándares IEEE soportados:
  * `IEEE 802.3` (10BASE-T)
  * `IEEE 802.3u` (100BASE-TX)
  * `IEEE 802.3ab` (1000BASE-T)
  * `IEEE 802.3x` (Control de flujo)
  * `IEEE 802.3az` (Energy Efficient Ethernet - EEE)

Puertos de enlace ascendente: SFP vs. SFP+ (4 puertos)

* Tipo de conector: Jaulas metálicas SFP (Small Form-Factor Pluggable) dispuestas en dos columnas dobles a la derecha del frontal (visible internamente en la esquina inferior izquierda de las fotos internas).&#x20;
* Diferenciación crítica: Aunque en la serigrafía superior izquierda del chasis se lee el texto genérico de la gama (LAN BASE 1G UPLINK / 10G UPLINK), este modelo exacto (WS-C2960X-24PS-L) incorpora 4 puertos SFP estándar de $1\text{ Gbps}$, NO puertos SFP+ de $10\text{ Gbps}$ (reservados para los modelos terminados en -TD o -TS, como el 2960X-24TS-L).&#x20;
* Estándares soportados (según el transceptor SFP insertado):
  * Fibra multimodo: 1000BASE-SX (IEEE 802.3z)
  * Fibra monomodo: 1000BASE-LX/LH, 1000BASE-ZX
  * Cobre RJ-45: 1000BASE-T (mediante módulo SFP-GE-T)

### 2.3- Puertos USB y de Consola

* Consola USB mini-Tipo B (frontal): Utiliza un controlador UART-a-USB interno para emular un puerto serie virtual COM en el PC del administrador ($$ $9600\text{ baudios}$ $$, 8 bits de datos, sin paridad, 1 bit de parada, sin control de flujo).
* Consola RJ-45 (trasero): Interfaz serie asíncrona bajo estándar RS-232 (EIA/TIA-232) que requiere un cable _rollover_ (azul plano de Cisco) conectado a un puerto serie DB9 o adaptador USB-Serie. _Importante:_ Solo puede estar activo un puerto de consola a la vez (tiene prioridad el mini-USB frontal cuando se conecta).
* Puertos USB Tipo A (2 unidades frontales): Soportan el estándar USB 2.0 (hasta $$ $480\text{ Mbps}$ $$) para conectar memorias flash externas (formateadas en FAT32) destinadas a actualizar imágenes Cisco IOS, guardar copias de seguridad de la configuración (`running-config` / `startup-config`) o almacenar registros (_logs_).

### 2.4- Conexiones de alimentación eléctrica (externa e interna)

Entrada Principal AC (Red eléctrica):

* Conector: Toma macho IEC 60320 C14 de 3 polos (Fase, Neutro, Tierra).
* Especificaciones eléctricas: Rango universal autorregulable de $$ $100\text{--}240\text{ V}\sim$ $$ (AC), $$ $8\text{--}4\text{ A}$ $$, $$ $50\text{--}60\text{ Hz}$ $$.
* Fuente interna observada: En las imágenes internas se aprecia la fuente de alimentación conmutada interna fabricada por Lite-On (`MODEL: 341-0526-02 REV A0`, `SN: LIT23252MFA`, `LITEON REV: 06`), que convierte la corriente alterna de entrada en dos líneas de corriente continua hacia la placa base mediante un mazo de cables multipin: una línea lógica de $$ $+12\text{ V}$ $$ para la electrónica del switch y una línea aislada de $$ $-53\text{ V}$ $$ dedicada exclusivamente a alimentar los circuitos PoE+.

Entrada Redundante DC (RPS - _Redundant Power System_):

* Conector: Toma hembra blanca de 20 pines (2 filas de 10 pines) con tornillos laterales de fijación.
* Especificaciones eléctricas: Admite entrada directa en corriente continua de $$ $+12\text{ V DC} @ 11,25\text{ A}$ $$ y $$ $-53\text{ V DC} @ 7,3\text{ A}$ $$ desde una unidad externa _Cisco RPS 2300_, garantizando continuidad eléctrica instantánea sin corte si falla la fuente interna Lite-On.

### 2.5- Soporte PoE (_Power over Ethernet_) y estándares

* ¿Dispone de PoE?: Sí. La letra `P` en el código de modelo (`WS-C2960X-24PS-L`) y la serigrafía frontal (`PoE+ 370W`) confirman que los 24 puertos RJ-45 suministran energía eléctrica simultáneamente por el cable de par trenzado.
* Estándares soportados:
  * IEEE 802.3af (PoE): Entrega hasta $$ $15,4\text{ W}$ $$ por puerto en el PSE (equipo suministrador).
  * IEEE 802.3at (PoE+): Entrega hasta $$ $30\text{ W}$ $$ por puerto.
  * Cisco Pre-standard PoE: Compatibilidad retroactiva con dispositivos antiguos de Cisco anteriores al estándar 802.3af.
* Presupuesto de potencia (_PoE Budget_): Dispone de $$ $370\text{ W}$ $$ totales disponibles para repartir entre los 24 puertos (por ejemplo, permite alimentar simultáneamente 24 dispositivos PoE de $$ $15,4\text{ W}$ $$ o hasta 12 dispositivos PoE+ a máxima potencia de $$ $30\text{ W}$ $$).

### 2.6- Puertos dedicados de administración (_Out-of-Band Management_)

Además de la administración _In-Band_ (a través de interfaces virtuales VLAN/SVI en los puertos frontales mediante SSH/Telnet/HTTPS/SNMP), el equipo dispone de interfaces físicas aisladas del plano de datos:

1. Puerto Ethernet `MGMT` (10/100BASE-TX RJ-45 en el panel trasero): Interfaz de red dedicada exclusivamente a la gestión fuera de banda. Pertenece a una instancia de enrutamiento separada (`Fa0` o `Gi0/0` según versión de IOS) que no conmuta tráfico de usuarios, permitiendo administrar el switch por SSH o SNMP incluso si todos los puertos frontales están caídos o saturados.
2. Puertos de consola física (Mini-USB frontal y RJ-45 trasero): Permiten el acceso directo a la interfaz de línea de comandos (CLI) para la configuración inicial (_Day-0_), diagnóstico de arranque o recuperación ante pérdida de conectividad IP.

### 2.7- Posibilidades de conexión con otros dispositivos (Topología)

Este switch está diseñado para operar en la capa de acceso de una arquitectura jerárquica de red, ofreciendo las siguientes interconexiones:

* Hacia dispositivos finales (Downlinks RJ-45): Conexión directa de ordenadores de sobremesa, servidores locales e impresoras de red a $$ $1\text{ Gbps}$ $$, así como alimentación y datos por un único cable UTP (Cat5e/Cat6) hacia puntos de acceso Wi-Fi empresariales (Cisco Aironet/Catalyst), teléfonos VoIP y cámaras IP PTZ gracias a PoE+.
* Hacia switches de distribución o routers de borde (Uplinks SFP): Mediante los 4 puertos SFP de $$ $1\text{ Gbps}$ $$ se pueden crear enlaces de fibra óptica de larga distancia hacia el cuarto de comunicaciones principal, pudiendo agrupar varios enlaces mediante EtherChannel (`LACP` / `PAgP`) para aumentar el ancho de banda agregado (hasta $$ $4\text{ Gbps}$ $$ full-duplex) y proporcionar redundancia frente a cortes de fibra.
* Apilamiento físico con otros switches Catalyst 2960-X: Retirando la tapa trasera izquierda e instalando un módulo Cisco FlexStack-Plus (`C2960X-STACK`), es posible interconectar en anillo hasta 8 switches de la familia 2960-X con un ancho de banda de apilamiento de $$ $80\text{ Gbps}$ $$, gestionándolos como una única unidad lógica con una sola dirección IP.

<figure><img src="../../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

**Evidencia obligatoria:** fotografías del frontal y de la parte posterior, con los puertos identificados y etiquetados.

<figure><img src="../../.gitbook/assets/image (162).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (163).png" alt=""><figcaption></figcaption></figure>
