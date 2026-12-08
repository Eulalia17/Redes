# El Modelo TCP/IP

os modelos en capas nos ayudan a ver cómo se integran los diversos protocolos para posibilitar las comunicaciones de red. Este modelo describe el funcionamiento de los protocolos que se produce en cada capa y la interacción con las capas que se encuentran por encima y por debajo de ellas. El modelo en capas presenta muchos beneficios:

* Ayuda en el diseño de protocolos, ya que los protocolos que operan en una capa específica tienen información definida según la cual actúan, y una interfaz definida para las capas superiores e inferiores.
* Fomenta la competencia, ya que los productos de distintos proveedores pueden trabajar en conjunto.
* Hace posible que se implementen cambios tecnológicos en un nivel sin afectar a los demás niveles.
* Proporciona un lenguaje común para describir las funciones y capacidades de networking.

El primer modelo en capas para comunicaciones entre redes se creó a principios de la década de 1970 y se conoce con el nombre de modelo de internet. Define cuatro categorías de funciones que deben estar presentes para que las comunicaciones sean exitosas. El conjunto de protocolos TCP/IP que se utilizan para las comunicaciones por Internet sigue la estructura de este modelo, como se muestra en la tabla. Por esto, es común que al modelo de internet se le conozca como modelo TCP/IP.



| **Capa del modelo TCP/IP** | **Descripción**                                                                 |
| -------------------------- | ------------------------------------------------------------------------------- |
| Aplicación                 | Representa datos para el usuario más el control de codificación y de diálogo.   |
| Transporte                 | Admite la comunicación entre distintos dispositivos a través de diversas redes. |
| Internet                   | Determina el mejor camino a través de una red.                                  |
| Acceso a la red            | Controla los dispositivos del hardware y los medios que forman la red.          |
