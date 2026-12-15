# Packet Tracer - Configurar DHCP en un Enrutador Inalámbrico

## Instrucciones&#x20;

### Actividad 1.

Parte 1: Ingrese al modo de simulación.\
Cuando se inicia el Packet Tracer, éste presenta una vista lógica de la red en el modo de tiempo real.

Haga clic en Simulation Mode para ingresar al modo de simulación. El icono del modo de simulación se encuentra en la parte inferior derecha del área de trabajo lógico.

Parte 2: Establezca filtros para la lista de eventos.\
En el modo de simulación, la opción predeterminada es capturar todos los eventos. Usará filtros para capturar solamente eventos DNS y HTTP.

a. En la sección Event List Filters (Filtros de la lista de eventos), haga clic en Show All/None (Mostrar todos/ninguno) para borrar todas las marcas.

b. Haga clic en Edit Filters (Editar filtros). En la ficha IPv4, seleccione DNS. En la ficha Misc, seleccione HTTP. Cierre la ventana cuando haya terminado. Event List Filters muestra DNS y HTTP como los únicos eventos visibles.

Parte 3: Solicite una página web desde la PC.\
Abrirá un navegador web simulado en la PC y solicitará una página web al servidor.

a. Haga clic en PC. Haga clic en la ficha Desktop (Escritorio) y en Web Browser (Navegador web).

b. Se abrirá un navegador web simulado. Escriba www.example.com en el cuadro de la URL y haga clic en el botón Go (Ir) a la derecha. Minimice la ventana de la PC.

Parte 4: Ejecute la simulación.\
a. En la sección Play Controls (Controles de reproducción) del Simulation Panel (Panel de simulación), haga clicen Play (Reproducir). Se anima el intercambio entre la PC y el servidor, y se agregan eventos a Event List (Lista de eventos).

Estos eventos representan la solicitud de la PC de resolver la URL en una dirección IP, el suministro del servidor de la dirección IP, la solicitud de la página web por parte de la PC, el envío de la página web por parte del servidor en dos segmentos y la confirmación de la PC de que recibió la página web.

b. Haga clic en View Previous Event (Ver evento anterior) para continuar cuando el búfer esté lleno.

Parte 5: Acceda a una PDU específica.\
a. Restaure la ventana de la PC simulada. Observe que se muestra una página web en el navegador web. Minimice la ventana de navegador simulado.

b. En la sección Simulation Panel Event List (Lista de eventos del panel de simulación), la última columna contiene un cuadro coloreado que brinda acceso a información detallada sobre un evento. Haga clic en el cuadro coloreado en la primera fila del primer evento. Se abre la ventana PDU Information (Información de la PDU).

Parte 6: Examine el contenido de la ventana PDU Information (Información de la PDU).\
La primera ficha en la ventana PDU Information (Información de PDU) contiene información sobre la PDU entrante y/o saliente en relación con el modelo OSI. Haga clic en Next Layer >> (Próxima capa) varias veces para recorrer las capas entrantes y salientes, y lea la descripción del cuadro debajo de las capas para obtener una descripción general de cómo funciona el intercambio.

Examine la información de PDU de los otros eventos para obtener una descripción general de todo el proceso de intercambio.



{% file src="../../../../../.gitbook/assets/Configurar DHCP en un Enrutador Inalámbrico.pka" %}



### Actividad 2



Objetivos

* Conectar 3 PC a un enrutador inalámbrico
* Cambiar la configuración del DHCP a un rango de red específico
* Configurar los clientes para obtener su dirección mediante DHCP

Aspectos básicos/situación

Un usuario doméstico desea usar un enrutador inalámbrico para conectar 3 PC. Las 3 PC deben obtener su dirección automáticamente del enrutador inalámbrico.

Instrucciones

Parte 1: Configure la topología de red

a.  Agregue tres PC genéricas.

b.  Conecte cada PC a un puerto Ethernet al enrutador inalámbrico usando cables directos.

Parte 2: Observe la configuración predeterminada del DHCP

a.  Después de que las luces ámbar se hayan vuelto verdes, haga clic en PC0. Haga clic en la ficha Desktop (Escritorio). Seleccione IP Configuration. Seleccione DHCP para recibir una dirección IP del DHCP Enabled Router (Enrutador habilitado para DHCP).

Pregunta:

Registre la dirección IP del gateway predeterminado: 192.168.0.1

b.  Cierre la ventana IP Configuration (Configuración IP).

c.  Abra un Web Browser (Navegador web).

d.  Introduzca la dirección IP del gateway predeterminado registrado antes en el campo URL. Cuando se le solicite, introduzca el nombre de usuario admin y la contraseña admin.

e.  Desplácese por la página Basic Setup (Configuración básica) para ver los ajustes predeterminados, incluida la dirección IP predeterminada del enrutador inalámbrico.

f.       Observe que DHCP está habilitado, la dirección inicial del rango DHCP y el rango de direcciones disponibles para los clientes.

Parte 3: Cambie la dirección IP predeterminada del enrutador inalámbrico.

a.  Dentro de la sección enrutador IP Settings (Configuración IP del enrutador), cambie la dirección IP a: 192.168.5.1.

b.  Desplácese hasta la parte inferior de la página y haga clic en Save Settings (Guardar configuración).

c.  Si se hace correctamente, la página web mostrará un mensaje de error. Cierre el navegador web.

d.  Haga clic en IP Configuration (Configuración IP) para renovar la dirección IP asignada. Haga clic en Static (Estática). Haga clic en DHCP para recibir nueva información de la dirección IP del enrutador inalámbrico.

e.  Abra el navegador web e introduzca la dirección IP 192.168.5.1 en el campo URL. Cuando se le solicite, introduzca el nombre de usuario admin y la contraseña admin.

Parte 4: Cambie el rango DHCP predeterminado de direcciones.

a.  Observe que el valor de DHCP Server Start IP Address (Dirección IP de inicio del servidor DHCP) se actualiza con la misma red que la IP del enrutador.

b.  Cambie el valor de Starting IP Address (Dirección IP inicial) de 192.168.5.100 a 192.168.5.126.

c.  Cambie el valor de Maximum Number of Users (Cantidad máxima de usuarios) a 75.

d.  Desplácese hasta la parte inferior de la página y haga clic en Save Settings (Guardar configuración). Cierre el navegador web.

e.  Haga clic en IP Configuration (Configuración IP) para renovar la dirección IP asignada. Haga clic en Static (Estática). Haga clic en DHCP para recibir nueva información de la dirección IP del enrutador inalámbrico.

f.       Seleccione Command Prompt (Línea de comandos). Introduzca ipconfig.

Pregunta:

Registre la dirección IP de PC0: 192.168.5.126



Parte 5: Habilite DHCP en las otras PC.

a.  Haga clic en PC1.

b.  Seleccione la ficha Desktop (Escritorio).

c.  Seleccione IP Configuration.

d.  Haga click en DHCP.

Pregunta:

Registre la dirección IP de PC1: 192.168.5.127

e.  Cierre la ventana de configuración.

f.       Habilite DHCP en PC2 siguiendo los pasos del procedimiento para PC1.

Parte 6: Verifique la conectividad

a.  Haga clic en PC2 y seleccione la ficha Desktop (Escritorio).

b.  Seleccione Command Prompt (Línea de comandos).

c.  Ingrese ipconfig en la línea de comandos para ver la configuración IP.

d.  Cuando se le solicite, ingrese ping 192.168.5.1 para hacer ping al enrutador inalámbrico.

e.  Ingrese ping 192.168.5.126 para hacer ping a PC0.

f.       Cuando se le solicite, ingrese ping 192.168.5.127 para hacer ping a PC1.

g.  Los pings a todos los dispositivos deben producir un resultado correcto.

{% file src="../../../../../.gitbook/assets/Configurar DHCP en un Enrutador Inalámbrico (1).pka" %}
