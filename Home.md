<!-- Non-breaking space in anchor tags required by Safari, when link comes from another page. -->

This is the project site of the Contiki port for the INGA sensor platform.

For general information about INGA visit the [project website](http://www.ibr.cs.tu-bs.de/projects/inga/).

For general information about Contiki OS see the official [Contiki wiki](https://github.com/contiki-os/contiki/wiki).

## Communication

INGA is equipped with an 802.15.4 radio transceiver and a serial link.
Supported network stacks are 
- **TCP/IPv6**
- **UDP/IPv6**
- **RIME**
- µDTN (available [here](http://git.ibr.cs.tu-bs.de/?p=project-cm-2011-udtn.git)).

## Sensors

INGA is provides these sensors:

- 3 axis accelerometer (ADXL345)
- 3 axis gyroscope (L3G4200D)
- pressure/temperature sensor (BMP085)
- a/d converter (AVR)
- button

Additionally an ADC and an ADC-based battery sensor are implemented.

For using the Contiki sensor interface with these sensors read [[here...|Sensors]]

## Data Storage

The Contiki INGA port currently provides support for two file systems:
The Contiki [[Coffee|Coffee file system]] file system and the common [[FAT32|FAT file system]] file system.

Supported Storage devices:
- **EEPROM** (COFFEE)
- **internal Flash** (COFFEE, requires bootloader support!)
- **onboard Flash module** (FAT/COFFEE)
- **[[SD Card|microSD Card Reader]]** (FAT/COFFEE)

## Getting Started 

* [[Project Setup]]
* [[Node Configuration]]
* [[Compilation Settings]]

## Advanced Topics

* [[Webserver]]

