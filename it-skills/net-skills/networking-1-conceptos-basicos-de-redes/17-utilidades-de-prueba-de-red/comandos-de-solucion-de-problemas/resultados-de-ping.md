# Resultados de ping

Si los comandos de **ping** enviados tanto al nombre como a la dirección IP son exitosos, pero el usuario aún no puede acceder a la aplicación, lo más probable es que el problema resida en la aplicación en el host de destino. Por ejemplo: quizás no se esté ejecutando el servicio solicitado.



Si no funciona ninguno de los dos comandos ping, es muy probable que el problema sea la conectividad de red en la ruta hacia el destino. De suceder esto, lo habitual es enviar un comando ping a la puerta de enlace predeterminada. Si este comando ping funciona correctamente, el problema no es local. Si el comando ping enviado a la puerta de enlace predeterminada falla, entonces el problema reside en la red local.



En algunos casos, el ping puede fallar pero la conectividad de red no es el problema. Un ping puede fallar debido al cortafuegos en el dispositivo emisor o receptor, o un enrutador en la ruta que está bloqueando los pings.



El comando **ping** básico suele enviar cuatro ecos y esperar respuestas para cada uno. Sin embargo, esto se puede modificar para incrementar su utilidad. Las opciones presentadas en la figura muestran características adicionales disponibles.



```
C:\> ping
 
Usage: ping [-t] [-a] [-n count] [-l size] [-f] [-i TTL] [-v TOS]
            [-r count] [-s count] [[-j host-list] | [-k host-list]]
            [-w timeout] [-R] [-S srcaddr] [-c compartment] [-p]
            [-4] [-6] target_name
 
Options:
    -t             Ping the specified host until stopped.
                   To see statistics and continue - type Control-Break;
                   To stop - type Control-C.
    -a             Resolve addresses to hostnames.
    -n count       Number of echo requests to send.
    -l size        Send buffer size.
    -f             Set Don't Fragment flag in packet (IPv4-only).
    -i TTL         Time To Live.
    -v TOS         Type Of Service (IPv4-only. This setting has been deprecated
                   and has no effect on the type of service field in the IP
                   Header).
    -r count       Record route for count hops (IPv4-only).
    -s count       Timestamp for count hops (IPv4-only).
    -j host-list   Loose source route along host-list (IPv4-only).
    -k host-list   Strict source route along host-list (IPv4-only).
    -w timeout     Timeout in milliseconds to wait for each reply.
    -R             Use routing header to test reverse route also (IPv6-only).
                   Per RFC 5095 the use of this routing header has been
                   deprecated. Some systems may drop echo requests if
                   deprecated. Some systems may drop echo requests if
    -S srcaddr     Source address to use.
    -c compartment Routing compartment identifier.
    -p             Ping a Hyper-V Network Virtualization provider address.
    -4             Force using IPv4.
    -6             Force using IPv6.
 
 
C:\>
```
