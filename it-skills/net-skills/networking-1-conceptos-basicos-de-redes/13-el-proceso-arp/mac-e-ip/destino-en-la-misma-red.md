# Destino en la misma red

A veces, un host debe enviar un mensaje, pero solo conoce la dirección IP del dispositivo de destino. El host necesita saber la dirección MAC de ese dispositivo, pero ¿cómo se puede descubrir? Ahí es donde la resolución de direcciones se vuelve crítica.



Hay dos direcciones primarias asignadas a un dispositivo en una LAN Ethernet:

* **Dirección física (la dirección MAC)** – Se utiliza para las comunicaciones de NIC a NIC en la misma red Ethernet.
* **Dirección lógica (la dirección IP)** – Se utiliza para enviar el paquete desde el dispositivo de origen al dispositivo de destino. La dirección IP de destino puede estar en la misma red IP que la de origen o en una red remota.



Las direcciones físicas de capa 2 (es decir, las direcciones MAC de Ethernet) se utilizan para entregar la trama de enlace de datos con el paquete IP encapsulado de una NIC a otra NIC que está en la misma red. Si la dirección IP de destino está en la misma red, la dirección MAC de destino es la del dispositivo de destino.



Considere el siguiente ejemplo utilizando representaciones de direcciones MAC simplificadas.



<figure><img src="../../../../../.gitbook/assets/image (3) (1).png" alt=""><figcaption></figcaption></figure>



En este ejemplo, PC1 desea enviar un paquete a PC2. La figura muestra las direcciones MAC de origen y destino de Capa 2 y el direccionamiento IPv4 de Capa 3 que se incluirían en el paquete enviado desde PC1.



La trama Ethernet de capa 2 contiene lo siguiente:

* **Dirección MAC de destino** - Esta es la dirección MAC simplificada de PC2, 55-55-55.
* **Dirección MAC de origen** - Esta es la dirección MAC simplificada de la NIC de Ethernet en la PC1, aa-aa-aa.



El paquete IP de capa 3 contiene lo siguiente:

* **Dirección IPv4 de origen** - Esta es la dirección IPv4 de PC1, 192.168.10.10.
* **Dirección IPv4 de destino** - Esta es la dirección IPv4 de PC2, 192.168.10.11.
