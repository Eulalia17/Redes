---
icon: router
---

# M0370T2A1-RouterFísico

#### Módulo 0370 - Redes

**Código de actividad:** M0370T2A1\
**Ciclo:** ASIX\
**Nombre alumno:** Eulalia Fernández León & David Blanco Villahermosa

##### Resultados de aprendizaje

* **RA3.** Administra commutadors establint opcions de configuració per a la seva integració a la xarxa.
* **RA4.** Administra les funcions bàsiques d’un encaminador (router) establint opcions de configuració per a la seva integració a la xarxa.
* **RA5.** Configura xarxes locals virtuals identificant-ne el camp d’aplicació.

| Dato       | Descripción                       |
| ---------- | --------------------------------- |
| Dedicación | 2 horas                           |
| Referencia | Recursos de campus y bibliografía |
| Actividad  | En parejas                        |
| Entrega    | PPT + Informe en Gitbook          |

##### Objetivo

Configurar un router físico:

* Abrir puertos.
* Habilitar accesos utilizando las MAC de los dispositivos.
* Aplicar seguridad en la Wifi.
* Configurar el DNS y el DHCP – si quiero modificar el DNS y que sea 1.1.1.1 qué hago?

##### Entrega

Se revisa la parte práctica en clase.

***

#### Parte Práctica \[5p]

Configura el router que te brindamos de manera que proporcione conexión a la red a dos PC y dos móviles. Para ello:

\[Captura del panel principal del router TP-Link. Desde aquí se consulta el estado de Internet, la red Wi-Fi y los dispositivos conectados, y se accede a las opciones de configuración. Página 2.]

En esta captura podemos ver el panel principal del router TP-Link. Desde aquí podemos consultar el estado de Internet, la red Wi-Fi y los dispositivos conectados. También podemos acceder a las diferentes opciones para configurar el router.

\[Captura de la lista de clientes conectados al router, con nombre de dispositivo, dirección IP y dirección MAC. Página 3.]

En esta captura podemos ver una lista de los dispositivos conectados al router, con sus nombres, direcciones IP y direcciones MAC. Esto nos permite saber qué equipos están utilizando nuestra red.

En nuestro caso son los dos PC y los dos móviles.

#### Configuración general \[1p]

**1.** Investiga cuál es el servidor de DNS de la red del centro. Configura en el router el servidor DNS 1.1.1.1 o el 8.8.8.8.

\[Captura del estado de Internet del router: conexión conectada, IP dinámica, dirección IP 192.168.111.45, servidor DNS 192.168.111.1 y puerta de enlace 192.168.111.1. Página 3.]

En esta captura hemos visto y comprobado que el servidor DNS del centro es el 192.168.111.1.

\[Captura de los ajustes LAN del router, apartado Servidor DHCP. Se muestran la IP del router 192.168.0.1, máscara 255.255.255.0, DHCP habilitado, rango 192.168.0.100–192.168.0.199 y DNS primario/secundario configurados. Página 4.]

En esta captura nos encontramos en los ajustes de LAN y lo que hemos hecho es ir al apartado DNS y hemos configurado como DNS primario la 1.1.1.1 y como DNS secundario la 8.8.8.8.

**2.** Configura el servicio de DHCP para proporcionar direcciones IP a los equipos que están conectados al router. ¿Si tengo que modificar la IP de la LAN qué hacemos? Se debe cambiar primero la IP de la interfaz LAN del router y después actualizar el rango de direcciones del servidor DHCP para que ambos coincidan en la misma subred.

\[Captura de la configuración del servidor DHCP, con dirección IP del router, máscara de subred, rango de direcciones y servidores DNS. Página 4.]

En esta captura aparece la configuración del servidor DHCP. Hemos establecido la dirección IP del router, la máscara de subred y el rango de direcciones que se asignan automáticamente a los dispositivos. También aparecen los servidores DNS configurados.

\[Tabla/captura de la lista de clientes DHCP: PC15682 — 192.168.0.100; REDMI-Note-15-Pro-5G — 192.168.0.101; PC15682 — 192.168.0.102; Redmi-Note-14-Pro-5G — 192.168.0.103; PC15756 — 192.168.0.104. Se muestran también las direcciones MAC de cada cliente. Página 5.]

En esta captura mostramos cuáles son los dispositivos conectados; en este caso clientes, y se puede observar cómo los proporciona comenzando por la 192.168.0.100 hasta la 192.168.0.104 y podría llegar a seguir hasta el límite que hemos establecido que es hasta la 199.

#### WIFI \[1p]

**3. Red de invitado:** Investiga si el router dispone de 2.4GHz y 5GHz. De ser así, configura dos redes:

1. El acceso a invitado por la 2.4GHz.

\[Captura de los ajustes de red Wi-Fi de invitados: aparecen varios SSID configurables (TP-Link\_2.4G\_254C\_1, TP-Link\_2.4G\_254C\_2 y TP-Link\_2.4G\_254C\_3), junto con opciones de seguridad. Página 5.]

En la imagen podemos ver los ajustes de la red Wi-Fi de invitados. Aparecen diferentes nombres de red (SSID) que podemos configurar desde el router. En nuestro caso, el equipo solamente permite utilizar la banda de 2,4 GHz.

Hemos comprobado las opciones inalámbricas del router y hemos visto que solamente dispone de la frecuencia de 2,4 GHz. Por este motivo, hemos podido trabajar con esa banda, pero no crear una segunda red de invitados utilizando 5 GHz.

Y la frecuencia de 2,4 GHz ofrece mayor alcance, aunque normalmente tiene menos velocidad que la de 5 GHz.

2. El acceso a la red por la 5GHz.

En nuestro router no tenemos 5Ghz.

**4.** Aplica una contraseña segura para acceder a la red Wifi.

\[Captura de los ajustes inalámbricos del router: nombre de la red (SSID), seguridad WPA/WPA2 Personal, versión WPA2-PSK, cifrado AES y opciones de modo, canal y potencia de transmisión. La contraseña que aparece en la captura se omite por ser una credencial de acceso. Página 6.]

En esta imagen aparecen los ajustes inalámbricos del router. Podemos observar el nombre de la red, el tipo de seguridad WPA2-PSK, el cifrado AES y el apartado donde se establece la contraseña.

Hemos configurado una contraseña para proteger nuestra red inalámbrica y evitar que personas externas puedan conectarse sin permiso.

Para ello hemos configurado una contraseña para proteger nuestra red inalámbrica y evitar que personas externas puedan conectarse sin permiso.

**5.** Prueba a deshabilitar el acceso a la red wifi a uno de los PC según la MAC del mismo.

\[Captura de las opciones de Seguridad / Control de Acceso. Se muestra una lista negra con un dispositivo identificado por su dirección MAC y una lista de dispositivos en línea. Página 6.]

En esta captura hemos entrado al apartado de seguridad y hemos cogido la dirección MAC del PC de Eulalia y lo hemos introducido en el apartado de dispositivos en la lista negra y le hemos deshabilitado el wifi.

#### Restringir acceso \[1p]

**6.** Investiga si puedes establecer restricciones de acceso a una web (por ejemplo: www.amazon.com) a uno de los dispositivos conectados.

Hemos configurado las restricciones.

\[Captura del apartado Control Parental: función habilitada, dispositivo bajo control parental identificado como PC15682, descripción «MI PC», y restricción de contenido mediante lista negra con la dirección www.amazon.com. Página 7.]

En esta captura hemos configurado en el apartado de control parental que el dispositivo en este caso el PC durante un tiempo específico no permitiera dejar acceder a la web de amazon y en nuestra caso lo pusimos en la lista negra.

En mi caso aunque lo hemos hecho bien ha habido un fallo en la ejecución que no permitía que la web pudiese ejecutar su restricción y en vez de restringir, ha permitido el acceso a la web de amazon.

#### Apertura del puerto 80 en el firewall del router \[2p]

**7.** Copia el siguiente código html y crea una página web llamada «index.html». O se lo pides a la IA.

1. Modifica el título o title y las etiquetas de título `<h1>` y de párrafo `<p>` para personalizarlo.
2. Utiliza el XAMPP como servidor web en un PC del aula.

**8.** Habilita el acceso desde otro equipo (por ejemplo un móvil) a la página creada.

**9. ¿Cómo puedo habilitar puerto para permitir el acceso a la web desde la WAN?** Para permitir el acceso a WAN, debes configurar el reenvío de puertos (port forwarding) en tu router hacia la IP pública y permisos en el cortafuegos.

Los pasos a seguir:

* Fija una IP local: asigna una IP estática al dispositivo que aloja la web.
* Configura el router: entra en su panel y crea una regla TCP en Port Forwarding o NAT usando el puerto 80 (HTTP) o 443 (HTTPS) hacia esa IP local.
* Permite el tráfico en el firewall: abre ese mismo puerto en el cortafuegos del equipo destino.
* Verifica tu conexión y seguridad: confirma que tu operador no use CG-NAT (necesitas IP pública) y prioriza HTTPS para proteger el acceso.

\[Fragmento de código HTML de ejemplo mostrado en la diapositiva:]

```html
<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>
</head>
<body>

<h1>This is a Heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

\[Imagen del fragmento HTML con la estructura básica de una página web. Página 8.]

#### Otros \[2p]

**1.** Investiga, configura y explica otros tipos de configuraciones que podamos realizar en el router.

Además de las configuraciones realizadas, el router permite utilizar el modo punto de acceso para ampliar la cobertura Wi-Fi, limitar el ancho de banda de los dispositivos, utilizar WPS para facilitar las conexiones y configurar rutas estáticas para comunicar diferentes redes. También dispone de opciones de control parental y reenvío de puertos para administrar el acceso a Internet y permitir conexiones externas a determinados servicios. Lo único que por el tiempo no pudimos configurarlo.

#### Parte teórica \[3p]

Explicaciones breves en un PPT.

#### Extras \[2p]

Formato, redacción, ortografía.
