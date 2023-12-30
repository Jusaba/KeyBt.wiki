# KeyBt
El uso principal de un dispositivo KeyBt es detectar la presencia o ausencia de un usuario en un domicilio para el control de acceso.

El sistema utiliza el bluetooth y se compone de dos elementos fundamentales, la **Baliza** y la **Llave**.

La **Baliza** es un dispositivo compatible con Serverpic basado en ESP32 ya que los módulos ESP32 disponen de la facilidad Bluetooth incorporada.

Las **Llaves** son botones/llaveros con módulos nRF52810 o similar que emiten señal Bluetooth BLE detectable por las Balizas

## Principio de funcionamiento

El principio de funcionamiento es muy sencillo, el usuario porta una **Llave** de las mencionadas. En circunstancias normales el usuario se encuentra en el domicilio, La Baliza tiene registrado el botón como localizado. Si el usuario abandona el domicilio la Llave abandona el radio de detección de la Baliza y esta lo detecta como cambio de estado y desencadena las acciones que se fijen ante el cambio de estado de presencia a ausencia, por ejemplo la conexión de un PIR.

Cuando el usuario regresa al domicilio, la **Baliza** detecta la presencia de la **LLave**, se produce ahora un cambio de estado de ausencia a presencia y desencadena las acciones asignadas a ese cambio de estado, por ejemplo la desconexión de un PIR.

Como que un domicilio normalmente tiene varios residentes y cada uno tendrá su **Llave**, aunque el sistema detecte que un elemento abandona el domicilio no debe desencadenar las acciones asignadas a la ausencia de Llave mientras al menos una se encuentre en el domicilio. Por otro lado cada residente, en el domicilio depositará su Llave en una estancia distinta dentro de la casa por lo que el sistema se complica.

Para garantizar que el sistema detecta la existencia de al menos una Llave en la vivienda será necesario varias **Balizas** que se puedan comunicar entre ellas, uno de ellas será la **Maestra** que se intentará ubicar en la entrada de la casa y el resto serán **Exclavas** y se distribuirán en la vivienda dando cobertura de detección a todas las estancias.

Las **Exclavas** deberán comunicar a la **Maestra** si en su radio de detección se encuentra alguna **Llave**, con esa información y con la propia del Maestro, este decidirá si hay un cambio de estado de Ausencia a Presencia o viceversa en la vivienda.

## La LLave

La **Llave** consiste en un botoón/llavero basado en el módulo nRF52810 o similar.
Con el programa correspondiente al fabricante de la **Llave** se grabara una UUID con una estructura determinada para que al leerla con la **Baliza** se pueda considerar una **Llave** registrada.
La **Baliza** va scaneando a intervalos determinados los distintos accesorios Blutooth y entre ellos las **Llaves** que puedan existir en la zona de reconocimiento de la **Baliza**

En la siguiente imagen pueden verse distintos modelos de **Llave**

![](Imagenes/Llave.jpg)

## Software

Lo primero que debemos hacer es inicializar el Bluetooth, para eso, en el **ino** incluiremos en **Setup()** las siguientes líneas

```
BLEDevice::init("");                 //Inicializamos BLE             
pBLEScan = BLEDevice::getScan();     //Inicia scan
pBLEScan->setAdvertisedDeviceCallbacks(new MyAdvertisedDeviceCallbac());  
pBLEScan->setActiveScan(true);       
pBLEScan->setInterval(100);
pBLEScan->setWindow(99);    

```
MyAdvertisedDeviceCallbac es la función particular que crearemos en Serverpic.h para tratar una **Llave** detectada

Aunque el software de **Maestros** y **Exclavos** tendrán funciones comunes si que tendrán ciertas particularidades. De entrada tiene que haber unas reglas para denominar los dispositivos dentro de Serverpic, los **Exclavos** tendrán el mismo nombre y entre ellos se diferenciarán terminando el nombre en **_n** siendo n el número de **Exclavo**. El **Maestro** tendrá el mismo nombre que los **Exclavos* pero acabado en **_m**. Los **Exclavos**, cuando cargan sus parámetros particulares determinarán el nombre del **Maestro** quitando a su nombre la terminación **_n** y añadiéndole la terminación **_m**.

Por ejemplo supongamos un sistema de un **Maestro** y dos **Exclavos**, los nombres podrian ser repectivamente **BLELleida_m**, **BLELleida_1** y **BLELleida_2**

El código para resolver el temas de los nombres sería el siguiente

```
                DataConfig aCfg = EpromToConfiguracion ();                                //Leemos la configuracin de la EEprom
                char USUARIO[1+aCfg.Usuario.length()]; 
                (aCfg.Usuario).toCharArray(USUARIO, 1+1+aCfg.Usuario.length());          //Almacenamos en el array USUARIO el nombre de usuario 
                cDispositivo = USUARIO;
                lHomeKit = aCfg.lHomeKit;
                lWebSocket = aCfg.lWebSocket;
                lEstadisticas = aCfg.lEstadisticas;
                #ifdef KeySlave                                                         //Si es exclavo, determinamos el nombre del maestro  
                  if ( (cDispositivo).indexOf("_") > 0  )
                  { 
                    int nPos_ = (cDispositivo).indexOf("_");
                    cDispositivoRemoto = ((cDispositivo).substring(0, nPos_))+"m";
                   }
                #endif  
```


Las ordenes que soportan las  **Balizas** son las siguientes

Para todos los dispositivos

```
    GetKey.- Devuelve la presencia o no de una Llave según los siguientes estados
             Maestro.- Key detectado en esta baliza
                       Key no detectado en esta baliza pero si en una exlcava
                       Key no detectado en el sistema
             Exclavo.- Key detectado en esta baliza
                       Key no detectado en esta baliza

```

Para los **Maestros**

```
