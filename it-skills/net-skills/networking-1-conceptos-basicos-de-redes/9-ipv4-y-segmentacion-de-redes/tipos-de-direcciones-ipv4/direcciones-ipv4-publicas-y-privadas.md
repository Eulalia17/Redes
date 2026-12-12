# Direcciones IPv4 Públicas y Privadas

Del mismo modo que hay diferentes formas de transmitir un paquete IPv4, también hay diferentes tipos de direcciones IPv4. Algunas direcciones IPv4 no se pueden usar para salir a Internet, y otras se asignan específicamente para enrutar a Internet. Algunos se utilizan para verificar una conexión y otros se autoasignan. Como administrador de red, eventualmente se familiarizará con los tipos de direcciones IPv4, pero por ahora, al menos debe saber qué son y cuándo usarlas.



Las direcciones IPv4 públicas son direcciones que se enrutan globalmente entre routeres de proveedores de servicios de Internet (ISP). Sin embargo, no todas las direcciones IPv4 disponibles pueden usarse en Internet. Existen bloques de direcciones denominadas direcciones privadas que la mayoría de las organizaciones usan para asignar direcciones IPv4 a los hosts internos.



A mediados de la década de 1990, con la introducción de la World Wide Web (WWW), se introdujeron direcciones IPv4 privadas debido al agotamiento del espacio de direcciones IPv4. Las direcciones IPv4 privadas no son exclusivas y cualquier red interna puede usarlas.



| **Dirección de red y prefijo** | **Rango de direcciones privadas de RFC 1918** |
| ------------------------------ | --------------------------------------------- |
| 10.0.0.0/8                     | 10.0.0.0 a 10.255.255.255                     |
| 172.16.0.0/12                  | 172.16.0.0 a 172.31.255.255                   |
| 192.168.0.0/16                 | 192.168.0.0 a 192.168.255.255                 |



{% hint style="info" icon="desktop-arrow-down" %}
La solución a largo plazo para el agotamiento de direcciones IPv4 fue IPv6.
{% endhint %}

{% hint style="info" icon="lock-hashtag" %}
Las direcciones privadas se definen en RFC 1918 y a veces se denomina espacio de direcciones RFC 1918.
{% endhint %}
