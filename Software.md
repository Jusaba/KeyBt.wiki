Lo primero que debemos hacer es inicializar el Bluetooth, para eso, en el **ino** incluiremos en **Setup()** las siguientes líneas

```
BLEDevice::init("");                 //Inicializamos BLE             
pBLEScan = BLEDevice::getScan();     //Inicia scan
pBLEScan->setAdvertisedDeviceCallbacks(new MyAdvertisedDeviceCallbac());  
pBLEScan->setActiveScan(true);       
pBLEScan->setInterval(100);
pBLEScan->setWindow(99);    

```