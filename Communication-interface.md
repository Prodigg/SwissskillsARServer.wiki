# purpose 

This section describes the communication interface for communication between the PLC and the AR-Device. 

More information about the communication on the PLC side may be found [here](https://github.com/Prodigg/HausaufgabeI4_0/wiki/Communication-with-ARDevice). 

# Communication variables

All variables are bools. 

## lmpRunning

This shows, if the machine is running. 

## lmpStopped

This indecates, that the mashine is stopped.

## lmpError

This indecates, that the machine has an error. 
This signal blinks, when an error occures.

## displayEMStop

This shows, that the EM-Stop has been pressed.

## displayQuittierung

This means, that the Quittierung may be pressed.

## PneumaticOkB20_sensorStatus

This indecates if the sensor "Pneumatic Ok B20" is active. 

## PartTurntablePresentB12_sensorStatus

This indecates if the sensor "Part Turntable Present B12" is active. 

## LinearActuatorLeftB16_sensorStatus

This indecates if the sensor "Linear Actuator Left B16" is active. 

## LinearActuatorRightB17_sensorStatus

This indecates if the sensor "Linear Actuator Right B17" is active. 

## TurntablePositionReachedB13_sensorStatus

This indecates if the sensor "Turntable Position Reached B13" is active. 

## StorageEntranceB5_sensorStatus

This indecates if the sensor "Storage Entrance B5 B12" is active. 

## ConveyorBeltMetalPresentB8_sensorStatus

This indecates if the sensor "Conveyorbelt Metal Present B8" is active. 

## EntranceConveyorBeltB7_sensorStatus

This indecates if the sensor "Entrance Conveyorbelt B7" is active. 

## SensorPartMetalPresentB6_sensorStatus

This indecates if the sensor "Sensor Part Metal Present B6" is active. 

## ERR_PNEU_LOW_PR_402

This means, that the error "ERR_PNEU_LOW_PR_402" is not active.

## ERR_LD_START_LEFT_408_TIMEOUT

This means, that the error "ERR_LD_START_LEFT_408_TIMEOUT" is not active.

## ERR_LD_START_RIGHT_408_TIMEOUT

This means, that the error "ERR_LD_START_RIGHT_408_TIMEOUT" is not active.

## ERR_LD_MOVE_408_TIMEOUT

This means, that the error "ERR_LD_MOVE_408_TIMEOUT" is not active.

## ERR_RT_MOVE_408_TIMEOUT

This means, that the error "ERR_RT_MOVE_408_TIMEOUT" is not active.

## ERR_Y2_MOVE_408_TIMEOUT

This means, that the error "ERR_Y2_MOVE_408_TIMEOUT" is not active.

## ERR_Y2_START_DOWN_408_TIMEOUT

This means, that the error "ERR_Y2_START_DOWN_408_TIMEOUT" is not active.

## ERR_Y2_START_UP_408_TIMEOUT

This means, that the error "ERR_Y2_START_UP_408_TIMEOUT" is not active.

## ERR_Y3_MOVE_408_TIMEOUT

This means, that the error "ERR_Y3_MOVE_408_TIMEOUT" is not active.

## ERR_Y3_START_DOWN_408_TIMEOUT

This means, that the error "ERR_Y3_START_DOWN_408_TIMEOUT" is not active.

## ERR_Y3_START_UP_408_TIMEOUT

This means, that the error "ERR_Y3_START_UP_408_TIMEOUT" is not active.

# implementation

The implementation of the communication interface for the AR-Device side is this: 

```xml 
<VALUESERVER predefined="{&quot;lmpRunning&quot;:&quot;false&quot;,&quot;lmpStopped&quot;:&quot;true&quot;,&quot;lmpError&quot;:&quot;false&quot;,&quot;displayEMStop&quot;:&quot;false&quot;,&quot;displayQuittierung&quot;:&quot;false&quot;,&quot;PneumaticOkB20_sensorStatus&quot;:&quot;false&quot;,&quot;PartTurntablePresentB12_sensorStatus&quot;:&quot;false&quot;,&quot;LinearActuatorLeftB16_sensorStatus&quot;:&quot;false&quot;,&quot;LinearActuatorRightB17_sensorStatus&quot;:&quot;false&quot;,&quot;TurntablePositionReachedB13_sensorStatus&quot;:&quot;false&quot;,&quot;StorageEntranceB5_sensorStatus&quot;:&quot;false&quot;,&quot;ConveyorBeltMetalPresentB8_sensorStatus&quot;:&quot;false&quot;,&quot;EntranceConveyorBeltB7_sensorStatus&quot;:&quot;false&quot;,&quot;SensorPartMetalPresentB6_sensorStatus&quot;:&quot;false&quot;,&quot;ERR_PNEU_LOW_PR_402&quot;:&quot;false&quot;,&quot;ERR_LD_START_LEFT_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_LD_START_RIGHT_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_LD_MOVE_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_RT_MOVE_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_Y2_MOVE_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_Y2_START_DOWN_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_Y2_START_UP_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_Y3_MOVE_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_Y3_START_DOWN_408_TIMEOUT&quot;:&quot;false&quot;,&quot;ERR_Y3_START_UP_408_TIMEOUT&quot;:&quot;false&quot;}">
```
