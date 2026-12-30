# Comprobador de Sintaxis — El Comando nslookup

Cuando configura manualmente un dispositivo para conectividad de red, recuerde que también incluye una dirección de servidor DNS. En el caso de las redes domésticas, DHCP ejecuta esta configuración en el router doméstico. Su ISP proporciona la dirección del servidor DNS al router de su hogar, y luego utiliza el DHCP para enviar la configuración a todos los dispositivos conectados a su red. Cuando escribe el nombre de un sitio web, como [https://www.cisco.com/](https://www.cisco.com/), el cliente DNS que se ejecuta en su dispositivo primero solicita al servidor DNS la dirección IP, como **172.230.155.162**, antes de enviar su solicitud HTTP.



Puede utilizar el comando **nslookup** para descubrir las direcciones IP de cualquier nombre de dominio. En esta actividad del Verificador de sintaxis, practique el ingreso del comando nslookup tanto en Windows como en Linux.



```
En el símbolo del sistema de Windows, introduzca elnslookup comando para iniciar una consulta manual de los servidores de nombres.

C:\>nslookup
Default Server: Unknown
Address: 10.10.10.1
En los resultados aparece el nombre y la dirección IP del servidor DNS configurado en el cliente. 
Tenga en cuenta que la dirección del servidor DNS puede configurarse en forma manual o aprenderse dinámicamente mediante DHCP. 
Ahora estás en nslookup modo. 
Introduzca el nombre de dominio “w​ww.cisco.com”.

>www.cisco.com
Server:  UnKnown
Address:  10.10.10.1
Non-authoritative answer:
Name:    e2867.dsca.akamaiedge.net
Addresses:  2600:1404:a:395::b33
          2600:1404:a:38e::b33
          172.230.155.162
Aliases:  www.cisco.com
          www.cisco.com.akadns.net
          wwwds.cisco.com.edgekey.net
          wwwds.cisco.com.edgekey.net.globalredir.akadns.net
En el resultado aparecen las direcciones IP relacionadas con “w​ww.cisco.com” que el servidor “e2867” tiene actualmente en la base de datos. 
Observe que también se enumeran las direcciones IPv6. 
Además, se muestran varios alias que resolverán en “w​ww.cisco.com”.

Introduzca el exit Comando para salir del modo nslookup y volver a la línea de comandos de Windows

>exit
Puede consultar directamente los servidores DNS con solo agregar el nombre de dominio alnslookup comando.

Ingrese nslookup w​ww.google.com.

C:\>nslookup www.google.com
Server:  UnKnown
Address:  10.10.10.1
Non-authoritative answer:
Name:    www.google.com
Addresses:  2607:f8b0:4000:80f::2004
          172.217.12.36
 
 
=========================================
Ahora está trabajando desde el símbolo del sistema de Linux. 
El comando nslookup es el mismo.

* Ingrese el comando “nslookup” para comenzar una consulta manual de los servidores de nombres. 
* Ingrese www.cisco[]().com en el indicador \>. 
* Enter the introduzca el comando “exit” para salir del modo nslookup y regresar a la línea de comandos de Linux.

user@cisconetacad$nslookup
Server: 127.0.1.1
Address: 127.0.1.1#53
>www.cisco.com
Non-authoritative answer:
www.cisco.com canonical name = www.cisco.com.akadns.net.
www.cisco.com.akadns.net canonical name = wwwds.cisco.com.edgekey.net.
wwwds.cisco.com.edgekey.net canonical name = wwwds.cisco.com.edgekey.net.globalredir.akadns.net.
wwwds.cisco.com.edgekey.net.globalredir.akadns.net canonical name = e144.dscb.akamaiedge.net.
Name: e144.dscb.akamaiedge.net
Address: 23.60.112.170
>exit
Al igual que en Windows, puede consultar directamente los servidores DNS con solo agregar el nombre de dominio al comando nslookup "nslookup". 
Ingrese nslookup w​ww.google.com.

user@cisconetacad$nslokkup www.google.com
You must enter the exact and full command.

user@cisconetacad$
user@cisconetacad$nslookup www.google.com
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	www.google.com
Address: 172.217.6.164
Name:	www.google.com
Address: 2607:f8b0:4000:812::2004
Utilizó correctamente el comando nslookup para verificar el estado de los nombres de dominio.
```
