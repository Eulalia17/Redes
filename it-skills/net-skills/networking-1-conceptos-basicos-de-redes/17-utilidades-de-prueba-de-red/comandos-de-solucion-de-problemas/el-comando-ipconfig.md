# El comando ipconfig

Cuando un dispositivo no obtiene una dirección IP o tiene una configuración de IP incorrecta, no puede comunicarse en la red ni acceder a Internet. En dispositivos Windows, puede ver la información de configuración IP con el comando **ipconfig** en la línea de comandos. El comando **ipconfig** tiene varias opciones útiles, como **/all**, **/release**y **/renew**.



* **ipconfig:** El comando **ipconfig** se utiliza para ver información sobre la configuración IP actual de un host. Al ejecutar este comando desde la línea de comandos se muestra la información de configuración básica que incluye: dirección IP, máscara de subred y gateway predeterminado.

```
C:\> ipconfig
 
Configuración IP de Windows
 
 
Ethernet adaptador Ethernet:
 
   Estado de los medios . . . . . . . . . . : Medios desconectados
   Sufijo DNS específico de la conexión. :
 
Adaptador LAN inalámbrico Wi-Fi:
 
   Sufijo DNS específico de la conexión. : lan
   Dirección IPv6 de enlace local. . . . . : fe80::a1cc:4239:d3ab:2675%6
   Dirección IPv4. . . . . . . . . . . : 10.10.10.130
   Máscara de subred . . . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . . . . . . . . . : 10.10.10.1
 
C:\>
```



* **ipconfig /all:** El comando **ipconfig /all** muestra información adicional, que incluye la dirección MAC y las direcciones IP de la puerta de enlace predeterminada y los servidores DNS. También indica si DHCP está activado, la dirección del servidor DHCP y la información de arrendamiento. ¿Qué puede aportar esta utilidad en el proceso de resolución de problemas? Sin una configuración IP adecuada, el host no puede participar en comunicaciones por la red. Si el host no conoce la ubicación de los servidores DNS no puede traducir los nombres y convertirlos en direcciones IP.

```
C:\> ipconfig/all
 
Configuración IP de Windows
 
   Host Name . . . . . . . . . . . . : your-a9270112e3
   Primary Dns Suffix . . . . . . . :
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
   DNS Suffix Search List. . . . . . : lan
 
Ethernet adaptador Ethernet:
 
   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix . :
   Description . . . . . . . . . . . : Realtek PCIe GBE Family Controller
   Physical Address. . . . . . . . . : 00-16-D4-02-5A-EC
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
 
Adaptador LAN inalámbrico Wi-Fi:
 
   Connection-specific DNS Suffix . : lan
   Description . . . . . . . . . . . : Intel(R) Dual Band Wireless-AC 3165
   Physical Address. . . . . . . . . : 00-13-02-47-8C-6A
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::a1cc:4239:d3ab:2675%6(Preferred)
   IPv4 Address. . . . . . . . . . . : 10.10.10.130(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Wednesday, September 2, 2020 10:03:43 PM
   Lease Expires . . . . . . . . . . : Friday, September 11, 2020 10:23:36 AM
   Default Gateway . . . . . . . . . : 10.10.10.1
   DHCP Server . . . . . . . . . . . : 10.10.10.1
   DHCPv6 IAID . . . . . . . . . . . : 98604135
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-1E-21-A5-84-44-A8-42-FC-0D-6F
   DNS Servers . . . . . . . . . . . : 10.10.10.1
   NetBIOS over Tcpip. . . . . . . . : Enabled
 
C:\>
```



* **ipconfig /release** y **ipconfig /renew:** Si la información de direccionamiento IP se asigna dinámicamente, el comando **ipconfig /release** liberará los enlaces DHCP actuales. **ipconfig /renew** solicitará información de configuración actualizada del servidor DHCP. Un host puede contener información de configuración IP defectuosa o desactualizada; para volver a adquirir conectividad solo se requiere una simple renovación de esta información. Si después de enviar la configuración IP el host no puede obtener información actualizada del servidor DHCP, es posible que no haya conectividad de red. Verifique que la NIC tenga iluminada una luz de enlace, lo que indica que existe una conexión física con la red. Si esto no soluciona el problema, quizás exista un inconveniente en el servidor DHCP o en las conexiones de red con el servidor DHCP.

```
C:\> ipconfig/release
 
Configuración IP de Windows
 
No operation can be performed on Ethernet while it has its media disconnected.
 
Ethernet adaptador Ethernet:
 
   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix . :
 
Adaptador LAN inalámbrico Wi-Fi:
 
   Connection-specific DNS Suffix . :
   Link-local IPv6 Address . . . . . : fe80::a1cc:4239:d3ab:2675%6
   Default Gateway . . . . . . . . . :
 
C:\> ipconfig /renew
 
Configuración IP de Windows
 
No operation can be performed on Ethernet while it has its media disconnected.
 
Ethernet adaptador Ethernet:
 
   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix . :
 
Adaptador LAN inalámbrico Wi-Fi:
 
   Connection-specific DNS Suffix . : lan
   Link-local IPv6 Address . . . . . : fe80::a1cc:4239:d3ab:2675%6
   IPv4 Address. . . . . . . . . . . : 10.10.10.130
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 10.10.10.1
 
C:\>
```
