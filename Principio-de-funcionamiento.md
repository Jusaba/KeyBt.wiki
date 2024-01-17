El principio de funcionamiento es muy sencillo, el usuario porta una **Llave** de las mencionadas, en circunstancias normales el usuario se encuentra en el domicilio, la **Baliza** tiene registrado el botón como localizado. Si el usuario abandona el domicilio la **Llave** abandona el radio de detección de la **Baliza** y esta, que lo detecta como cambio de estado, desencadena las acciones que se fijen ante el cambio de estado de presencia a ausencia, por ejemplo la conexión de un PIR.

Cuando el usuario regresa al domicilio, la **Baliza** detecta la presencia de la **LLave**, se produce ahora un cambio de estado de ausencia a presencia y desencadena las acciones asignadas a ese cambio de estado, por ejemplo la desconexión de un PIR.

Como que un domicilio normalmente tiene varios residentes y cada uno tendrá su **Llave**, aunque el sistema detecte que un elemento abandona el domicilio no debe desencadenar las acciones asignadas a la ausencia de **Llave** mientras al menos una se encuentre en el domicilio. Por otro lado cada residente, en el domicilio depositará su Llave en una estancia distinta dentro de la casa por lo que el sistema se complica.

Para garantizar que el sistema detecta la existencia de al menos una **Llave** en la vivienda será necesario varias **Balizas** que se puedan comunicar entre ellas, uno de ellas será la **Maestra** que se intentará ubicar en la entrada de la casa y el resto serán **Exclavas** y se distribuirán en la vivienda dando cobertura de detección a todas las estancias.

Las **Exclavas** deberán comunicar a la **Maestra** si en su radio de detección se encuentra alguna **Llave**, con esa información y con la propia del Maestro, este decidirá si hay un cambio de estado de Ausencia a Presencia o viceversa en la vivienda.

Tanto la **Maestra** como la **Exclava** muestrean la existencia de **Llave** en su radio de acción con una frecuencia determinada, la frecuencia depende del estado de la **Baliza**, si la **Baliza** no tiene ninguna **Llave** detectada la frecuencia es rápida con el objetivo de actuar rápido en cuanto detecte presencia de **LLave**, no interesa que haya una frecuencia lenta porque, normalmente, cuando detecte presencia de **LLave** deberá desconectar una alarma de forma inmediata. Cuando la **Baliza** tiene una **Llave** detectada, la freecuencia de muestreo es más lenta, cuando deje de detectar **Llave** deberá conectar una alarma y el tiempo no es tan crítico.

Tanto las **Exclavas** como la **Maestra**,  después de cada escaneo comprueba si ha habido un cambio de estado,  para confirmar el cambio de estado de presencia a ausencia es necesario que la **Baliza** no detecte **LLave**  un numero seguido de veces determinado de forma que haya seguridad de que no existe **Llave** en el radio de acción.

Cuando se produzca un cambio de estado en una **Baliza** el comportamiento de la **Excalva** y la **Maestra** será distinto. La **Exclava** unicamente informará a la **Maestra** del estado, la **Maestra** desencadenará las acciones adecuadas al cambio de estado ( Conectar/desconectar una alarma por ejemplo ). La **Maestra**, para determinar que ha cambiado de estado el sistema entero, tendrá en cuenta el estado local y el de las **Excalvas**.


