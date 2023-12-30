# KeyBt
El uso principal de un dispositivo KeyBt es detectar la presencia o ausencia de un usuario en un domicilio para el control de acceso.

El sistema utiliza el bluetooth y se compone de dos elementos fundamentales, la **Baliza** y la **Llave**.

La **Baliza** es un dispositivo compatible con Serverpic basado en ESP32 ya que los módulos ESP32 disponen de la facilidad Bluetooth incorporada.

Las **Llaves** son botones/llaveros con módulos nRF52810 o similar que emiten señal Bluetooth BLE detectable por las Balizas


## Software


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
