# KeyBt
El uso principal de un dispositivo KeyBt es detectar la presencia o ausencia de un usuario en un domicilio para el control de acceso.

El sistema utiliza el bluetooth y se compone de dos elementos fundamentales, la **Baliza** y la **Llave**.

La **Baliza** es un dispositivo compatible con Serverpic basado en ESP32 ya que los módulos ESP32 disponen de la facilidad Bluetooth incorporada.

Las **Llaves** son botones/llaveros con módulos nRF52810 o similar que emiten señal Bluetooth BLE detectable por las Balizas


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
