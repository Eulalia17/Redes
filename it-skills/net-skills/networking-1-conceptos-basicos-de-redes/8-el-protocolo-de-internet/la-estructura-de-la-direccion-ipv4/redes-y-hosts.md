# Redes y Hosts

La dirección IPv4 lógica de 32 bits tiene una composición jerárquica y consta de dos partes, la de red y la de host. En la figura, la parte de red es azul y la parte del host es roja. Las dos partes se requieren en una dirección IPv4. Ambas redes tienen la máscara de subred 255.255.255.0. La máscara de subred se utiliza para identificar la red a la que está conectado el host.



A modo de ejemplo, hay un host con la dirección IPv4 192.168.5.11 y la máscara de subred 255.255.255.0. Los primeros tres octetos (192.168.5), identifican la porción de red de la dirección, y el último octeto (11) identifica al host. Esto se conoce como direccionamiento jerárquico, debido a que la porción de red indica la red en la que cada dirección host única está ubicada. Los enrutadores solo necesitan conocer cómo llegar a cada red en lugar de conocer la ubicación de cada host individual.



Con el direccionamiento IPv4 pueden existir varias redes lógicas en una red física, si la porción de red de las direcciones del host correspondiente a la red es diferente. Por ejemplo: tres hosts en una única red local física tienen la misma porción de red en su dirección IPv4 (192.168.18) y otros tres hosts tienen porciones de red diferentes en sus direcciones IPv4 (192.168.5). Los hosts que poseen el mismo número de red en su dirección IPv4 podrán comunicarse entre sí pero no podrán comunicarse con los otros hosts sin utilizar routing. En este ejemplo, hay una red física y dos redes IPv4 lógicas.



Otro ejemplo de una red jerárquica es el sistema telefónico. Con un número telefónico, el código de país, el código de área y el intercambio representan la dirección de red; y los dígitos restantes representan un número telefónico local.



<figure><img src="../../../../../.gitbook/assets/image (200).png" alt=""><figcaption></figcaption></figure>
