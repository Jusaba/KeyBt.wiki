
La estructura del software es la de cualquier dispositivo conectable a Serverpic.

![](Imagenes/Loop.png)
Se va a comentar en este apartado las funciones particulares de Bluetooth por que el resto son funciones muy evidentes que se pueden analizar facilmente en **Serverpic.h**

Empezamos con el apartado **Setup**

![](Imagenes/Setup.png)

Lo prinmero que tendrán que hacer las **Balizas** es inicializar el Bluetooth, para eso,  incluiremos en **Setup()** las siguientes líneascorrespondientes al bloque **BLEDevice::init**

```
BLEDevice::init("");                 //Inicializamos BLE             
pBLEScan = BLEDevice::getScan();     //Inicia scan
pBLEScan->setAdvertisedDeviceCallbacks(new MyAdvertisedDeviceCallbac());  
pBLEScan->setActiveScan(true);       
pBLEScan->setInterval(100);
pBLEScan->setWindow(99);    

```
MyAdvertisedDeviceCallbac es la función particular que crearemos en **Serverpic.h** para tratar una **Llave** detectada

Aunque el software de **Maestros** y **Exclavos** tendrán funciones comunes si que tendrán ciertas particularidades. De entrada tiene que haber unas reglas para denominar los dispositivos dentro de Serverpic, los **Exclavos** tendrán el mismo nombre y entre ellos se diferenciarán terminando el nombre en **_n** siendo n el número de **Exclavo**. El **Maestro** tendrá el mismo nombre que los **Exclavos** pero acabado en **_m**. Los **Exclavos**, cuando cargan sus parámetros particulares determinarán el nombre del **Maestro** quitando a su nombre la terminación **_n** y añadiéndole la terminación **_m**.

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

Ademas existe un callback a **MyAdvertisedDeviceCallbac()** que como se dijo anteriormente es la función que testea si una **Llave** está registrada

```
	class MyAdvertisedDeviceCallbacks : public BLEAdvertisedDeviceCallbacks
	{
    	void onResult(BLEAdvertisedDevice advertisedDevice)
		{
			if (advertisedDevice.haveManufacturerData() == true)			//Si hay datos de fabricante
			{
				TestIbeacomRegistrado ( advertisedDevice );					//Analizamos si es un boton registrado
			}			
        	return;
    	}

	};

```	

Realmente esa función llama a **TestIbeacomRegistrado()** Que es la que realmente valida una **Llave**. Lo que hace esta función es leer la trama iBeacom obtenida de la **LLave** y analizar si contiene un patrón determinado para validación. El patrón será particular para cada instalación.

El programa principal, cada TestIbeacomRegistrado hace un Scan para leer todos los dispositivos Bluetooth en su radio de acción, y testea a ver si se ha producido un cambio de estado de Presencia a Ausencia o viceversa. Los cirterios de la detección de cambio de estado están explicados en las cabeceras de las funciones **TestCambioEstadoLocal()** y **ActualizaEstadoBalizaLocal()**. Si se produce un cambio de Estado el comportamiento será distinto entre **Maestro** y **Excalvo**, el **Excalvo** se lo notificará al **Maestro** y el **Maestro**, si hay cambio de estado desencadenara las acciones asignadas a cambio de estado del sistema ( habilitar/deshabilitar un PIR, mandar un Mensaje, encender/apagar una camara......) 