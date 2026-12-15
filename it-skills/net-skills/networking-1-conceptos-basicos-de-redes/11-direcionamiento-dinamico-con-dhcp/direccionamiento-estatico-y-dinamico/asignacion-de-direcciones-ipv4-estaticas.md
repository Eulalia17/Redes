# Asignación de Direcciones IPv4 Estáticas

Las direcciones IPv4 pueden asignarse de manera estática o dinámica.

Con una asignación estática, el administrador de red debe configurar manualmente la información de red para un host. Como mínimo, esto incluye lo siguiente:

* **Dirección IP** - Identifica al host en la red.
* **Máscara de subred** - Se utiliza para identificar la red a la que está conectado el host.
* **Puerta de enlace predeterminada** - Identifica el dispositivo de red que utiliza el host para acceder a Internet o a otra red remota.

Las direcciones estáticas tienen algunas ventajas. Por ejemplo, son útiles para impresoras, servidores y otros dispositivos de red que deben estar accesibles para los clientes de la red. Si los hosts normalmente acceden al servidor en una dirección IPv4 en particular, no es adecuado que se cambie esa dirección.

La asignación estática de la información de direccionamiento puede proporcionar un mayor control de los recursos de red, pero introducir la información en cada host puede ser muy lento. Cuando se introducen direcciones IPv4 estáticamente, el host solo realiza comprobaciones de errores básicas en la dirección IPv4. Por lo tanto, es más probable que haya errores.

Cuando se utiliza el direccionamiento IPv4 estático, es importante mantener una lista precisa de qué direcciones IPv4 se asignan a qué dispositivos. Además, estas direcciones son permanentes y generalmente no se reutilizan.

![The figure shows the Internet Protocol Version 4 (TCP/IPv4) Properties window of a PC.  The configuration settings show that the “Use the following IP address:” option is selected. The static IP address is 192.168.1.32. The Subnet Mask is 255.255.255.0. The Default Gateway is 192.168.1.1. The “Use the following DNS server address:” option is also selected, and the Preferred DNS server is 172.16.33.5 and the Alternate DNS server address is 172.16.33.6.](https://www.netacad.com/authoring-resources/_assets/media/d3a26b30-e6d9-11ea-aa89-3be44eea6ede/38c5f150-f457-11ea-9498-d1010208a5b7.png)
