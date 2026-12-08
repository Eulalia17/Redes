# El Modelo de Referencia OSI

Hay dos tipos básicos de modelos para describir las funciones que deben estar presentes para que las comunicaciones de red sean exitosas: modelos de protocolo y modelos de referencia.

* Modelo de Protocolo - Este modelo coincide estrechamente con la estructura de un conjunto de protocolos en particular. Una suite de protocolos incluye el conjunto de protocolos relacionados que generalmente proporcionan toda la funcionalidad requerida para que las personas se comuniquen con la red de datos. El modelo TCP/IP es un modelo de protocolos porque describe las funciones que ocurren en cada capa de protocolos dentro de una suite de TCP/IP.
* Modelo de Referencia - Este tipo de modelo describe las funciones que se deben completar en una capa en particular, pero no especifica exactamente cómo se debe realizar una función. Un modelo de referencia no pretende ofrecer un nivel de detalle suficiente para definir en forma precisa la manera en la que cada protocolo debería funcionar en cada capa. El objetivo principal de un modelo de referencia es ayudar a comprender mejor las funciones y los procesos necesarios para las comunicaciones de red.

El modelo de referencia de redes más conocido fue creado por el proyecto Interconexión de Sistemas Abiertos (Open Systems Interconnection -OSI) en la Organización Internacional de Estandarización (ISO). Se usa para diseño de redes datos, especificaciones de funcionamiento y resolución de problemas. Este modelo se conoce comúnmente como el modelo OSI.



| **Capa del modelo OSI** | **Descripción**                                                                                                                                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 7 - Aplicación          | La capa de aplicación contiene protocolos utilizados para comunicaciones proceso a proceso.                                                                                                                                          |
| 6 - Presentación        | La capa de presentación proporciona una representación común de los datos transferidos entre los servicios de la capa de aplicación.                                                                                                 |
| 5 - Sesión              | La capa de sesión proporciona servicios a la capa de presentación para organizar su diálogo y administrar el intercambio de datos.                                                                                                   |
| 4-Transporte            | La capa de transporte define los servicios para segmentar, transferir y reensamblar los datos para las comunicaciones individuales entre terminales.                                                                                 |
| 3 - Red                 | La capa de red proporciona servicios para intercambiar los datos individuales en la red entre terminales identificados.                                                                                                              |
| 2 - Enlacede Datos      | Los protocolos de la capa de enlace de datos describen los métodos para intercambiar tramas de datos entre dispositivos en un medio común.                                                                                           |
| 1- Física               | Los protocolos de la capa física describen los medios mecánicos, eléctricos, funcionales y de procedimiento para activar, mantener y desactivar conexiones físicas para una transmisión de bits hacia y desde un dispositivo de red. |
