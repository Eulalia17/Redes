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

\[CAPTURA — Portada y tabla de datos de la actividad. Página 1.]

***

## Parte práctica \[5p]

Configura el router que te brindamos de manera que proporcione conexión a la red a dos PC y dos móviles. Para ello:

\[CAPTURA — Panel principal del router TP-Link. Desde aquí se puede consultar el estado de Internet, la red Wi-Fi y los dispositivos conectados, y acceder a las opciones de configuración. Página 2.]

En esta captura podemos ver el panel principal del router TP-Link. Desde aquí podemos consultar el estado de Internet, la red Wi-Fi y los dispositivos conectados. También podemos acceder a las diferentes opciones para configurar el router.

\[CAPTURA — Lista de dispositivos conectados, con nombres, direcciones IP y direcciones MAC. Página 3.]

En esta captura podemos ver una lista de los dispositivos conectados al router, con sus nombres, direcciones IP y direcciones MAC. Esto nos permite saber qué equipos están utilizando nuestra red.

En nuestro caso son los dos PC y los dos móviles.

## Configuración general \[1p]

### 1. Investiga cuál es el servidor de DNS de la red del centro. Configura en el router el servidor DNS 1.1.1.1 o el 8.8.8.8.

\[CAPTURA — Estado de Internet y datos de DNS del centro. Página 3.]

En esta captura hemos visto y comprobado que el servidor DNS del centro es el 192.168.111.1.

\[CAPTURA — Ajustes de LAN con DNS primario 1.1.1.1 y DNS secundario 8.8.8.8. Página 4.]

En esta captura nos encontramos en los ajustes de LAN y lo que hemos hecho es ir al apartado DNS y hemos configurado como DNS primario la 1.1.1.1 y como DNS secundario la 8.8.8.8.

### 2. Configura el servicio de DHCP para proporcionar direcciones IP a los equipos que están conectados al router.

**¿Si tengo que modificar la IP de la LAN qué hacemos?** Se debe cambiar primero la IP de la interfaz LAN del router y después actualizar el rango de direcciones del servidor DHCP para que ambos coincidan en la misma subred.

\[CAPTURA — Configuración del servidor DHCP. Se muestran la dirección IP del router, la máscara de subred, el rango de direcciones y los servidores DNS. Página 4.]

En esta captura aparece la configuración del servidor DHCP. Hemos establecido la dirección IP del router, la máscara de subred y el rango de direcciones que se asignan automáticamente a los dispositivos. También aparecen los servidores DNS configurados.

\[CAPTURA — Lista de clientes DHCP con nombres de dispositivos, direcciones MAC e IP asignadas. Página 5.]

En esta captura mostramos cuáles son los dispositivos conectados; en este caso, clientes, y se puede observar cómo los proporciona comenzando por la 192.168.0.100 hasta la 192.168.0.104 y podría llegar a seguir hasta el límite que hemos establecido, que es hasta la 199.

## WIFI \[1p]

### 3. Red de invitado: investiga si el router dispone de 2.4GHz y 5GHz. De ser así, configura dos redes:

#### 1. El acceso a invitado por la 2.4GHz

\[CAPTURA — Ajustes de la red Wi-Fi de invitados y nombres de red (SSID). Página 5.]

En la imagen podemos ver los ajustes de la red Wi-Fi de invitados. Aparecen diferentes nombres de red (SSID) que podemos configurar desde el router. En nuestro caso, el equipo solamente permite utilizar la banda de 2,4 GHz.

Hemos comprobado las opciones inalámbricas del router y hemos visto que solamente dispone de la frecuencia de 2,4 GHz. Por este motivo, hemos podido trabajar con esa banda, pero no crear una segunda red de invitados utilizando 5 GHz.

Y la frecuencia de 2,4 GHz ofrece mayor alcance, aunque normalmente tiene menos velocidad que la de 5 GHz.

#### 2. El acceso a la red por la 5GHz

En nuestro router no tenemos 5G.

### 4. Aplica una contraseña segura para acceder a la red Wifi.

\[CAPTURA — Ajustes inalámbricos del router: nombre de red, seguridad WPA/WPA2 Personal, cifrado AES y campo de contraseña. Página 6.]

En esta imagen aparecen los ajustes inalámbricos del router. Podemos observar el nombre de la red, el tipo de seguridad WPA2-PSK, el cifrado AES y el apartado donde se establece la contraseña.

Hemos configurado una contraseña para proteger nuestra red inalámbrica y evitar que personas externas puedan conectarse sin permiso.

Para ello hemos configurado una contraseña para proteger nuestra red inalámbrica y evitar que personas externas puedan conectarse sin permiso.

> **Nota de seguridad:** se ha omitido el valor de la contraseña que aparece visible en la captura original. No conviene publicar credenciales de acceso en documentación compartida.

### 5. Prueba a deshabilitar el acceso a la red wifi a uno de los PC según la MAC del mismo.

\[CAPTURA — Apartado de seguridad y lista negra de dispositivos con la dirección MAC del PC. Página 6.]

En esta captura hemos entrado al apartado de seguridad y hemos cogido la dirección MAC del PC de Eulalia y lo hemos introducido en el apartado de dispositivos en la lista negra y le hemos deshabilitado el wifi.

## Restringir acceso \[1p]

### 6. Investiga si puedes establecer restricciones de acceso a una web (por ejemplo: www.amazon.com) a uno de los dispositivos conectados.

Hemos configurado las restricciones.

\[CAPTURA — Control parental, dispositivo seleccionado y restricción de contenido con www.amazon.com en la lista negra. Página 7.]

En esta captura hemos configurado en el apartado de control parental que el dispositivo, en este caso el PC, durante un tiempo específico no permitiera dejar acceder a la web de Amazon y en nuestro caso lo pusimos en la lista negra.

En mi caso, aunque lo hemos hecho bien, ha habido un fallo en la ejecución que no permitía que la web pudiese ejecutar su restricción y, en vez de restringir, ha permitido el acceso a la web de Amazon.

## Apertura del puerto 80 en el firewall del router \[2p]

### 7. Copia el siguiente código HTML y crea una página web llamada «index.html». O se lo pides a la IA.

1. Modifica el título o `title` y las etiquetas de título `<h1>` y de párrafo `<p>` para personalizarlo.
2. Utiliza el XAMPP como servidor web en un PC del aula.

### 8. Habilita el acceso desde otro equipo (por ejemplo un móvil) a la página creada.

### 9. ¿Cómo puedo habilitar puerto para permitir el acceso a la web desde la WAN?

Para permitir el acceso a WAN, debes configurar el reenvío de puertos (port forwarding) en tu router hacia la IP pública y permisos en el cortafuegos.

Los pasos a seguir:

* **Fija una IP local:** asigna una IP estática al dispositivo que aloja la web.
* **Configura el router:** entra en su panel y crea una regla TCP en Port Forwarding o NAT usando el puerto 80 (HTTP) o 443 (HTTPS) hacia esa IP local.
* **Permite el tráfico en el firewall:** abre ese mismo puerto en el cortafuegos del equipo destino.
* **Verifica tu conexión y seguridad:** confirma que tu operador no use CG-NAT (necesitas IP pública) y prioriza HTTPS para proteger el acceso.

El código HTML que aparece en el documento es:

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

\[CAPTURA — Página web abierta en el PC mediante el servidor local. Página 8.]

\[CAPTURA — Vista de la página web desde un móvil. Página 9.]

\[CAPTURA — XAMPP Control Panel con el servicio Apache iniciado. Página 10.]

\[CAPTURA — Configuración de reenvío de puertos del router TP-Link. Página 10.]

## Otros \[2p]

### 1. Investiga, configura y explica otros tipos de configuraciones que podamos realizar en el router.

Además de las configuraciones realizadas, el router permite utilizar el modo punto de acceso para ampliar la cobertura Wi-Fi, limitar el ancho de banda de los dispositivos, utilizar WPS para facilitar las conexiones y configurar rutas estáticas para comunicar diferentes redes. También dispone de opciones de control parental y reenvío de puertos para administrar el acceso a Internet y permitir conexiones externas a determinados servicios. Lo único que por el tiempo no pudimos configurarlo.

\[CAPTURA — Panel de XAMPP con Apache en ejecución y panel TP-Link con la sección de reenvío NAT. Página 10.]

Nosotros hemos escogido la opción de control parental como otro tipo de configuración.

\[CAPTURA — Panel de TP-Link en Advanced → Parental Controls, con el control parental y la restricción de contenido. Página 11.]

Permite controlar el acceso a Internet de determinados dispositivos, bloquear páginas web y establecer horarios o límites de conexión. Se encuentra en Advanced → Parental Controls.

## Parte teórica \[3p]

Explicaciones breves en un PPT.

## Extras \[2p]

Formato, redacción, ortografía.
