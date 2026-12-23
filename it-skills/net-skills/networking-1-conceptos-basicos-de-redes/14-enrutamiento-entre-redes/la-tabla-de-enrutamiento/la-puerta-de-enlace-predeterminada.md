# La puerta de enlace predeterminada

El método que utilizan los hosts para enviar mensajes a un destino de una red remota es diferente de la manera en la que envían mensajes a la misma red local. Cuando un host necesita enviar un mensaje a otro host ubicado en la misma red, reenvía el mensaje de manera directa. El host utiliza ARP para determinar la dirección MAC del host de destino. El paquete IPv4 contiene la dirección IPv4 de destino y encapsula el paquete en una trama que contiene la dirección MAC del destino y lo reenvía.



Cuando un host necesita enviar un mensaje a una red remota, debe utilizar el enrutador. El host incluye la dirección IP del host de destino en el paquete igual que antes. Sin embargo, cuando encapsula el paquete en una trama, utiliza la dirección MAC del enrutador como destino de la trama. De este modo, el enrutador recibirá y aceptará la trama en función de la dirección MAC.



¿Cómo hace el host de origen para determinar la dirección MAC del enrutador? Un host recibe la dirección IPv4 del enrutador a través de la dirección de la puerta de enlace predeterminada definida en su configuración TCP/IP. La dirección de la puerta de enlace predeterminada es la dirección de la interfaz del enrutador conectada a la misma red local que el host de origen. Todos los hosts de la red local utilizan la dirección de la puerta de enlace predeterminada para enviar mensajes al enrutador. Cuando el host conoce la dirección IPv4 de la puerta de enlace predeterminada, puede usar ARP para determinar la dirección MAC. La dirección MAC del enrutador se coloca luego en la trama, destinada a otra red.



Es importante que en cada host de la red local se configure la puerta de enlace predeterminada adecuada. Si no se define ninguna puerta de enlace predeterminada en la configuración TCP/IP o si se especifica una puerta de enlace predeterminada errónea, no se podrán entregar los mensajes dirigidos a hosts de redes remotas.



<figure><img src="../../../../../.gitbook/assets/image (233).png" alt=""><figcaption></figcaption></figure>



| **PC** | **Dirección IPv4** | **Máscara de subred** | **Gateway predeterminado** |
| ------ | ------------------ | --------------------- | -------------------------- |
| H1     | 192.168.1.1        | 255.255.255.0         | 192.168.1.254              |
| H2     | 192.168.1.2        | 255.255.255.0         | 192.168.1.254              |
| H3     | 192.168.1.3        | 255.255.255.0         | 192.168.1.254              |
