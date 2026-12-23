---
description: Paquete IP encapsulado en una trama de Ethernet
---

# Ahora necesitamos enrutamiento

En la mayoría de las situaciones queremos que nuestros dispositivos puedan conectarse más allá de nuestra red local: a otros hogares, a otras empresas y a Internet. Los dispositivos que no están en el segmento de red local se denominan hosts remotos. Cuando un dispositivo de origen envía un paquete a un dispositivo de destino remoto, se necesita la ayuda de los enrutadores y del enrutamiento. El enrutamiento es el proceso de identificación de la mejor ruta para llegar a un destino.



Un enrutador es un dispositivo de red que conecta varias redes IP de Capa 3. En la capa de distribución de red, los enrutadores dirigen el tráfico y realizan otras funciones críticas para el funcionamiento de red eficiente. Los enrutadores, al igual que los conmutadores, pueden decodificar y leer los mensajes que reciben. A diferencia de los conmutadores, que toman su decisión de reenvío según la dirección MAC de Capa 2, los enrutadores toman su decisión de reenvío según la dirección IP de Capa 3.



El formato del paquete contiene las direcciones IP de los hosts de destino y de origen, además de los datos del mensaje que se envían entre ellos. El enrutador lee la porción de red de la dirección IP de destino y utiliza esta información para determinar cuál de las redes conectadas es el mejor camino para reenviar el mensaje al destino.



Cada vez que las porciones de red de las direcciones IP de los hosts de origen y de destino no coinciden, se debe utilizar un enrutador para reenviar el mensaje. Si un host que se encuentra en la red 1.1.1.0 necesita enviar un mensaje a un host de la red 5.5.5.0, el host reenvía el mensaje al enrutador. El enrutador recibe el mensaje, desencapsula la trama de Ethernet y, luego, lee la dirección IP de destino en el paquete IP. Después determina dónde debe reenviar el mensaje. Vuelve a encapsular el paquete en una trama nueva y reenvía la trama a su destino.



<figure><img src="../../../../../.gitbook/assets/image (227).png" alt=""><figcaption></figcaption></figure>



<figure><img src="../../../../../.gitbook/assets/image (228).png" alt=""><figcaption></figcaption></figure>



<figure><img src="../../../../../.gitbook/assets/image (230).png" alt=""><figcaption></figcaption></figure>



<figure><img src="../../../../../.gitbook/assets/image (231).png" alt=""><figcaption></figcaption></figure>
