# Packet Tracer - Uso de Telnet y SSH

En esta actividad, establecerá una sesión remota a un enrutador utilizando Telnet y SSH.



{% file src="../../../../../.gitbook/assets/La interacción del cliente (1).pka" %}



## Tabla de direccionamiento

<table data-header-hidden><thead><tr><th valign="bottom"></th><th valign="bottom"></th><th valign="bottom"></th><th valign="bottom"></th></tr></thead><tbody><tr><td valign="bottom">Dispositivo</td><td valign="bottom">Interfaz</td><td valign="bottom">Dirección IP</td><td valign="bottom">Máscara de subred</td></tr><tr><td valign="bottom">SEDE CENTRAL (HQ)</td><td valign="bottom">G0/0/1</td><td valign="bottom">64.100.1.1</td><td valign="bottom">255.255.255.0</td></tr><tr><td valign="bottom">PC0</td><td valign="bottom">NIC</td><td colspan="2" valign="bottom">DHCP</td></tr><tr><td valign="bottom">PC1</td><td valign="bottom">NIC</td><td colspan="2" valign="bottom">DHCP</td></tr></tbody></table>



## Objetivos

En esta actividad, establecerá una conexión remota a un enrutador utilizando Telnet y SSH.

* Verifique la conectividad
* Acceder a un dispositivo remoto



## Instrucciones

### Parte 1: Verificar la conectividad

En esta parte, verificará que la PC tenga direccionamiento IP y pueda hacer ping al router remoto.

#### Paso 1: Verificar la dirección IP en una PC.

a.     Desde una PC, haga clic en Desktop (Escritorio). Haga clic en Command Prompt (Símbolo del sistema).

b.     En el indicador, verifique que la PC tenga una dirección IP de DHCP.

##### Pregunta:

¿Qué comando utilizó para verificar la dirección IP de DHCP? ftp> ipconfig



#### Paso 2: Verifique la conectividad a la sede central (HQ).

Verifique que pueda hacer ping al enrutador en HQ con la dirección IP que figura en la tabla de direccionamiento.



### Parte 2: Acceder a un dispositivo remoto

En esta parte, intentará establecer una conexión remota mediante Telnet y SSH.

#### Paso 1: Telnet a la sede central (HQ).

En el indicador, ingrese el comando telnet 64.100.1.1.

##### Pregunta:

¿Tuvo éxito? ¿Cuál fue la salida? No.&#x20;C:> telnet 64.100.1.1&#x20;Trying 64.100.1.1 ...Open \[Connection to 64.100.1.1 closed by foreign host]



#### Paso 2: SSH a HQ.

El enrutador está configurado correctamente para no permitir el acceso inseguro a Telnet. Debe usar SSH.

En el indicador, ingrese el comando ssh -l admin 64.100.1.1. Introduzca la contraseña class cuando corresponda.

C:\\> ssh -l admin 64.100.1.1

Password: class

##### Pregunta:

¿Qué aparece después de acceder al enrutador con éxito a través de SSH? HQ#
