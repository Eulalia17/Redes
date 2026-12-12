# Direccionamiento con clase heredado

En 1981, las direcciones IPv4 se asignaron utilizando direccionamiento con clase como se define en RFC 790 , Números Asignados. A los clientes se les asignaba una dirección de red basada en una de tres clases: A, B o C. RFC dividía los rangos de unidifusión en las siguientes clases específicas:

* **Clase A (0.0.0.0/8 a 127.0.0.0/8)** : diseñada para admitir redes extremadamente grandes, con más de 16 millones de direcciones de host. La clase A utilizó un prefijo fijo / 8 con el primer octeto para indicar la dirección de red y los tres octetos restantes para las direcciones de host (más de 16 millones de direcciones de host por red).
* **Clase B (128.0.0.0/16 a 191.255.0.0/16)** : diseñada para satisfacer las necesidades de redes de tamaño moderado a grande, con hasta 65,000 direcciones de host. La clase B utilizó un prefijo fijo / 16 con los dos octetos de alto orden para indicar la dirección de red y los dos octetos restantes para las direcciones de host (más de 65,000 direcciones de host por red).
* **Clase C (192.0.0.0/24 a 223.255.255.0/24)** : diseñada para admitir redes pequeñas con un máximo de 254 hosts. La clase C utilizó un prefijo fijo / 24 con los primeros tres octetos para indicar la red y el octeto restante para las direcciones de host (solo 254 direcciones de host por red).

En ese momento, con un número limitado de computadoras que utilizan Internet, el direccionamiento con clase era un medio eficaz para asignar direcciones. Como se muestra en la figura, las redes de clase A y B tienen un número muy grande de direcciones de host y la clase C tiene muy pocas. Las redes de clase A representaron el 50% de las redes IPv4. Esto hizo que la mayoría de las direcciones IPv4 disponibles no se utilizaran.

{% hint style="info" icon="signs-post" %}
También hay un bloque de multidifusión Clase D que consta de 224.0.0.0 a 239.0.0.0 y un bloque de direcciones experimental Clase E que consta de 240.0.0.0 - 255.0.0.0.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/image (208).png" alt=""><figcaption></figcaption></figure>



A mediados de la década de 1990, con la introducción de la World Wide Web (WWW), el direccionamiento de clase fue obsoleto para asignar de manera más eficiente el limitado espacio de direcciones IPv4. La asignación de direcciones con clase se reemplazó con direcciones sin clase, que se usa hoy en día. El direccionamiento sin clases ignora las reglas de las clases (A, B, C). Las direcciones de red IPv4 públicas (direcciones de red y máscaras de subred) se asignan en función del número de direcciones que se pueden justificar.



{% embed url="https://datatracker.ietf.org/doc/html/rfc790" %}
