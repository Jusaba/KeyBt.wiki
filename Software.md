
La estructura del software es la de cualquier dispositivo conectable a Serverpic.

Lo prinmero que tendrán que hacer las **Balizas** es inicializar el Bluetooth, para eso, en el **ino** incluiremos en **Setup()** las siguientes líneas.

```
BLEDevice::init("");                 //Inicializamos BLE             
pBLEScan = BLEDevice::getScan();     //Inicia scan
pBLEScan->setAdvertisedDeviceCallbacks(new MyAdvertisedDeviceCallbac());  
pBLEScan->setActiveScan(true);       
pBLEScan->setInterval(100);
pBLEScan->setWindow(99);    

```
MyAdvertisedDeviceCallbac es la función particular que crearemos en **Serverpic.h** para tratar una **Llave** detectada

Aunque el software de **Maestros** y **Exclavos** tendrán funciones comunes si que tendrán ciertas particularidades. De entrada tiene que haber unas reglas para denominar los dispositivos dentro de Serverpic, los **Exclavos** tendrán el mismo nombre y entre ellos se diferenciarán terminando el nombre en **_n** siendo n el número de **Exclavo**. El **Maestro** tendrá el mismo nombre que los **Exclavos* pero acabado en **_m**. Los **Exclavos**, cuando cargan sus parámetros particulares determinarán el nombre del **Maestro** quitando a su nombre la terminación **_n** y añadiéndole la terminación **_m**.

Por ejemplo supongamos un sistema de un **Maestro** y dos **Exclavos**, los nombres podrian ser repectivamente **BLELleida_m**, **BLELleida_1** y **BLELleida_2**

El código para resolver el temas de los nombres sería el siguiente

```
DataConfig aCfg = EpromToConfiguracion ();   
char USUARIO[1+aCfg.Usuario.length()]; 
(aCfg.Usuario).toCharArray(USUARIO, 1+1+aCfg.Usuario.length());           
cDispositivo = USUARIO;
lHomeKit = aCfg.lHomeKit;
lWebSocket = aCfg.lWebSocket;
lEstadisticas = aCfg.lEstadisticas;
#ifdef KeySlave  
    if ( (cDispositivo).indexOf("_") > 0  )
    { 
        int nPos_ = (cDispositivo).indexOf("_");
        cDispositivoRemoto = ((cDispositivo).substring(0, nPos_))+"m";
    }
#endif  
```
En la carga de parametros, el **Exclavo** (KeySlave) para determinar el nombre del **Maestro**, de su propio nombre elimina **_n** y lo sustituye por **_m**.

En **Serverpic.h** se incluyen las siguientes funciones particulares del dispositivo

```
	//----------------------------
	//Declaracion de funciones PARTICULARES
	//----------------------------

	#define ENDIAN_CHANGE_U16(x) ((((x)&0xFF00) >> 8) + (((x)&0xFF) << 8))	
	boolean TestIbeacomRegistrado (BLEAdvertisedDevice advertisedDevice);
	void Scan (void);
	void ActualizaEstadoBalizaLocal (boolean lEstadoBotonLocal);


	boolean GetEstado (void);
	boolean GetKey();
	boolean GetKeyRemoto();

	//*Funciones para Debug
	void printcUUID (String cUUID);
	void printcScan (String cUUID);

```