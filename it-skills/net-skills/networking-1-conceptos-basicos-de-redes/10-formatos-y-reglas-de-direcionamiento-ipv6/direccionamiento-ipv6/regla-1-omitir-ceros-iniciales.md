# Regla 1 – Omitir ceros iniciales

La primera regla para ayudar a reducir la notación de las direcciones IPv6 es omitir los ceros iniciales en cualquier hexteto. Aquí hay cuatro ejemplos de formas de omitir ceros a la izquierda:

* `01ab` se puede representar como `1ab`
* `09f0` se puede representar como `9f0`
* `0a00` se puede representar como `a00`
* `00ab` se puede representar como `ab`

Esta regla solo es válida para los ceros iniciales, y NO para los ceros finales; de lo contrario, la dirección sería ambigua. Por ejemplo, el hexteto `"abc"` podría ser `"0abc"` o `"abc0"`, pero no representan el mismo valor.

| Tipo                     | Formato                                               |
| ------------------------ | ----------------------------------------------------- |
| Recomendado              | 2001 : 0db8 : 0000 : 1111 : 0000 : 0000 : 0000 : 0200 |
| Sin ceros a la izquierda | 2001 : db8 : 0 : 1111 : 0 : 0 : 0 : 200               |
| Recomendado              | 2001 : 0db8 : 0000 : 00a3 : ab00 : 0ab0 : 00ab : 1234 |
| Sin ceros a la izquierda | 2001 : db8 : 0 : a3 : ab00 : ab0 : ab : 1234          |
| Recomendado              | 2001 : 0db8 : 000a : 0001 : c012 : 90ff : fe90 : 0001 |
| Sin ceros a la izquierda | 2001 : db8 : a : 1 : c012 : 90ff : fe90 : 1           |
| Recomendado              | 2001 : 0db8 : aaaa : 0001 : 0000 : 0000 : 0000 : 0000 |
| Sin ceros a la izquierda | 2001 : db8 : aaaa : 1 : 0 : 0 : 0 : 0                 |
| Recomendado              | fe80 : 0000 : 0000 : 0000 : 0123 : 4567 : 89ab : cdef |
| Sin ceros a la izquierda | fe80 : 0 : 0 : 0 : 123 : 4567 : 89ab : cdef           |
| Recomendado              | fe80 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0001 |
| Sin ceros a la izquierda | fe80 : 0 : 0 : 0 : 0 : 0 : 0 : 1                      |
| Recomendado              | 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0001 |
| Sin ceros a la izquierda | 0 : 0 : 0 : 0 : 0 : 0 : 0 : 1                         |
| Recomendado              | 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000 |
| Sin ceros a la izquierda | 0 : 0 : 0 : 0 : 0 : 0 : 0 : 0                         |

