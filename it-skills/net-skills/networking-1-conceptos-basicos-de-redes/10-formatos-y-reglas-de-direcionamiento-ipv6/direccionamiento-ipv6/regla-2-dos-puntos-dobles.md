# Regla 2 - Dos puntos dobles

La segunda regla para ayudar a reducir la notación de las direcciones IPv6 es que dos puntos dobles (: :) puede reemplazar cualquier cadena única y contigua de uno o más hextetos de 16 bits que consisten en todos los ceros. Por ejemplo, 2001:db8:cafe: 1:0:0:0:1 (0 iniciales omitidos) podría representarse como 2001:db8:cafe:1: :1. Los dos puntos dobles (: :) se utilizan en lugar de los hextetos de tres ceros (0: 0: 0).

Los dos puntos dobles (::) se pueden utilizar solamente una vez dentro de una dirección; de lo contrario, habría más de una dirección resultante posible. Cuando se utiliza junto con la técnica de omisión de ceros iniciales, la notación de direcciones IPv6 generalmente se puede reducir de manera considerable. Esto se suele conocer como “formato comprimido”.

Aquí hay un ejemplo del uso incorrecto del dos puntos dobles: 2001:db8: :abcd: :1234.

Los dos puntos dobles se utilizan dos veces en el ejemplo anterior. Aquí están las posibles expansiones de esta dirección de formato comprimido incorrecto:

* 2001:db8::abcd:0000:0000:1234
* 2001:db8::abcd:0000:0000:0000:1234
* 2001:db8:0000:abcd::1234
* 2001:db8:0000:0000:abcd::1234

Si una dirección tiene más de una cadena contigua de hextetos, todos 0, la práctica recomendada es usar los dos puntos dobles (::) en la cadena más larga. Si las cadenas son iguales, la primera cadena debe usar los dos puntos dobles (::).



| **Recomendado**                                         | **Comprimido / espacios**           |
| ------------------------------------------------------- | ----------------------------------- |
| `2001 : 0db8 : 0000 : 1111 : 0000 : 0000 : 0000 : 0200` | `2001 : db8 : 0 : 1111 : : 200`     |
| `2001 : 0db8 : 0000 : 0000 : ab00 : 0000 : 0000 : 0000` | `2001 : db8 : 0 : 0 : ab00 : :`     |
| `2001 : 0db8 : aaaa : 0001 : 0000 : 0000 : 0000 : 0000` | `2001 : db8 : aaaa : 1 : :`         |
| `fe80 : 0000 : 0000 : 0000 : 0123 : 4567 : 89ab : cdef` | `fe80 : : 123 : 4567 : 89ab : cdef` |
| `fe80 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0001` | `fe80 : : 1`                        |
| `0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0001` | `:: 1`                              |
| `0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000` | `::`                                |
