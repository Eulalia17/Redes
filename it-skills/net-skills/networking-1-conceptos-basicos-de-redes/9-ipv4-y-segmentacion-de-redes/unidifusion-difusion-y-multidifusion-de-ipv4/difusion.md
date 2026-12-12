# Difusión

Transmisión de transmisión hace referencia a un dispositivo que envía un mensaje a todos los dispositivos de una red en comunicaciones unipersonales.



Los paquetes de difusión tienen una dirección IPv4 de destino que contiene solo números uno (1) en la porción de host.



Todos los dispositivos del mismo dominio de difusión deben procesar un paquete de difusión. Un dominio de difusión identifica todos los hosts del mismo segmento de red. Una transmisión puede ser dirigida o limitada. Una difusión dirigida se envía a todos los hosts de una red específica. Por ejemplo, un host de la red 172.16.4.0/24 envía un paquete a la dirección 172.16.4.255. Se envía una difusión limitada a 255.255.255.255. De manera predeterminada, los enrutadores no reenvían difusiones.



{% hint style="info" icon="magnifying-glass-arrows-rotate" %}
IPv4 utiliza paquetes de difusión. Sin embargo, no hay paquetes de difusión con IPv6.
{% endhint %}



<figure><img src="../../../../../.gitbook/assets/image (202).png" alt=""><figcaption></figcaption></figure>



Los paquetes de difusión usan recursos en la red y hacen que cada host receptor en la red procese el paquete. Por lo tanto, se debe limitar el tráfico de difusión para que no afecte negativamente el rendimiento de la red o de los dispositivos. Debido a que los enrutadores separan los dominios de difusión, la subdivisión de redes puede mejorar el rendimiento de la red al eliminar el exceso de tráfico de difusión.
