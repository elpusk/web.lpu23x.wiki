## MH1902T Internal flash map of lpu237 
  - total size : 1M bytes
  - total pages : 256x16 pages( 1 page = 256 bytes)
  - page is write unit.
  - total sectors : 256 sectors( 1 sector = 4096 byets or 16 pages)
  - sector is erase unit.
  - this map applies from v2.0 himalia.
  - map

|address start|address end|size(bytes)|description|
|---|---|---|---|
|0x01000000|0x01000FFF|4K|chip bootloader area.|
|0x01001000|0x01008FFF|32K|elpusk hid bootloader area.|
|0x01009000|0x01099FFF|580K|application code area.|
|0x0109A000|0x0109AFFF|4K|local storage control area.|
|0x0109B000|0x010FEFFF|400K|local storage area. = 100 sectors|
|0x010FF000|0x010FFFFF|4K|for application, system variables area.|