# Packet Tracer - Usar Servicios FTP

En esta actividad, colocará un archivo en un servidor FTP y obtendrá un archivo de un servidor FTP.



{% file src="../../../../../.gitbook/assets/Usar Servicios FTP.pka" %}



## Tabla de direccionamiento

<table data-header-hidden><thead><tr><th valign="bottom"></th><th valign="bottom"></th><th valign="bottom"></th><th valign="bottom"></th></tr></thead><tbody><tr><td valign="bottom">Dispositivo</td><td valign="bottom">Interfaz</td><td valign="bottom">Dirección IP</td><td valign="bottom">Máscara de subred</td></tr><tr><td valign="bottom">Servidor FTP (ftp.pka)</td><td valign="bottom">NIC</td><td valign="bottom">209.165.200.226</td><td valign="bottom">255.255.255.224</td></tr></tbody></table>

## Objetivos

\=    Cargar un archivo al servidor FTP

\=    Descargar un archivo desde el servidor FTP

## Aspectos básicos/Situación

El Protocolo de transferencia de archivos (FTP) es una aplicación comúnmente utilizada para transferir archivos entre clientes y servidores en la red. El servidor está configurado para ejecutar el servicio donde los clientes se conectan, inician sesión y transfieren archivos. FTP utiliza el puerto 21 como puerto de comando del servidor para crear la conexión. A continuación, FTP utiliza el puerto 20 para la transferencia de datos.

En esta actividad, cargará un archivo a un servidor FTP. También descargará un archivo desde un servidor FTP.

## Instrucciones

### Parte 1: Cargar un archivo al servidor FTP

En esta parte, encontrará el archivo sampleFile.txt y lo cargará en un servidor FTP.

#### Paso 1: Ubique el archivo.

a.     Haga click en PC-A.

b.     Haga click en Desktop (Escritorio).

c.     Haga clic en Command Prompt (Símbolo del sistema).

d.     En el indicador, haga clic en `?` para listar los comandos disponibles.

e.     Ingrese `dir` para ver los archivos en la PC. Observe que hay un archivo `sampleFile.txt` en el directorio C:\\

`C:\> dir`



#### Paso 2: Conectarse al servidor FTP.

a.     FTP al servidor FTP en 209.165.200.226 o ftp.pka.

`C:\> ftp 209.165.200.226`

b.     Ingrese el nombre de usuario student y la contraseña class para obtener acceso.



#### Paso 3: Cargar un archivo al servidor FTP

a.     Ingresar `?` para ver los comandos disponibles en el cliente ftp.

`ftp> ?`

`?`

`cd`

`delete`

`dir`

`get`

`help`

`passive`

`put`

`pwd`

`quit`

`rename`



b.     Introduzca dir para ver los archivos disponibles en el servidor.

`ftp> dir`



c.     Introduzca put sampleFile.txt para enviar el archivo al servidor.

`ftp> put sampleFile.txt`



d.     Utilice el comando `dir` nuevamente para listar el contenido del servidor FTP y verificar que el archivo se haya cargado en el servidor FTP.



### Parte 2: Descargar un archivo desde el servidor FTP

También puede descargar un archivo desde un servidor FTP. En esta parte, cambiará el nombre del archivo sampleFile.txt y lo descargará del servidor FTP.

#### Paso 1: Cambie el nombre del archivo a un servidor FTP.

a.     En el indicador ftp>, cambie el nombre del archivo sampleFile.txt a sampleFile\_FTP.txt.

`ftp> rename sampleFile.txt sampleFile_FTP.txt`   &#x20;

b. En el indicador ftp>, ingrese dir para verificar que se haya cambiado el nombre del archivo.



#### Paso 2: Descargar el archivo desde el servidor FTP.

a.     Ingrese el comando get sampleFile\_FTP.txt para recuperar el archivo del servidor.

`ftp> get sampleFile_FTP.txt`

b.     Ingrese `quit` para salir del cliente FTP cuando haya terminado.

c.     Mostrar de nuevo el contenido del directorio en el PC para ver el archivo de imagen desde el servidor FTP.



#### Paso 3: Eliminar el archivo del servidor FTP.

a.     Inicie sesión en el servidor FTP nuevamente para eliminar el archivo sampleFile\_FTP.txt.

b.     Ingrese el comando para eliminar el archivo sampleFile \_FTP.txt del servidor.

##### Pregunta:

¿Qué comando utilizó para eliminar el archivo del servidor FTP?

`ftp> delete sampleFile_FTP.txt`

c.     Ingrese `quit` para salir del cliente FTP cuando haya terminado.
