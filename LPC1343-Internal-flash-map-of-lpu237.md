## LPC1343 Internal flash map of lpu237 
  - total size : 32K bytes
  - write unit : 1K byets
  - total sectors : 8 sectors( 1 sector = 4096 byets)
  - sector is erase unit.
  - this map applies to callisto, ganymede and europa.
  - map

|address start|address end|size(bytes)|description|
|---|---|---|---|
|0x00000000|0x00000FFF|4K|elpusk hid bootloader area.|
|0x00001000|0x00006FFF|24K|application code area.|
|0x00007000|0x000073FF|1K|for application, system variables area.|
|0x00007400|0x000077FF|1K|for application, HID keymap table.|
|0x00007800|0x00007BFF|1K|for application, PS2 keymap table.|
|0x00007C00|0x00007FFF|1K|for system, reservered.|