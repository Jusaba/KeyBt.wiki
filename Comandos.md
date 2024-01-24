# Comandos
Para este dispositivo existen varios bloques de comandos en funcín dle hardware utilizado.
Lo básico del módulño es la detección de **Llaves** Bluetooth pero se puede ampliar el sistema con un pir, una sirena.... cafa funcionalidad incorporada deberá tener sus propios comandos

## Comandos Key Bluetooth

Hay que distinguier entre ordenes de **Maestro** y ordenes comunes de **Maestro** y **Exclavo**  

Los comandos del **Maestro** son los siguientes:

```
KeyOn.- Pone el flag de detección en remoto a 1 e inicia temporizador remoto
KeyOff.- Pone el flag de deteccion en remoto a 0 e inicia temporizador remoto
SetCodeKey.-  Fija el codigo de validacion de llave para esta instalacion 
GetCodeKeyt.- Devuelve el codigo de validacion de esta instalacion

```

Los comandos comunes para **Maestros** y **Exclavos** son los siguintes:

```
GetKey.- Devuelve si existe deteccion de Key en Sistema (si es master) y/o   en modulo si es Master o Slave
SetCodeKey.-  Fija el codigo de validacion de llave para esta instalacion 
GetCodeKeyt.- Devuelve el codigo de validacion de esta instalacion
EnableKeyBt.- Habilita la detección de Llave Bluetooth
DisableKeyBt.- Habilita la detección de Llave Bluetooth
GetKeyBt.- Devuelve con 1/0 si la detección de Llave Bluetooth esta habilitada o deshabilitada
```

A parte de estos comandos, tanto los **Maestros** como los **Exclavos** disponen de todos los comandos de servicio de **Serverpic**