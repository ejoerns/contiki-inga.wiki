The INGA platform contains multiple sensors:

- [[Accelerometer]]
- [[Gyroscope]]
- [[Pressure/Temperature sensor]]
- [[Battery sensor]]

Can be controlled with the standard contiki sensor interace

## General Usage

    #include "sensors.h"

### Sensor lookup

The `sensors_find()` method can be used to get a pointer to s specific sensor
that can be identified by a string name.

    struct sensors_sensor *mysensor;
    mysensor = sensors_find("Name");

| Sensor        | Name    |
| ------------- | ------- |
| Accelerometer | "Acc"   |
| Gyroscope     | "Gyro"  |
| Pressure      | "Press" |
| Temperature   | "Temp"  |
| Battery       | "Batt"  |

### Sensor usage

Activate sensor

    SENSORS_ACTIVATE(sensor_name);

Deactivate sensor

    SENSORS_DEACTIVATE(sensor_name);

Configure sensor

    sensor_name.configure(type, value);

Readout sensor
    
    sensor_name.value(NAME);

