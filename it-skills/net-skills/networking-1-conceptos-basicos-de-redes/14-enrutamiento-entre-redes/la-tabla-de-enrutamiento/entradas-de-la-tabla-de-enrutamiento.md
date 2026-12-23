# Entradas de la Tabla de Enrutamiento

Los enrutadores transmiten información entre redes locales y remotas. Para hacerlo, los enrutadores deben utilizar tablas de enrutamiento a fin de almacenar información. Las tablas de enrutamiento no tienen relación con las direcciones de los hosts individuales. Las tablas de enrutamiento contienen las direcciones de las redes y el mejor camino para llegar a esas redes. Se pueden incorporar entradas a la tabla de enrutamiento de dos maneras: por actualización dinámica por medio de información recibida de otros enrutadores de la red; o ser ingresadas manualmente por un administrador de la red. Los enrutadores utilizan las tablas de enrutamiento para determinar qué interfaz deben utilizar para reenviar un mensaje al destino.



Si el enrutador no puede determinar a dónde debe reenviar el mensaje, lo descartará. Los administradores de red configuran una ruta predeterminada estática que se coloca en la tabla de enrutamiento para que no se descarte un paquete debido a que la red de destino no está en la tabla de enrutamiento. Una ruta predeterminada es la interfaz a través de la cual el enrutador reenvía los paquetes que contienen una dirección IP de una red de destino desconocida. Esta ruta predeterminada normalmente se conecta a otro enrutador que puede reenviar el paquete hacia la red de destino final.



<figure><img src="../../../../../.gitbook/assets/image (232).png" alt=""><figcaption></figcaption></figure>



| **Tipo** | **Red**       | **destino**     |
| -------- | ------------- | --------------- |
| C        | 10.0.0.0/8    | FastEthernet0/0 |
| C        | 172.16.0.0/16 | FastEthernet0/1 |



* Tipo: El tipo de conexión (`C` significa conectada directamente).
* Red: La dirección de red.
* Puerto (encabezado como _destino_ en la tabla): La interfaz utilizada para reenviar paquetes a la red.
