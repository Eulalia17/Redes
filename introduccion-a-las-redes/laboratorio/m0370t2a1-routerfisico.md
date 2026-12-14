---
icon: router
---

# M0370T2A1-RouterFísico

## Datos de la actividad

| Campo      | Información                                        |
| ---------- | -------------------------------------------------- |
| Módulo     | 0370 - Redes                                       |
| Código     | M0370T2A1                                          |
| Ciclo      | ASIX                                               |
| Alumnado   | Eulalia Fernández León y David Blanco Villahermosa |
| Dedicación | 2 horas                                            |
| Referencia | Recursos de campus y bibliografía                  |
| Actividad  | En parejas                                         |
| Entrega    | PPT + informe en GitBook                           |

### Resultados de aprendizaje

* **RA3.** Administra commutadors establint opcions de configuració per a la seva integració a la xarxa.
* **RA4.** Administra les funcions bàsiques d’un encaminador (router) establint opcions de configuració per a la seva integració a la xarxa.
* **RA5.** Configura xarxes locals virtuals identificant-ne el camp d’aplicació.

## Objetivo

Configurar un router físico:

* Abrir puertos.
* Habilitar accesos utilizando las MAC de los dispositivos.
* Aplicar seguridad en la Wi-Fi.
* Configurar el DNS y el DHCP. Si quiero modificar el DNS y que sea 1.1.1.1, ¿qué hago?

### Entrega

Se revisa la parte práctica en clase.



## Parte práctica \[5p]

Configura el router que te brindamos de manera que proporcione conexión a la red a dos PC y dos móviles. Para ello:

<figure><img src="../../.gitbook/assets/image (222).png" alt=""><figcaption></figcaption></figure>

En esta captura podemos ver el panel principal del router TP-Link. Desde aquí podemos consultar el estado de Internet, la red Wi-Fi y los dispositivos conectados. También podemos acceder a las diferentes opciones para configurar el router.

<figure><img src="../../.gitbook/assets/image (223).png" alt=""><figcaption></figcaption></figure>

En esta captura podemos ver una lista de los dispositivos conectados al router, con sus nombres, direcciones IP y direcciones MAC. Esto nos permite saber qué equipos están utilizando nuestra red.

En nuestro caso son los dos PC y los dos móviles.

## Configuración general \[1p]

### 1. Investiga cuál es el servidor de DNS de la red del centro. Configura en el router el servidor DNS 1.1.1.1 o el 8.8.8.8.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.53.52.png" alt="" height="183" width="258">

En esta captura hemos visto y comprobado que el servidor DNS del centro es el 192.168.111.1.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.54.17.png" alt="" height="346" width="549">

En esta captura nos encontramos en los ajustes de LAN y lo que hemos hecho es ir al apartado DNS y hemos configurado como DNS primario la 1.1.1.1 y como DNS secundario la 8.8.8.8.

### 2. Configura el servicio de DHCP para proporcionar direcciones IP a los equipos que están conectados al router.

**¿Si tengo que modificar la IP de la LAN qué hacemos?** Se debe cambiar primero la IP de la interfaz LAN del router y después actualizar el rango de direcciones del servidor DHCP para que ambos coincidan en la misma subred.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.54.41.png" alt="" height="339" width="400">

En esta captura aparece la configuración del servidor DHCP. Hemos establecido la dirección IP del router, la máscara de subred y el rango de direcciones que se asignan automáticamente a los dispositivos. También aparecen los servidores DNS configurados.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.55.19.png" alt="" height="313" width="597">

En esta captura mostramos cuáles son los dispositivos conectados; en este caso, clientes, y se puede observar cómo los proporciona comenzando por la 192.168.0.100 hasta la 192.168.0.104 y podría llegar a seguir hasta el límite que hemos establecido, que es hasta la 199.

## WIFI \[1p]

### 3. Red de invitado: investiga si el router dispone de 2.4GHz y 5GHz. De ser así, configura dos redes:

#### 1. El acceso a invitado por la 2.4GHz

<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.55.46.png" alt="" height="294" width="422">

En la imagen podemos ver los ajustes de la red Wi-Fi de invitados. Aparecen diferentes nombres de red (SSID) que podemos configurar desde el router. En nuestro caso, el equipo solamente permite utilizar la banda de 2,4 GHz.

Hemos comprobado las opciones inalámbricas del router y hemos visto que solamente dispone de la frecuencia de 2,4 GHz. Por este motivo, hemos podido trabajar con esa banda, pero no crear una segunda red de invitados utilizando 5 GHz.

Y la frecuencia de 2,4 GHz ofrece mayor alcance, aunque normalmente tiene menos velocidad que la de 5 GHz.

#### 2. El acceso a la red por la 5GHz

En nuestro router no tenemos 5G.

### 4. Aplica una contraseña segura para acceder a la red Wifi.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.56.07.png" alt="" height="227" width="522">

En esta imagen aparecen los ajustes inalámbricos del router. Podemos observar el nombre de la red, el tipo de seguridad WPA2-PSK, el cifrado AES y el apartado donde se establece la contraseña.

Hemos configurado una contraseña para proteger nuestra red inalámbrica y evitar que personas externas puedan conectarse sin permiso.

Para ello hemos configurado una contraseña para proteger nuestra red inalámbrica y evitar que personas externas puedan conectarse sin permiso.

{% hint style="info" icon="shield-quartered" %}
**Nota de seguridad:** se ha omitido el valor de la contraseña que aparece visible en la captura original. No conviene publicar credenciales de acceso en documentación compartida.
{% endhint %}



### 5. Prueba a deshabilitar el acceso a la red wifi a uno de los PC según la MAC del mismo.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.56.31.png" alt="" height="196" width="643">

En esta captura hemos entrado al apartado de seguridad y hemos cogido la dirección MAC del PC de Eulalia y lo hemos introducido en el apartado de dispositivos en la lista negra y le hemos deshabilitado el wifi.

## Restringir acceso \[1p]

### 6. Investiga si puedes establecer restricciones de acceso a una web (por ejemplo: www.amazon.com) a uno de los dispositivos conectados.

Hemos configurado las restricciones.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.56.51.png" alt="" height="411" width="546">

En esta captura hemos configurado en el apartado de control parental que el dispositivo, en este caso el PC, durante un tiempo específico no permitiera dejar acceder a la web de Amazon y en nuestro caso lo pusimos en la lista negra.

En mi caso, aunque lo hemos hecho bien, ha habido un fallo en la ejecución que no permitía que la web pudiese ejecutar su restricción y, en vez de restringir, ha permitido el acceso a la web de Amazon.

## Apertura del puerto 80 en el firewall del router \[2p]

7\. Copia el siguiente código HTML y crea una página web llamada «index.html». O se lo pides a la IA.

1. Modifica el título o `title` y las etiquetas de título `<h1>` y de párrafo `<p>` para personalizarlo.
2. Utiliza el XAMPP como servidor web en un PC del aula.

8\. Habilita el acceso desde otro equipo (por ejemplo un móvil) a la página creada.

9\. ¿Cómo puedo habilitar puerto para permitir el acceso a la web desde la WAN?

Para permitir el acceso a WAN, debes configurar el reenvío de puertos (port forwarding) en tu router hacia la IP pública y permisos en el cortafuegos.

Los pasos a seguir:

* **Fija una IP local:** asigna una IP estática al dispositivo que aloja la web.
* **Configura el router:** entra en su panel y crea una regla TCP en Port Forwarding o NAT usando el puerto 80 (HTTP) o 443 (HTTPS) hacia esa IP local.
* **Permite el tráfico en el firewall:** abre ese mismo puerto en el cortafuegos del equipo destino.
* **Verifica tu conexión y seguridad:** confirma que tu operador no use CG-NAT (necesitas IP pública) y prioriza HTTPS para proteger el acceso.



<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.58.03.png" alt="" height="331" width="643">

Puesta en marcha del servidor web local (XAMPP): Panel de control de XAMPP v3.3.0 donde se observa el módulo Apache iniciado y en ejecución (`running`), escuchando en los puertos 80 y 443 para alojar localmente la página web de documentación de la práctica.



<img src="../../.gitbook/assets/Pasted image 2026-12-14 15.58.42.png" alt="" height="760" width="356">

Configuración de redirección de puertos (Port Forwarding / NAT) en el router: Interfaz de administración avanzada del router TP-Link (`192.168.0.1`), en el apartado Reenvío NAT > Servidores Virtuales. Se muestra una regla activa para el servicio HTTP (puerto externo 80 y puerto interno 80, protocolo TCP) redirigida hacia la dirección IP interna 192.168.0.103 (el equipo que aloja el servidor web).



<img src="../../.gitbook/assets/Pasted image 2026-12-14 16.00.21.png" alt="" height="412" width="643">

Verificación del acceso local desde el PC servidor: Vista desde el navegador web de escritorio accediendo a la página _"Práctica: Configuración del Router SOHO"_ a través de la dirección local (`localhost/REDES/`), comprobando la correcta visualización de los parámetros generales (IP LAN `192.168.0.1` e IP WAN `192.168.111.45`).



<img src="../../.gitbook/assets/Pasted image 2026-12-14 16.00.58.png" alt="" height="159" width="643">

Comprobación de acceso desde un dispositivo cliente en la red: Captura desde un teléfono móvil conectado a la red del router accediendo a la documentación web mediante la dirección IP del servidor (`192.168.0.103`), verificando que el servicio web es accesible correctamente desde otros dispositivos de la red.



## Otros \[2p]

### 1. Investiga, configura y explica otros tipos de configuraciones que podamos realizar en el router.

Además de las configuraciones realizadas, el router permite utilizar el modo punto de acceso para ampliar la cobertura Wi-Fi, limitar el ancho de banda de los dispositivos, utilizar WPS para facilitar las conexiones y configurar rutas estáticas para comunicar diferentes redes. También dispone de opciones de control parental y reenvío de puertos para administrar el acceso a Internet y permitir conexiones externas a determinados servicios. Lo único que por el tiempo no pudimos configurarlo.

Nosotros hemos escogido la opción de control parental como otro tipo de configuración.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 16.04.30.png" alt="" height="569" width="643">

Permite controlar el acceso a Internet de determinados dispositivos, bloquear páginas web y establecer horarios o límites de conexión. Se encuentra en Advanced → Parental Controls.

## Parte teórica \[3p]

Explicaciones breves en un PPT.

## Extras \[2p]

Formato, redacción, ortografía.
