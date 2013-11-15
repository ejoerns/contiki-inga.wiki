![SD Card Slot](http://enricojoerns.de/inga/sd_slot_with_card_cropped_small.png)

INGA provides a microSD card reader that can be used to store sensor data, share configuration data or setup encryption keys.

The `diskio` abstraction layer provides simple blockwise access to the card.

Based on this, support for the common `FAT16/32` file system and the Contiki file system `COFFEE` is implemented.

