---
icon: chart-fft
---

# Actividad: Análisis técnico de dispositivos físicos de red

## **Index**

**1-Inspección física e identificación**

**1.1-** Fabricante y modelo exacto.

**1.2-** Número de serie y revisión de hardware (si procede).

**1.3-** Tipo de dispositivo y finalidad.

**1.4-** Dimensiones y características físicas.

**1.5-** Peso y formato (rack, sobremesa, industrial, etc.).

**1.6-** Estado físico y antigüedad aproximada, si puede determinarse.

**1.7-** Indicadores luminosos (LED): qué representa cada uno.

**1.8-** Botones, interruptores y elementos de control.

2- **Análisis de interfaces y conexiones**

2.1- Identificar todos los puertos físicos.

2.2- Clasificar los puertos según su función.

2.3- Identificar velocidades y estándares soportados.

2.4- Diferenciar puertos Ethernet RJ45, SFP, SFP+, consola, USB, etc.

2.5- Identificar conexiones de alimentación.

2.6- Comprobar si dispone de PoE y qué estándar utiliza.

2.7- Analizar las posibilidades de conexión con otros dispositivos.

3- **Análisis del hardware interno**

3.1- Componentes identificados en el interior del chasis.

3.2- Foto con etiquetas del analisis de hardware.

4- **Análisis técnico y prestaciones**

5- **Análisis funcional**

5.1- ¿Qué función desempeña?

5.2- ¿En qué capa del modelo OSI trabaja?

5.3- ¿Qué direcciones o información utiliza para tomar decisiones?

5.4- ¿Qué protocolos implementa?

5.5- ¿Cómo procesa los paquetes o tramas?

5.6- ¿Cómo se administra?

5.7- ¿Qué sucede si falla?

6- **Análisis de configuración y administración**

6.1- Acceso al dispositivo

6.2- Identificación del sistema operativo / firmware.

6.3- Examen de la configuración inicial y en ejecución.

6.4- Consulta de interfaces disponibles.

6.5- Identificación de la configuración IP de administración.

6.6- Consulta de tablas MAC, ARP y enrutamiento.

6.7- Identificación de usuarios y mecanismos de autenticación (sin revelar credenciales).

6.8- Actualización en una infraestructura real (Propuesta empresial).

7- **Integración en una infraestructura real**

**7.1- ¿Dónde lo instalaríamos?**

**7.2-¿**&#x43;on qué otros dispositivos lo conectaría?

**7.3- ¿**&#x51;ué función tendría dentro de la topología?

**7.4- ¿**&#x51;ué configuración sería necesaria?

**7.5- ¿**&#x51;ué problemas podría resolver?

**7.6- ¿**&#x51;ué limitaciones tendría?

**7.7- ¿**&#x43;on qué dispositivo actual lo sustituiría y por qué?

## **1- Inspección física e identificación**

### 1.1- Fabricante y modelo exacto

* Fabricante: Cisco Systems, Inc.
* Familia: Cisco Catalyst 2960-X Series.
* Modelo exacto (PID): `WS-C2960X-24PS-L` (visible en la etiqueta de código de barras superior trasera y en la etiqueta inferior del chasis).

<figure><img src="../../.gitbook/assets/image (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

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

* Dimensiones (Ancho × Profundidad × Alto)
  * &#x20;$$44,5\text{ cm} \times 36,8\text{ cm} \times 4,5\text{ cm}$$ ($$17,5'' \times 14,5'' \times 1,75''$$).
* Chasis: Carcasa metálica de acero en acabado gris oscuro/antracita en la parte superior y frontal, con base galvanizada plateada.
*   Conectividad frontal:

    * 24 puertos RJ-45 Gigabit Ethernet ($$10/100/1000\text{ Mbps}$$) con soporte PoE+ (distribuidos en dos bloques de 12 puertos).
    * 4 ranuras SFP de ($$1\text{ Gbps}$$)para enlaces ascendentes (_uplinks_) de fibra óptica o cobre (dispuestas en dos columnas dobles a la derecha).
    * Puertos de gestión/consola (izquierda): Puerto de consola USB mini-Tipo B y dos puertos USB Tipo A para almacenamiento/configuración.


* Panel trasero:
  * Toma de corriente alterna (AC) estándar IEC C14 ($$100\text{--}240\text{ V}\sim$$, $$8\text{--}4\text{ A}$$, $$50\text{--}60\text{ Hz}$$).
  * Conector de alimentación redundante DC (RPS) de 20 pines ($$+12\text{ V} \text{ DC} @ 11,25\text{ A}$$, $$-53\text{ V} \text{ DC} @ 7,3\text{ A}$$) para sistemas como el _Cisco RPS 2300_.
  * Rejilla de ventilación con patrón de panal y tapa metálica extraíble en el lateral izquierdo para instalar el módulo de apilamiento _FlexStack-Plus_.
  * En la parte trasera izquierda también incluye el puerto de consola RJ-45 y el puerto Ethernet de gestión fuera de banda (`MGMT`).

<figure><img src="../../.gitbook/assets/image (3) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (4) (1) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (5) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>



### 1.5- Peso y formato

* Peso: $$5,8\text{ kg}$$ ($$12,8\text{ lb}$$) sin embalaje.
* Formato: Montaje en rack de 19 pulgadas, ocupando 1U de altura. En las imágenes tiene instaladas las dos orejetas metálicas laterales (_rack-mount brackets_) con sus respectivos tornillos.

<figure><img src="../../.gitbook/assets/image (7) (1).png" alt=""><figcaption></figcaption></figure>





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
  * `SPEED` (Velocidad): Indica la velocidad de cada puerto (apagado: $$10\text{ Mbps}$$; verde fijo: $$100\text{ Mbps}$$; verde parpadeante: $$1000\text{ Mbps}$$).
  * `POE` (Alimentación PoE+): Indica el estado de entrega eléctrica por puerto (verde fijo: entregando PoE; ámbar: fallo de PoE o presupuesto de $$370\text{ W}$$ excedido).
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
* Velocidades: $$10 / 100 / 1000\text{ Mbps}$$ con negociación automática (_Auto-Negotiation_) y detección automática de cruce de pares (_Auto-MDIX_), permitiendo usar cables directos o cruzados indistintamente.
* Estándares IEEE soportados:
  * `IEEE 802.3` (10BASE-T)
  * `IEEE 802.3u` (100BASE-TX)
  * `IEEE 802.3ab` (1000BASE-T)
  * `IEEE 802.3x` (Control de flujo)
  * `IEEE 802.3az` (Energy Efficient Ethernet - EEE)

Puertos de enlace ascendente: SFP vs. SFP+ (4 puertos)

* Tipo de conector: Jaulas metálicas SFP (Small Form-Factor Pluggable) dispuestas en dos columnas dobles a la derecha del frontal (visible internamente en la esquina inferior izquierda de las fotos internas).&#x20;
* Diferenciación crítica: Aunque en la serigrafía superior izquierda del chasis se lee el texto genérico de la gama (LAN BASE 1G UPLINK / 10G UPLINK), este modelo exacto (WS-C2960X-24PS-L) incorpora 4 puertos SFP estándar de 1\text{ Gbps}, NO puertos SFP+ de 10\text{ Gbps} (reservados para los modelos terminados en -TD o -TS, como el 2960X-24TS-L).&#x20;
* Estándares soportados (según el transceptor SFP insertado):
  * Fibra multimodo: 1000BASE-SX (IEEE 802.3z)
  * Fibra monomodo: 1000BASE-LX/LH, 1000BASE-ZX
  * Cobre RJ-45: 1000BASE-T (mediante módulo SFP-GE-T)

### 2.3- Puertos USB y de Consola

* Consola USB mini-Tipo B (frontal): Utiliza un controlador UART-a-USB interno para emular un puerto serie virtual COM en el PC del administrador ($$9600\text{ baudios}$$, 8 bits de datos, sin paridad, 1 bit de parada, sin control de flujo).
* Consola RJ-45 (trasero): Interfaz serie asíncrona bajo estándar RS-232 (EIA/TIA-232) que requiere un cable _rollover_ (azul plano de Cisco) conectado a un puerto serie DB9 o adaptador USB-Serie. _Importante:_ Solo puede estar activo un puerto de consola a la vez (tiene prioridad el mini-USB frontal cuando se conecta).
* Puertos USB Tipo A (2 unidades frontales): Soportan el estándar USB 2.0 (hasta $$480\text{ Mbps}$$) para conectar memorias flash externas (formateadas en FAT32) destinadas a actualizar imágenes Cisco IOS, guardar copias de seguridad de la configuración (`running-config` / `startup-config`) o almacenar registros (_logs_).

### 2.4- Conexiones de alimentación eléctrica (externa e interna)

Entrada Principal AC (Red eléctrica):

* Conector: Toma macho IEC 60320 C14 de 3 polos (Fase, Neutro, Tierra).
* Especificaciones eléctricas: Rango universal autorregulable de $$100\text{--}240\text{ V}\sim$$ (AC), $$8\text{--}4\text{ A}$$, $$50\text{--}60\text{ Hz}$$.
* Fuente interna observada: En las imágenes internas se aprecia la fuente de alimentación conmutada interna fabricada por Lite-On (`MODEL: 341-0526-02 REV A0`, `SN: LIT23252MFA`, `LITEON REV: 06`), que convierte la corriente alterna de entrada en dos líneas de corriente continua hacia la placa base mediante un mazo de cables multipin: una línea lógica de $$+12\text{ V}$$ para la electrónica del switch y una línea aislada de $$-53\text{ V}$$ dedicada exclusivamente a alimentar los circuitos PoE+.

Entrada Redundante DC (RPS - _Redundant Power System_):

* Conector: Toma hembra blanca de 20 pines (2 filas de 10 pines) con tornillos laterales de fijación.
* Especificaciones eléctricas: Admite entrada directa en corriente continua de $$+12\text{ V DC} @ 11,25\text{ A}$$ y $$-53\text{ V DC} @ 7,3\text{ A}$$ desde una unidad externa _Cisco RPS 2300_, garantizando continuidad eléctrica instantánea sin corte si falla la fuente interna Lite-On.

### 2.5- Soporte PoE (_Power over Ethernet_) y estándares

* ¿Dispone de PoE?: Sí. La letra `P` en el código de modelo (`WS-C2960X-24PS-L`) y la serigrafía frontal (`PoE+ 370W`) confirman que los 24 puertos RJ-45 suministran energía eléctrica simultáneamente por el cable de par trenzado.
* Estándares soportados:
  * IEEE 802.3af (PoE): Entrega hasta $$15,4\text{ W}$$ por puerto en el PSE (equipo suministrador).
  * IEEE 802.3at (PoE+): Entrega hasta $$30\text{ W}$$ por puerto.
  * Cisco Pre-standard PoE: Compatibilidad retroactiva con dispositivos antiguos de Cisco anteriores al estándar 802.3af.
* Presupuesto de potencia (_PoE Budget_): Dispone de $$370\text{ W}$$ totales disponibles para repartir entre los 24 puertos (por ejemplo, permite alimentar simultáneamente 24 dispositivos PoE de $$15,4\text{ W}$$ o hasta 12 dispositivos PoE+ a máxima potencia de $$30\text{ W}$$).

### 2.6- Puertos dedicados de administración (_Out-of-Band Management_)

Además de la administración _In-Band_ (a través de interfaces virtuales VLAN/SVI en los puertos frontales mediante SSH/Telnet/HTTPS/SNMP), el equipo dispone de interfaces físicas aisladas del plano de datos:

1. Puerto Ethernet `MGMT` (10/100BASE-TX RJ-45 en el panel trasero): Interfaz de red dedicada exclusivamente a la gestión fuera de banda. Pertenece a una instancia de enrutamiento separada (`Fa0` o `Gi0/0` según versión de IOS) que no conmuta tráfico de usuarios, permitiendo administrar el switch por SSH o SNMP incluso si todos los puertos frontales están caídos o saturados.
2. Puertos de consola física (Mini-USB frontal y RJ-45 trasero): Permiten el acceso directo a la interfaz de línea de comandos (CLI) para la configuración inicial (_Day-0_), diagnóstico de arranque o recuperación ante pérdida de conectividad IP.

### 2.7- Posibilidades de conexión con otros dispositivos (Topología)

Este switch está diseñado para operar en la capa de acceso de una arquitectura jerárquica de red, ofreciendo las siguientes interconexiones:

* Hacia dispositivos finales (Downlinks RJ-45): Conexión directa de ordenadores de sobremesa, servidores locales e impresoras de red a $$1\text{ Gbps}$$, así como alimentación y datos por un único cable UTP (Cat5e/Cat6) hacia puntos de acceso Wi-Fi empresariales (Cisco Aironet/Catalyst), teléfonos VoIP y cámaras IP PTZ gracias a PoE+.
* Hacia switches de distribución o routers de borde (Uplinks SFP): Mediante los 4 puertos SFP de $$1\text{ Gbps}$$ se pueden crear enlaces de fibra óptica de larga distancia hacia el cuarto de comunicaciones principal, pudiendo agrupar varios enlaces mediante EtherChannel (`LACP` / `PAgP`) para aumentar el ancho de banda agregado (hasta $$4\text{ Gbps}$$ full-duplex) y proporcionar redundancia frente a cortes de fibra.
* Apilamiento físico con otros switches Catalyst 2960-X: Retirando la tapa trasera izquierda e instalando un módulo Cisco FlexStack-Plus (`C2960X-STACK`), es posible interconectar en anillo hasta 8 switches de la familia 2960-X con un ancho de banda de apilamiento de $$80\text{ Gbps}$$, gestionándolos como una única unidad lógica con una sola dirección IP.

<figure><img src="../../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

**Evidencia obligatoria:** fotografías del frontal y de la parte posterior, con los puertos identificados y etiquetados.

<figure><img src="../../.gitbook/assets/image (164).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (165).png" alt=""><figcaption></figcaption></figure>



## 3- Análisis del hardware interno

{% hint style="info" icon="shield-keyhole" %}
_Nota de seguridad cumplida: inspección realizada con el equipo totalmente desconectado de la red eléctrica AC y sin manipular los condensadores primarios de la fuente_
{% endhint %}

### 3.1- Componentes identificados en el interior del chasis

* Placa base (_Mainboard / PCB_): Placa de circuito impreso multicapa de color verde fabricada por Cisco (`P/N: 73-15694-07 B0`, `S/N: FOC23382GW1`), que integra el plano de control, el plano de conmutación y la lógica de gestión. Se acompaña de una placa hija vertical (_daughterboard_) situada tras los puertos frontales que aloja los transformadores de aislamiento magnético y controladores PoE de los 24 puertos RJ-45.
* CPU y Procesador de red (ASIC):
  * CPU de control (Plano de control): Procesador AppliedMicro (APM) APM86392 de arquitectura PowerPC de doble núcleo a $$600\text{ MHz}$$ (encapsulado plateado cuadrado en la zona central derecha). Se encarga de ejecutar Cisco IOS, el árbol de expansión (STP), SSH, SNMP y los protocolos de gestión.
  * ASIC de conmutación (Plano de datos): Chip Cisco Doppler (situado bajo el disipador negro de aletas en la parte inferior izquierda de la placa), encargado de conmutar tramas a velocidad de cable (_wire-speed_) por hardware.
* Memoria RAM y Memoria Flash:
  * Memoria RAM: $$512\text{ MB}$$ de memoria DRAM DDR3 repartida en los chips rectangulares negros situados junto al procesador AppliedMicro (almacena la `running-config`, las tablas MAC/ARP y los buffers de paquetes).
  * Memoria Flash: $$128\text{ MB}$$ de memoria Flash NAND no volátil integrada en placa (almacena la imagen del sistema operativo Cisco IOS, el archivo `vlan.dat` y la `startup-config`).
  * Pila CMOS: Batería de litio tipo botón Renata CR2032 de 3V para mantener el reloj en tiempo real (RTC) del sistema.
* Fuente de alimentación interna: Módulo conmutado AC/DC fabricado por Lite-On (`MODEL: 341-0526-02 REV A0`, `SN: LIT23252MFA`) ubicado en el cuadrante trasero derecho, cubierto parcialmente por un aislante dieléctrico negro. Convierte los $$100\text{--}240\text{ V}$$ AC en dos salidas DC enviadas a la placa base: $$+12\text{ V}$$ (lógica) y $$-53\text{ V}$$ (alimentación PoE+).
* Refrigeración y ventilación:
  * Ventilador: Un único ventilador centrífugo tipo turbina (_blower_) negro en la parte trasera izquierda que aspira aire fresco desde el frontal y las rejillas laterales y lo expulsa hacia fuera a través de la rejilla trasera en forma de panal (flujo _front-to-back_).
  * Disipador: Disipador pasivo de aluminio anodizado negro con aletas verticales montado sobre el ASIC de conmutación principal.
* Módulos sustituibles y elementos de redundancia:
  * _Sustituibles en campo (FRU):_ El módulo de apilamiento Cisco FlexStack-Plus (ranura trasera izquierda) y los 4 transceptores ópticos/cobre SFP frontales son intercambiables en caliente (_hot-swappable_). La fuente de alimentación interna y el ventilador son fijos (no modulares), aunque reemplazables a nivel de servicio técnico.
  * _Redundancia interna/externa:_ Soporte para fuente de alimentación externa redundante mediante el conector RPS de 20 pines conectado directamente a la etapa de distribución eléctrica de la placa.

### 3.2- Foto con etiquetas del analisis de hardware.

<figure><img src="../../.gitbook/assets/image (166).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (167).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (168).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (169).png" alt=""><figcaption></figcaption></figure>



## 4- Análisis técnico y prestaciones (Documentación oficial Cisco)

| **Parámetro**                          | **Valor / Especificación (WS-C2960X-24PS-L)**                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Capacidad de switching                 | $$216\text{ Gbps}$$ (capacidad total del plano trasero de conmutación).                                                                                                                                                                                                                                                                                                                                                                                      |
| Throughput (ancho de banda de reenvío) | $$108\text{ Gbps}$$ (conmutación bidireccional simultánea a velocidad de cable).                                                                                                                                                                                                                                                                                                                                                                             |
| Forwarding rate (tasa de reenvío)      | $$71,4\text{ Mpps}$$ (millones de paquetes por segundo con tramas de 64 bytes).                                                                                                                                                                                                                                                                                                                                                                              |
| Tabla MAC                              | Hasta $$16.000$$ direcciones MAC unicast dinámicas/estáticas.                                                                                                                                                                                                                                                                                                                                                                                                |
| VLAN                                   | Hasta $$1.023$$ VLANs activas simultáneamente (rango completo de IDs de VLAN `1` a `4094` según estándar IEEE 802.1Q).                                                                                                                                                                                                                                                                                                                                       |
| Routing (Enrutamiento)                 | Enrutamiento estático IPv4 e IPv6 (hasta 16 rutas estáticas y hasta 1.024 entradas de host/rutas conectadas gracias a la licencia _LAN Base_). _No soporta protocolos dinámicos como OSPF, EIGRP o BGP (reservados a la licencia IP Lite)._                                                                                                                                                                                                                  |
| PoE                                    | PoE (IEEE 802.3af) hasta $$15,4\text{ W}$$/puerto y PoE+ (IEEE 802.3at) hasta $$30\text{ W}$$/puerto. Presupuesto total disponible: $$370\text{ W}$$.                                                                                                                                                                                                                                                                                                        |
| Gestión                                | CLI (por consola RJ-45, Mini-USB, Telnet o SSHv2), Interfaz Web (_Cisco Device Manager_ vía HTTP/HTTPS), SNMP (v1, v2c y v3), RMON, NetFlow Lite, Cisco Prime Infrastructure y CDP / LLDP.                                                                                                                                                                                                                                                                   |
| Seguridad                              | Port Security (límite y filtrado por MAC), IEEE 802.1X (autenticación RADIUS), DHCP Snooping, Dynamic ARP Inspection (DAI), IP Source Guard, ACLs (estándar, extendidas basadas en IP y MAC), Private VLAN Edge y BPDU Guard / Root Guard.                                                                                                                                                                                                                   |
| Redundancia                            | <p>Alimentación: Soporte para fuente externa redundante <em>Cisco RPS 2300</em>.</p><p><br></p><p>Enlaces: Agregación de enlaces EtherChannel (LACP <code>802.3ad</code> y PAgP) de hasta 8 puertos por grupo.</p><p><br></p><p>Topología/Capa 2: RSTP (<code>802.1w</code>), MSTP (<code>802.1s</code>), PVST+ / Rapid PVST+ y Flex Links.</p><p><br></p><p>Hardware: Apilamiento FlexStack-Plus (hasta 8 switches en anillo con failover sub-segundo).</p> |



## 5- Análisis funcional en una red real

### 5.1- ¿Qué función desempeña?

Actúa como switch de capa de acceso en una red empresarial o de campus. Su misión es conectar directamente los equipos finales de los usuarios (ordenadores, teléfonos IP, puntos de acceso Wi-Fi, impresoras y cámaras) y concentrar su tráfico hacia la capa de distribución o núcleo (_core_).

### 5.2- ¿En qué capa del modelo OSI trabaja?

Trabaja principalmente en la Capa 2 (Enlace de Datos) conmutando tramas Ethernet, aunque posee capacidades básicas de Capa 3 (Red) para enrutamiento estático entre VLANs (SVIs) y filtrado mediante listas de control de acceso (ACLs) basadas en IP y puertos TCP/UDP (Capa 4).

### 5.3- ¿Qué direcciones o información utiliza para tomar decisiones?

* En Capa 2, inspecciona la dirección MAC de origen y destino y el identificador de VLAN (etiqueta IEEE 802.1Q) en la cabecera de la trama.
* Para políticas de seguridad y QoS, examina direcciones IPv4/IPv6, marcas DSCP/CoS y puertos TCP/UDP.

### 5.4- ¿Qué protocolos implementa?

Ethernet (`802.3`), VLAN Trunking (`802.1Q`), Spanning Tree (`STP`, `RSTP`, `MSTP`, `Rapid PVST+`), agregación de enlaces (`LACP 802.3ad`, `PAgP`), descubrimiento de vecinos (`CDP`, `LLDP`), alimentación (`IEEE 802.3af/at`), autenticación (`802.1X`, `RADIUS`, `TACACS+`), gestión (`SSH`, `SNMPv3`, `NTP`, `Syslog`, `DHCP Snooping`).

### 5.5- ¿Cómo procesa los paquetes o tramas?

Al entrar una trama por un puerto, el ASIC _Doppler_ lee la MAC de origen y la registra junto al puerto y la VLAN en la tabla CAM (_MAC Address Table_), reiniciando su temporizador de expiración (_aging time_, 300 s por defecto).

A continuación, busca la MAC de destino dentro de esa misma VLAN:

* Unicast conocido: Si la MAC está en la tabla, reenvía la trama _únicamente_ por el puerto de salida correspondiente mediante conmutación _store-and-forward_ (verificando previamente el CRC/FCS para descartar tramas corruptas).
* Unicast desconocido, Broadcast (`FF:FF:FF:FF:FF:FF`) o Multicast: Inunda (_flooding_) la trama por todos los puertos activos que pertenezcan a esa misma VLAN, excepto por el puerto de entrada.

### 5.6- ¿Cómo se administra?

De forma local mediante cable de consola (CLI en Cisco IOS) o de forma remota a través de la red usando SSHv2 (recomendado), interfaz web HTTPS o plataformas centralizadas mediante SNMPv3.

### 5.7-¿Qué sucede si falla?:

* Si se opera como unidad aislada y falla su fuente interna (sin RPS conectado) o su placa base, todos los usuarios y dispositivos PoE+ conectados a sus 24 puertos pierden conectividad y alimentación eléctrica de inmediato. Si existen enlaces redundantes hacia el switch superior, los protocolos RSTP o LACP convergen en menos de un segundo para redirigir el resto del tráfico de la red.
* Si está integrado en una pila FlexStack-Plus, los demás switches del _stack_ siguen operando sin interrupción mientras se sustituye la unidad averiada.



## 6- Análisis de configuración y administración (Procedimiento y comandos IOS)

{% hint style="info" icon="chart-fft" %}
(Nota: Dado que el equipo se encuentra desmontado sobre la mesa de laboratorio sin corriente, se documentan los procedimientos estándar de Cisco IOS para este modelo exacto).
{% endhint %}

### 6.1- Acceso al dispositivo:

* Consola física: Conexión mediante cable USB Mini-B o cable consola RJ-45 (RS-232) usando un terminal (PuTTY / TeraTerm) configurado a `9600 baudios`, `8` bits de datos, paridad `Ninguna`, `1` bit de parada, control de flujo `Ninguno` (`9600 8N1`).
* Acceso remoto: Mediante cliente SSH (`ssh -l admin <IP_GESTION>`) una vez configuradas las claves RSA (`crypto key generate rsa`) y el transporte seguro en las líneas VTY (`transport input ssh`).

### 6.2- Identificación del sistema operativo / firmware:

* Comando: `show version`
* Muestra la versión exacta de Cisco IOS (por ejemplo, `15.2(7)E...` universal `c2960x-universalk9-mz`), el tiempo de actividad (_uptime_), la revisión de hardware (`V06`), la imagen cargada desde `flash:` y el registro de configuración (`0xF`).

### 6.3- Examen de la configuración inicial y en ejecución:

* Comandos: `show running-config` (configuración activa en RAM) y `show startup-config` (configuración guardada en NVRAM/Flash).

### 6.4- Consulta de interfaces disponibles:

* Comandos: `show ip interface brief` (resumen de estado físico/protocolo de `GigabitEthernet1/0/1` a `1/0/28` y `Vlan1`), `show interfaces status` (muestra velocidad, dúplex, VLAN asignada y tipo de transceptor) y `show power inline` (estado y consumo en vatios de cada puerto PoE+).

### 6.5- Identificación de la configuración IP de administración:

* Se revisa la interfaz virtual de gestión (SVI, habitualmente una VLAN dedicada de administración como `interface Vlan99` o `Vlan1`) o el puerto dedicado `FastEthernet0` (`MGMT`) mediante `show running-config interface vlan <id>` y `show ip default-gateway`.

### 6.6- Consulta de tablas MAC, ARP y enrutamiento:

* Tabla MAC: `show mac address-table` (muestra las direcciones MAC aprendidas, su VLAN y el puerto físico asociado).
* Tabla ARP: `show ip arp` (resolución IP-a-MAC para el tráfico de gestión y enrutamiento estático).
* Tabla de enrutamiento: `show ip route` (muestra las redes directamente conectadas y las rutas estáticas configuradas con `ip route`).

### 6.7- Identificación de usuarios y mecanismos de autenticación (sin revelar credenciales):

* En `show running-config` se comprueban las líneas `username <usuario> privilege 15 secret 5/8/9 ...` (contraseñas cifradas mediante MD5 o SHA-256/PBKDF2), la activación de `aaa new-model` y la integración con servidores externos mediante `radius server` o `tacacs server`.

### 6.8- Actualización del firmware (Cisco IOS):

* Método 1 (Por red vía TFTP/SCP/HTTP): Copiar el nuevo archivo `.bin` a la memoria flash (`copy tftp: flash:` o `archive download-sw /overwrite tftp://...`), verificar la integridad con `verify /md5 flash:<imagen.bin>`, establecer la variable de arranque con `boot system flash:<imagen.bin>`, guardar con `write memory` y reiniciar (`reload`).
* Método 2 (Local mediante puerto USB frontal): Conectar una memoria USB formateada en FAT32 con el archivo `.bin` en uno de los dos puertos frontales y ejecutar `copy usbflash0:<imagen.bin> flash:`.

## 7- Integración en una infraestructura real (Propuesta empresarial)

### 7.1- ¿Dónde lo instalaríamos?:

* En el armario de telecomunicaciones (IDF / cuarto de planta) de una oficina corporativa, centro educativo o clínica de tamaño medio (entre 20 y 45 puestos por planta), montado en un rack estándar de 19 pulgadas (1U).

### 7.2- ¿Con qué otros dispositivos lo conectaríamos?:

* Hacia arriba (Uplink): Mediante 2 de sus puertos ópticos SFP ($$1\text{ Gbps}$$) usando fibra multimodo OM3/OM4 hacia el switch de distribución o núcleo (Core) de la empresa.
* Hacia abajo (Downlink): Conectaría directamente hasta 24 dispositivos de planta, aprovechando su presupuesto de $$370\text{ W}$$ PoE+ para alimentar puntos de acceso Wi-Fi 6 empresariales, teléfonos IP en los escritorios (encadenando el PC de cada empleado al puerto passthrough del teléfono IP) y cámaras de videovigilancia IP en pasillos y accesos.

### 7.3- ¿Qué función tendría dentro de la topología?:

* Desempeñaría el rol de Switch de Acceso PoE+ con segmentación de tráfico por VLAN, aislando en redes lógicas independientes el tráfico de empleados (VLAN Datos), telefonía (VLAN Voz con prioridad QoS), invitados Wi-Fi (VLAN Invitados) y administración (VLAN Gestión).

### 7.4- ¿Qué configuración sería necesaria?:

1. Creación de VLANs (`10 Datos`, `20 Voz`, `30 WiFi-Invitados`, `99 Gestion`) y configuración de enlaces troncales `802.1Q` en los puertos SFP (`switchport mode trunk`).
2. Agrupación de los 2 enlaces ópticos SFP en un Port-Channel (EtherChannel LACP) para duplicar el ancho de banda ascendente a $$2\text{ Gbps}$$ y ofrecer tolerancia a fallos.
3. Configuración de puertos de acceso con `switchport access vlan 10`, `switchport voice vlan 20`, `spanning-tree portfast` y `spanning-tree bpduguard enable`.
4. Seguridad en capa de acceso: Port Security (máximo 2 MACs por puerto para PC + teléfono), DHCP Snooping y Dynamic ARP Inspection para evitar ataques _Man-in-the-Middle_ (ARP Spoofing) o servidores DHCP no autorizados.
5. Bastionado de gestión: Acceso exclusivo por SSHv2 en la VLAN 99, listas de acceso (ACL) restringiendo quién puede conectarse al switch, y monitorización centralizada por SNMPv3 y Syslog.

### 7.5- ¿Qué problemas podría resolver?:

* Elimina la necesidad de instalar enchufes eléctricos o inyectores PoE individuales en techos y paredes para puntos de acceso Wi-Fi y cámaras IP.
* Soluciona problemas de congestión y falta de privacidad mediante segmentación VLAN y QoS para llamadas VoIP sin cortes.
* Evita bucles accidentales de red provocados por usuarios gracias a _Rapid PVST+_ y _BPDU Guard_.

### 7.6- ¿Qué limitaciones tendría?:

* Cuello de botella en uplinks: Sus puertos SFP son de $$1\text{ Gbps}$$ (no SFP+ de $$10\text{ Gbps}$$), lo que puede limitar el rendimiento si se conectan muchos puntos de acceso Wi-Fi 6/6E de alta demanda simultánea.
* Velocidad de acceso limitada a $$1\text{ Gbps}$$: No dispone de puertos Multigigabit ($$2.5\text{G}/5\text{G}$$).
* Enrutamiento limitado: Al tener licencia _LAN Base_, no puede ejecutar enrutamiento dinámico (OSPF/EIGRP), obligando a delegar el enrutamiento inter-VLAN al switch de distribución o firewall.
* Ciclo de vida: Es un equipo con arquitectura de generafción anterior cuya fecha de fin de soporte oficial (_End of Support_) por parte de Cisco está marcada para octubre de 2027.

### 7.7- ¿Con qué dispositivo actual lo sustituiría y por qué?:

* Lo sustituiríamos por un Cisco Catalyst 9200L (`C9200L-24P-4X-E`) (o un Cisco Catalyst 1300-24FP-4X en entornos pyme).
* &#x20;El modelo `C9200L-24P-4X-E` mantiene el mismo formato 1U de 24 puertos Gigabit PoE+ ($$370\text{ W}$$), pero incorpora 4 uplinks SFP+ de $$10\text{ Gbps}$$ (multiplicando por 10 el ancho de banda hacia el core), fuentes de alimentación y ventiladores modulares redundantes en caliente (FRU) dentro del propio chasis (sin requerir un RPS externo), sistema operativo moderno Cisco IOS XE con soporte para telemetría en tiempo real, automatización por APIs (NETCONF/RESTCONF), soporte activo a largo plazo y parches de ciberseguridad vigentes.
