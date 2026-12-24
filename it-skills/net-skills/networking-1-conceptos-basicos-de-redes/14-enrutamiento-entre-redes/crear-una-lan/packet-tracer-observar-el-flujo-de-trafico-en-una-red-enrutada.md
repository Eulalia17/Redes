# Packet Tracer - Observar el flujo de tráfico en una red enrutada

En esta actividad de Packet Tracer, completará los siguientes objetivos:

* Parte 1: Observar el flujo de tráfico en una LAN no enrutada
* Parte 2: Reconfigurar la red para enrutar entre las LAN
* Parte 3: observar el flujo de tráfico en la red enrutada



{% file src="../../../../../.gitbook/assets/Observar el flujo de tráfico en una red enrutada (1).pka" %}



## Bloque 1: Apartados y Procedimiento del Laboratorio

### Contexto y Situación

La empresa XYZ LLC cuenta actualmente con aproximadamente 150 dispositivos configurados dentro de una única red IPv4 plana. Debido al crecimiento continuo de la organización, la emisión masiva de tráfico de difusión (broadcast) satura los switches, generando demoras considerables en las comunicaciones.



El propósito de este laboratorio es demostrar cómo la división de la infraestructura en múltiples subredes enrutadas a través del router Edge optimiza la eficiencia operativa y limita el alcance del tráfico no deseado.



| Parámetro            | Red Plana (Estado Inicial)             | Red Enrutada (Estado Final)                 |
| -------------------- | -------------------------------------- | ------------------------------------------- |
| Dominios de Difusión | 1 único dominio (150 hosts)            | 3 dominios independientes                   |
| Conexión de Switches | Interconectados en cascada entre sí    | Enlaces dedicados a puertos del Router Edge |
| Segmentación IP      | Dirección plana única (192.168.1.0/24) | Subredes independientes por departamento    |



### Parte 1: Observar el flujo de tráfico en una LAN no enrutada

1. Verificación y limpieza de la tabla ARP en Sales 1:
   1. Pase el cursor sobre el host Sales 1 y registre su dirección IPv4.
   2. Abra la consola interactiva en Sales 1 > Desktop > Command Prompt y ejecute arp -a.
   3. Si existen direcciones guardadas en la caché, borrelas ejecutando arp -d.
2. Ejecución y captura de simulación:
   1. Cambie del modo Realtime al modo Simulation en la barra inferior.
   2. Abra el símbolo del sistema en Sales 2 y lance un ping hacia Sales 1 (ping \<IP\_Sales\_1>).
   3. Haga clic en el botón Capture then Forward para avanzar la PDU paso a paso.
   4. Inspeccione la primera PDU haciendo clic sobre el sobre generado para analizar los encabezados Ethernet (MAC) e IP.
   5. Avance la simulación hasta que aparezca una nueva PDU de distinto color en Sales 2.
   6. Inspeccione su contenido y regrese al modo Realtime al terminar.



### Parte 2: Reconfigurar la red para enrutar entre las LAN

1. Reorganización del cableado físico:
   1. Desconecte el extremo del cable que une el switch de Contabilidad con el de Finanzas (haciendo clic en el indicador verde) y conéctelo al puerto GigabitEthernet 1/0 del router Edge.
   2. Desconecte el enlace entre el switch de Finanzas y el de Ventas, y conéctelo a un puerto GigabitEthernet disponible en el router Edge.
2. Reasignación de direccionamiento IP mediante DHCP:
   1. En los 4 hosts de las redes de Finanzas y Ventas, abra el símbolo del sistema.
   2. Ingrese el comando ipconfig /renew para forzar la solicitud de una nueva dirección IP al servidor DHCP configurado en el router.
   3. Confirme las nuevas direcciones asignadas a cada departamento.

### Parte 3: Observar el flujo de tráfico en la red enrutada

1. Prueba de conectividad en subred segmentada:
   1. En Sales 2, limpie nuevamente la tabla ARP ejecutando arp -d.
   2. Active el modo Simulation.
   3. Realice un ping hacia Sales 1 desde Sales 2.
   4. Utilice Capture then Forward para seguir la trayectoria de la solicitud ARP.
2. Evaluación de alcance y comportamiento:
   1. Repita el procedimiento realizando pings hacia hosts situados en otros departamentos y hacia el servidor web ubicado en Internet.
   2. Analice cómo se comporta la propagación del tráfico de difusión en comparación con la Parte 1.

## Bloque 2: Cuestionario y Respuestas del Ejercicio

#### Parte 1: LAN No Enrutada (Red Plana)

1. ¿Cuáles son las direcciones IP y MAC de origen y destino para la trama y el paquete?
   * _Asistente:_ MAC origen: MAC de Sales 2 · MAC destino: difusión (`FFFF.FFFF.FFFF` en Packet Tracer) · IP origen: IPv4 de Sales 2 · IP destino: IPv4 de Sales 1.
2. ¿Por qué la dirección MAC de destino es la dirección de difusión?
   * _Usuario:_ Porque la tabla ARP de Sales 2 está vacía y desconoce la MAC física de Sales 1, por lo que necesita emitir un ARP Broadcast para que todos los hosts de la LAN lo revisen y responda solo el propietario de la IP.
3. ¿Qué hosts y otros tipos de dispositivos necesitaban procesar los paquetes de solicitud de ARP?
   * _Asistente:_ Los hosts de Contabilidad, Finanzas y Ventas (mismo dominio de broadcast) y la interfaz del router Edge conectada al segmento; los switches reenvían la trama por sus puertos sin procesarla como destino final de Capa 3.
4. ¿Cuál es el impacto de esto en el funcionamiento eficiente de la red como está configurada actualmente?
   * _Usuario:_ Provoca consumo innecesario de CPU y ancho de banda en equipos que no participan en la comunicación; a escala de 150 o más dispositivos, las ráfagas de difusión degradan el rendimiento y aumentan el riesgo de _broadcast storms_.
5. ¿Qué tipo de PDU es esta (la nueva PDU que aparece tras la resolución ARP)?
   * _Asistente:_ ICMP Echo Request (la solicitud de `ping`, una vez resuelta la MAC de destino).

#### Parte 2: Reconfiguración e Implementación de Subredes

6. ¿Qué red IPv4 se asigna a la red de finanzas?
   * _Usuario:_ `192.168.2.0/24` (máscara `255.255.255.0`, asignada dinámicamente por la interfaz correspondiente del router Edge).
7. ¿Qué red IPv4 se asigna a la red de ventas?
   * _Asistente:_ `192.168.3.0/24` (máscara `255.255.255.0`, puerta de enlace `192.168.3.1`, coherente con Sales 2 en `192.168.3.5`; Contabilidad se mantiene en `192.168.1.0/24`).

#### Parte 3: Análisis del Tráfico en la Red Enrutada

8. ¿Qué dispositivos reciben las transmisiones ARP esta vez?
   * _Usuario:_ Solo los hosts y switches de la subred de Ventas y la interfaz local del router Edge que actúa como puerta de enlace; el broadcast no cruza hacia Finanzas ni Contabilidad.
9. ¿Cuál es el beneficio de utilizar múltiples redes IPv4, o subredes, dentro de una empresa?
   * _Asistente:_ Contención del dominio de broadcast (menos ruido y mejor rendimiento), seguridad y control (ACLs e inspección entre departamentos) y escalabilidad/mantenimiento (diagnóstico más limpio por área).
