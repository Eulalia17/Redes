# Unidifusión

En el tema anterior, aprendió acerca de la estructura de una dirección IPv4; cada una tiene una parte de red y una parte de host. Existen diferentes formas de enviar un paquete desde un dispositivo de origen, y estas diferentes transmisiones afectan a las direcciones IPv4 de destino.



La transmisión unidifusión se refiere a un dispositivo que envía un mensaje a otro dispositivo en comunicaciones uno a uno.



Un paquete de unidifusión tiene una dirección IP de destino que es una dirección de unidifusión que va a un único destinatario. Una dirección IP de origen sólo puede ser una dirección de unidifusión, ya que el paquete sólo puede originarse de un único origen. Esto es independiente de si la dirección IP de destino es una unidifusión, difusión o multidifusión.



<figure><img src="../../../../../.gitbook/assets/image (201).png" alt=""><figcaption></figcaption></figure>



Las direcciones de host de unidifusión IPv4 están en el rango de direcciones de 1.1.1.1 a 223.255.255.255. Sin embargo, dentro de este intervalo existen muchas direcciones reservadas para fines específicos. Estas direcciones de propósito especial se discutirán más adelante en este módulo.



{% hint style="info" icon="cannon" %}
En este curso, todas las comunicaciones entre dispositivos son de unidifusión, a menos que se indique lo contrario.
{% endhint %}

{% hint style="info" icon="binary" %}
En la animación, observe que la máscara de subred para 255.255.255.0 se representa mediante la noción de barra inclinada o /24. Esto indica que la máscara de subred tiene 24 bits de longitud. La máscara de subred 255.255.255.0 en binario es 11111111.11111111.11111111.00000000.
{% endhint %}
