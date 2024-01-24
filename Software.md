
La estructura del software es la de cualquier dispositivo conectable a Serverpic.

Se va a comentar en este apartado las funciones particulares de Bluetooth por que el resto son funciones muy evidentes que se pueden analizar facilmente en **Serverpic.h**

Empezamos con el apartado **Setup**

![](Imagenes/Setup.png)

Lo prinmero que tendrán que hacer las **Balizas** es inicializar el Bluetooth, para eso,  incluiremos en **Setup()** las siguientes líneas correspondientes al bloque **BLEDevice::init**

```
BLEDevice::init("");                 //Inicializamos BLE             
pBLEScan = BLEDevice::getScan();     //Inicia scan
pBLEScan->setAdvertisedDeviceCallbacks(new MyAdvertisedDeviceCallbac());  
pBLEScan->setActiveScan(true);       
pBLEScan->setInterval(100);
pBLEScan->setWindow(99);    

```
**MyAdvertisedDeviceCallbac** es la función particular que crearemos en **Serverpic.h** para tratar una **Llave** detectada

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
        cDispositivoMaestro = ((cDispositivo).substring(0, nPos_))+"m";
    }
#endif  
```
En la carga de parametros, el **Exclavo** (KeySlave) para determinar el nombre del **Maestro**, de su propio nombre elimina **_n** y lo sustituye por **_m**.

En **Serverpic.h** se incluyen las siguientes funciones particulares del dispositivo

```
	//-----------------
	//Keybt
	//-----------------
	#define ENDIAN_CHANGE_U16(x) ((((x)&0xFF00) >> 8) + (((x)&0xFF) << 8))	
	void Scan (void);
	boolean TestIbeacomRegistrado (BLEAdvertisedDevice advertisedDevice);
	void ActualizaEstadoBalizaLocal (boolean lEstadoBotonLocal);
	String InvierteUUID (String cUUID);

	boolean KeyBtGetEstado (void);
	boolean KeyBtGetKeyLocal();
	boolean KeyBtGetKeyRemoto();

	String GetCodeKey ();
	void SetCodeKey (String cCodeKey);	

	void SetKeyBtOn (void) { lKeyBt = 1; };
	void SetKeyBtOff (void) { lKeyBt = 0; };
	String GetKeyBt (void) { return ( lKeyBt ? "1" : "0" ); };

	

	//*Funciones para Debug
	void printcUUID (String cUUID, BLEBeacon oBeacon, BLEAdvertisedDevice advertisedDevice);
	void printScan (void);


```

Como se dijo anteriormente,  existe un callback a **MyAdvertisedDeviceCallbac()** que se encarga de analizar si alguna de las **Llaves** encontradas en el escaneo está registrada

```
	class MyAdvertisedDeviceCallbacks : public BLEAdvertisedDeviceCallbacks
	{
    	void onResult(BLEAdvertisedDevice advertisedDevice)
		{
			if (advertisedDevice.haveManufacturerData() == true)			
			{
				TestIbeacomRegistrado ( advertisedDevice );					
			}			
        	return;
    	}

	};

```	

Realmente esa función llama a **TestIbeacomRegistrado()** que es la encargada de validar una **Llave**. Lo que hace esta función es leer la trama iBeacom obtenida de la **LLave** y analizar si contiene un patrón determinado para validación. El patrón será particular para cada instalación y se puede fijar mediante el comando **SetCodeKey**, por ejemplo, para fijar como patron de validación el código 1234-5678 lo haríamos con el siguiente mensaje 

```
	mensaje-:-Keym-:-SetCodeKey-:-1234-5678
```

Pasamos ahora al programa principal, al bloque **loop()**

![](Imagenes/Loop.png)

Hay una temporización para que los **Exclavos** manifiesten la existencia de una **Llave** valida en su radio de acción. El **Remoto** en cada escaneo informa al **Maestro** del resultado del escaneo y resetea la temporización de forma que el flag **lBotonRemoto** se pondra a **0** solo cuando en un tiempo **TiempoTestbtnOnRemoto** milisegundos ningún **Remoto** haya indicado al **Maestro** la existencia de una **LLave** válida. 
 
 ```
   #ifdef KeyMaster    
   if ( millis() > nMiliSegundosTestRemoto + TiempoTestbtnOnRemoto )   
     {
       lBotonRemoto = 0;                                                 
       nMiliSegundosTestRemoto = millis();                               
     }
   #endif
 ```
Los **Exclavos** cuando tienen una llave validada, mandan una orden **KeyOn** al **Maestro** y con esa orden el **Maestro** pone el contador de la temporización a **0** y el flag de detección de **Llave** remota a **1**(**lBotonRemoto**)

```
        if (oMensaje.Mensaje =="KeyOn")								  		{	
           nMiliSegundosTestRemoto = millis();       
           lBotonRemoto = 1;                         
        }
 
```

Despues de testear a los **Remotos** debemos testear la **Báliza**  local,para ello, cada **TestIbeacomRegistrado** milisegundsos se hace un Scan, la **Baliza** lee todos los dispositivos bluetooth en su radio de acción y con **MyAdvertisedDeviceCallbac** se analiza la trama **UUID** de cada uno de ellos,  primero comprueba si tienen formato **ibeacom** y si es así, se comprueba si la trama **UUID** contiene el código **cKey** que se asigno mediante la orden **SetCodeKey** como codigo de seguridad de esta instalacion. Si el resultado del escaneo es positivo, es decir, se ha detectado una *Llave** válida se pone el flag **lBoton** a 1.

Después del escaneo se llama al la función **TestCambioEstadoLocal()** que como se puede intuir, se encarga de comprobar si ha habido un cambio de estado ( de presencia a ausencia o viceversa ). 

Lo primero que hace esa función es llamar a **ActualizaEstadoBalizaLocal()** que lo que hace es actualizar el estado local de la **Báliza** poniendo a **1** o **0** el flag **lEstadoLocal** en función de si hay **Llave** válida detectada en **Local** o **Remoto** o no la hay. Para considerar que no hay **Llave** valida, tiene que haber ausencia de detección dutante **CiclosNoDetect** escaneos seguidos. Despues se devielve el control a **TestCambioEstadoLocal()** que se encarga de comparar el estado actual con el estado del scaneo anterior, si se produce el cambio de estado se desencadenea las acciones deseadas para ese nuevo estado (Aviso telegram, conexion/desconexión alrama,.... )

En el siguiente diagrama se refelja el funcionamiento descrito para cada ciclo de escaneo, no obstante, para una mejor compresnsión es imprescindible analizar las funciones en **Serverpic.h**

![](Imagenes/Bluetooth.png)
