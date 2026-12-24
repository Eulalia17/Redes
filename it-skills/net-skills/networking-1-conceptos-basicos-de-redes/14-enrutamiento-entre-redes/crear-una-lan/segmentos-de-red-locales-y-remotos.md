# Segmentos de Red Locales y Remotos

En una red LAN, es posible colocar todos los hosts en una sola red local o dividirlos en varias redes conectadas por un dispositivo de la capa de distribución. Cómo se determina esta ubicación depende de los resultados deseados.

*   Todos los hosts en un segmento en local: Si todos los hosts están en una única red local, cada host podrá ser visto por todos los demás hosts. Esto es así porque hay un dominio de difusión, y los hosts utilizan ARP para encontrarse.

    En un diseño de red simple, puede resultar beneficioso tener todos los hosts en una sola red local. Sin embargo, a medida que la red crece, el aumento del tráfico disminuye el rendimiento y la velocidad de la red. En este caso, puede resultar beneficioso trasladar algunos hosts a una red remota.

    Ventajas de un único segmento local:

    * Apto para redes simples
    * Menos complejidad y menor costo de red
    * Permite que otros dispositivos "vean" los dispositivos
    * Transferencia de datos más rápida; comunicación más directa
    * Facilita el acceso de los dispositivos

    Desventajas de un solo segmento local:

    * Todos los hosts están en un dominio de difusión que ocasiona más tráfico en el segmento y puede ralentizar el rendimiento de la red.
    * Es más difícil implementar QoS
    * Es más difícil implementar seguridad

<figure><img src="../../../../../.gitbook/assets/image (236).png" alt=""><figcaption></figcaption></figure>



* Hosts en un segmento remoto: Colocar hosts adicionales en una red remota disminuirá el impacto de las demandas de tráfico. Sin embargo, los hosts de una red no podrán comunicarse con los hosts de la otra red sin el uso del enrutamiento. Los enrutadores aumentan la complejidad de la configuración de la red y pueden generar latencia o retraso en los paquetes enviados de una red local a la otra. &#x20;
  * Ventajas:
    * Más apropiado para redes más grandes y complejas
    * Divide los dominios de difusión y disminuye el tráfico
    * Puede mejorar el rendimiento en cada segmento
    * Hace las máquinas invisibles para quienes se encuentran en otros segmentos de la red local
    * Puede proporcionar más seguridad
    * Puede mejorar la organización de la red
  * Desventajas:
    * Requiere el uso de enrutamiento (capa de distribución)
    * El enrutador puede ralentizar el tráfico entre segmentos
    * Más complejidad y gastos (requiere un enrutador)

<figure><img src="../../../../../.gitbook/assets/image (237).png" alt=""><figcaption></figcaption></figure>
