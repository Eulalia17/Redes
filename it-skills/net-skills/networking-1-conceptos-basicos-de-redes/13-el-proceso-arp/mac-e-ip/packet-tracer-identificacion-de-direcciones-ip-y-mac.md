# Packet Tracer - Identificación de direcciones IP y MAC

En esta actividad de Packet Tracer, completará los siguientes objetivos:

* Recopilar información de PDU para la comunicación de red local
* Recopilar información de PDU para la comunicación de red remota

Esta actividad está optimizada para la visualización de PDU. Los dispositivos ya están configurados. Reunirá información de PDU en el modo de simulación y responderá una serie de preguntas sobre los datos que obtenga.



{% file src="../../../../../.gitbook/assets/Identificación de direcciones IP y MAC.pka" %}



## Objetivos de la Actividad

* Recopilar información de PDU en comunicación de red local.
* Recopilar información de PDU en comunicación de red remota.



## Parte 1: Comunicación Local (172.16.31.3 -> 172.16.31.2)

1. En 172.16.31.3 > Desktop > Command Prompt, ejecuta ping 172.16.31.2.
2. Cambia a Simulation Mode, repite el comando y abre la PDU para revisar OSI Model y Outbound PDU Details.
3. Avanza con Capture / Forward hasta el destino y vuelve a Realtime.
4. Registro de Datos PDU (Red Local)

| En dispositivo               | MAC de origen  | MAC de destino | IPv4 de origen | IPv4 de destino |
| ---------------------------- | -------------- | -------------- | -------------- | --------------- |
| 172.16.31.3 (salida inicial) | 0060.7036.2849 | 000C:85CC:1DA7 | 172.16.31.3    | 172.16.31.2     |
| Switch 2                     | 0060.7036.2849 | 000C:85CC:1DA7 | 172.16.31.3    | 172.16.31.2     |
| 172.16.31.2 (entrante)       | 0060.7036.2849 | 000C:85CC:1DA7 | 172.16.31.3    | 172.16.31.2     |

5. Parte 1e — Diferencia en la PDU saliente y por qué: En la comunicación local, el direccionamiento de capa 2 y capa 3 en la solicitud saliente no cambia respecto a lo esperado para el destino directo; si comparas la solicitud con la respuesta (o una PDU saliente de réplica), se intercambian las MAC e IP de origen y destino. Si en tu captura de Outbound PDU ves una MAC distinta (por ejemplo, tras una resolución ARP o al reenviar), es porque la trama Ethernet solo tiene validez en el enlace local actual.



## Parte 2: Comunicación Remota (172.16.31.3 -> 10.10.10.2)

1. En 172.16.31.3, ejecuta ping 10.10.10.2.
2. Pasa a Simulation Mode, repite el ping y revisa la MAC destino inicial (00D0:BA8E:741A).
3. Usa Capture / Forward para registrar entrada/salida en el router y la respuesta de eco (pong).
4. Parte 2d — Dispositivo con la MAC de destino `00D0:BA8E:741A`: Es la interfaz del router (la puerta de enlace predeterminada de la red `172.16.31.0`). En redes remotas, el host pone como MAC destino la del router para que este encamine el paquete.

### Tabla Parte 2e (Solicitud de Eco / Ping Saliente)

| En dispositivo       | MAC de origen  | MAC de destino  | IPv4 de origen | IPv4 de destino |
| -------------------- | -------------- | --------------- | -------------- | --------------- |
| 172.16.31.3 (salida) | 0060.7036.2849 | 00D0:BA8E:741A  | 172.16.31.3    | 10.10.10.2      |
| Router (entrante)    | 0060.7036.2849 | 00D0:BA8E:741A  | 172.16.31.3    | 10.10.10.2      |
| Router (saliente)    | 00D0:D311:C788 | (MAC red 10.10) | 172.16.31.3    | 10.10.10.2      |



### Tabla Parte 2f (Respuesta de Eco / Pong Entrante)

| En dispositivo         | MAC de origen  | MAC de destino     | IPv4 de origen | IPv4 de destino |
| ---------------------- | -------------- | ------------------ | -------------- | --------------- |
| 10.10.10.2 (salida)    | (MAC origen)   | (MAC router 10.10) | 10.10.10.2     | 172.16.31.3     |
| Router (saliente)      | 00D0:BA8E:741A | 0060.7036.2849     | 10.10.10.2     | 172.16.31.3     |
| 172.16.31.3 (entrante) | 00D0:BA8E:741A | 0060.7036.2849     | 10.10.10.2     | 172.16.31.3     |



## Preguntas de reflexión

1. ¿Diferentes tipos de cables/medios?&#x20;
   1. Sí; se combinan medios cableados (cobre directo/cruzado o enlaces según el tramo) y, en su caso, el enlace inalámbrico hacia el punto de acceso.
2. ¿Los cables cambiaron el manejo de la PDU?
   1. &#x20;No; el medio físico solo transporta los bits/señales sin alterar las cabeceras de capa 2 ni de capa 3.
3. ¿El punto de acceso inalámbrico hizo algo con las PDU?&#x20;
   1. Solo reenviarlas (puenteo/reenvío de tramas entre el medio inalámbrico y el cableado de la LAN).
4. ¿Cambió el direccionamiento de la PDU?&#x20;
   1. No; ni las direcciones MAC ni las IPv4 cambian al pasar por un AP.
5. Capa OSI más alta del punto de acceso:&#x20;
   1. Capa 2 (Enlace de datos).
6. Capa OSI de cables y puntos de acceso:&#x20;
   1. Cables en Capa 1 (Física); puntos de acceso en Capa 2 (Enlace de datos, apoyándose en Capa 1).
7. En PDU Details, ¿qué MAC aparece primero?&#x20;
   1. Normalmente aparece primero la MAC de destino y después la MAC de origen (comprueba el orden exacto en la pestaña de tu versión de Packet Tracer).
8. Significado de la X roja y la marca verde:&#x20;
   1. La X roja indica que la PDU fue descartada o no pasó el filtro/destino en ese dispositivo; la marca verde indica entrega/aceptación correcta en ese paso.
9. ¿Dónde cambiaron repentinamente las MAC entre las redes 10 y 172?&#x20;
   1. En el router (al pasar de la interfaz de entrada a la de salida).
10. ¿Qué dispositivo usa MAC que empiezan por `00D0:BA`?&#x20;
    1. El router (interfaz conectada a la red `172.16.x.x`).
11. ¿A qué dispositivos pertenecían las otras MAC?&#x20;
    1. A los hosts finales (`172.16.31.3`, `172.16.31.2`, `10.10.10.2`), al switch/AP si aplica y a la otra interfaz del router (`00D0:D311:C788`).
12. ¿Cambiaron las IPv4 de origen y destino?&#x20;
    1. No; las direcciones IPv4 extremo a extremo se mantienen iguales (salvo que exista NAT, que aquí no se describe).
13. En la respuesta a un ping (pong), ¿qué pasa con origen y destino?&#x20;
    1. Se invierten: la IP y MAC de destino pasan a ser las de origen, y viceversa.
14. ¿Por qué las interfaces del router están en redes IP distintas?&#x20;
    1. Porque un router separa dominios de broadcast y enruta entre subredes diferentes; cada interfaz necesita una IP perteneciente a su propia red.
15. ¿Qué redes IP conecta el router?&#x20;
    1. La red `172.16.31.0` (o `172.16.0.0`) y la red `10.10.10.0` (o `10.0.0.0`).
