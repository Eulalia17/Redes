# Números de Puerto TCP y UDP

Accedemos a gran cantidad de servicios a través de internet durante el día. DNS, web, correo electrónico, FTP, IM y VoIP son solo algunos de estos servicios que proporcionan los sistemas cliente-servidor en todo el mundo. Estos servicios pueden ser prestados por un solo servidor o por muchos servidores en grandes centros de datos.



Cuando se entrega un mensaje mediante TCP o UDP, los protocolos y servicios solicitados se identifican mediante un número de puerto, como se muestra en la figura. Un puerto es un identificador numérico dentro de cada segmento, que se usa para llevar un seguimiento de las conversaciones específicas entre un cliente y un servidor. Cada mensaje que envía un host contiene un puerto de origen y un puerto de destino.



<figure><img src="../../../../../.gitbook/assets/WhatsApp Image 2026-12-27 at 09.57.50.jpeg" alt=""><figcaption></figcaption></figure>



Cuando un servidor recibe un mensaje, tiene que poder determinar qué servicio está solicitando el cliente. Los clientes se pre-configuran para usar un puerto de destino que ya está registrado en Internet para cada servicio. Un ejemplo de esto son los clientes de navegador web que está preconfigurados para enviar solicitudes a servidores web por medio de puerto 80, el puerto conocido para servicios web de HTTP.

Los puertos son asignados y administrados por una organización conocida como la Corporación de Internet para Nombres y Números Asignados (Internet Corporation for Assigned Names and Numbers, ICANN). Los puertos se dividen en tres categorías y van de 1 a 65 535:

* Puertos Conocidos - Los puertos de destino que están asociados con aplicaciones de red comunes se identifican como puertos conocidos. Estos puertos están en el rango de 1 a 1023.
* Puertos Registrados - Los puertos 1024 a 49151 pueden usarse como puertos de origen o de destino. Las organizaciones los utilizan para registrar aplicaciones específicas, como las aplicaciones IM.
* Puertos Privados - Los puertos 49152 a 65535, usados frecuentemente como puertos de origen. Estos puertos pueden ser utilizados por cualquier aplicación.

La tabla muestra algunos números de puerto conocidos y sus aplicaciones asociadas.



| **Número de puerto** | **Transporte** | **Protocolo de aplicación**                                  |
| -------------------- | -------------- | ------------------------------------------------------------ |
| 20                   | TCP            | Protocolo de transferencia de archivos (FTP) - Datos         |
| 21                   | TCP            | FTP - Control                                                |
| 22                   | TCP            | Secure Shell (SSH)                                           |
| 23                   | TCP            | Telnet                                                       |
| 25                   | TCP            | Protocolo simple de transferencia de correo (SMTP)           |
| 53                   | UDP, TCP       | Servicio de nombres de dominio (DNS, Domain Name Service)    |
| 67                   | UDP            | Protocolo de configuración dinámica de host (DHCP): servidor |
| 68                   | UDP            | DHCP - Cliente                                               |
| 69                   | UDP            | Protocolo trivial de transferencia de archivos (TFTP)        |
| 80                   | TCP            | Protocolo de transferencia de hipertexto (HTTP)              |
| 110                  | TCP            | Protocolo de oficina de correos, versión 3 (POP3)            |
| 143                  | TCP            | Protocolo de acceso a mensajes de Internet (IMAP)            |
| 161                  | UDP            | Protocolo simple de administración de redes (SNMP)           |
| 443                  | TCP            | Protocolo seguro de transferencia de hipertexto (HTTPS)      |



Algunas aplicaciones pueden utilizar TCP y UDP. Por ejemplo, DNS utiliza UDP cuando los clientes envían solicitudes a un servidor DNS. Sin embargo, la comunicación entre dos servidores DNS siempre usa TCP.

Busque en el sitio web de IANA el registro de puertos para ver la lista completa de números de puerto y aplicaciones asociadas.
