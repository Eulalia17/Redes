# Problemas de Seguridad con Telnet

Una vez establecida una conexión Telnet, los usuarios pueden realizar cualquier función autorizada en el servidor, como si utilizaran una sesión de línea de comandos en el servidor mismo. Si están autorizados, pueden iniciar y detener procesos, configurar el dispositivo e inclusive apagar el sistema.



Aunque el protocolo Telnet puede requerir que un usuario inicie sesión, no admite el transporte de datos cifrados. Todos los datos intercambiados durante las sesiones de Telnet se transportan como texto normal por la red. Esto significa que los datos pueden ser fácilmente interceptados y entendidos.



El protocolo Secure Shell (SSH) ofrece un método alternativo y seguro para el acceso a servidores. SSH proporciona la estructura para un inicio de sesión remoto seguro y otros servicios de red seguros. También proporciona una autenticación más sólida que Telnet y admite el transporte de datos de sesión mediante cifrado. Como una mejor práctica, los profesionales de red deberían utilizar siempre SSH en lugar de Telnet, cada vez que sea posible.



En la figura se ilustra por qué SSH es más seguro que Telnet. Observe que, cuando se utiliza Telnet, los datos que captura el pirata informático son claramente legibles, mientras que al utilizar SSH, los datos están cifrados y, por lo tanto, son más seguros.

<figure><img src="../../../../../.gitbook/assets/image (245).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Técnico de redes ⇒ Nombre de usuario: cisco; Contraseña: cisco123

Actor malicioso ⇒  Nombre de usuario: cisco; Contraseña: cisco123
{% endhint %}



<figure><img src="../../../../../.gitbook/assets/image (246).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Técnico de redes ⇒ Nombre de usuario: cisco2; Contraseña: cisco456

Actor malicioso ⇒  hgdhxcvghdearwwtdyt764cb ahefbcl ; jseul;
{% endhint %}
