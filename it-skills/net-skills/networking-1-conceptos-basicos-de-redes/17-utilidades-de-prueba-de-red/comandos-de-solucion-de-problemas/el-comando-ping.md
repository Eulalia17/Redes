# El comando ping

Probablemente la utilidad de red más usada sea ping. La mayoría de los dispositivos habilitados para IP admiten algún tipo de comando **ping** para probar si los dispositivos de red son accesibles o no a través de la red IP.

Si la configuración IP parece estar correctamente configurada en el host local, a continuación vuelva a probar la conectividad de red mediante el comando ping. El comando **ping** puede ir seguido de una dirección IP o del nombre de un host de destino. En el ejemplo, el usuario hace ping a la puerta de enlace predeterminada en 10.10.10.1 y luego hace ping a ww w.cisco.com.



```
C:\> ping 10.10.10.1
 
Pinging 10.10.10.1 with 32 bytes of data:
Reply from 10.10.10.1: bytes=32 time=1ms TTL=64
Reply from 10.10.10.1: bytes=32 time=1ms TTL=64
Reply from 10.10.10.1: bytes=32 time=1ms TTL=64
Reply from 10.10.10.1: bytes=32 time=1ms TTL=64
 
Ping statistics for 10.10.10.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 1ms, Average = 1ms
    
C:\> ping www.cisco.com
 
Pinging e2867.dsca.akamaiedge.net [104.112.72.241] with 32 bytes of data:
Reply from 104.112.72.241: bytes=32 time=25ms TTL=53
Reply from 104.112.72.241: bytes=32 time=25ms TTL=53
Reply from 104.112.72.241: bytes=32 time=27ms TTL=53
Reply from 104.112.72.241: bytes=32 time=24ms TTL=53
 
Ping statistics for 104.112.72.241:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 24ms, Maximum = 27ms, Average = 25ms
 
C:\>
```



Al enviar un comando ping a una dirección IP, se envía un paquete conocido como solicitud de eco a través de la red a la dirección IP especificada. Si recibe la solicitud de eco, el host de destino responde con un paquete denominado respuesta de eco. Si la fuente recibe la respuesta de eco, la respuesta de la dirección IP específica verifica la conectividad. El ping no se realiza correctamente si aparece un mensaje como tiempo de espera de solicitud o falla general.



Si se envía un comando **ping** a un nombre, como www.cisco.com, primero se envía un paquete a un servidor DNS para resolver el nombre en una dirección IP. Una vez obtenida la dirección IP, se reenvía la solicitud de eco a la dirección IP y se continúa el proceso. Si el comando ping enviado a la dirección IP funciona, pero el ping enviado al nombre no, es muy probable que exista un problema con DNS.
