The INGA platform contains multiple sensors:

- [[Accelerometer]]
- [[Gyroscope]]
- [[Pressure/Temperature sensor]]
- [[Battery sensor]]

Can be controlled with the standard contiki sensor interace

## General Usage

Activate sensor

    SENSORS_ACTIVATE(sensor_name);

Deactivate sensor

    SENSORS_DEACTIVATE(sensor_name);

Configure sensor

    sensor_name.configure(type, value);

Readout sensor
    
    sensor_name.value(NAME);

