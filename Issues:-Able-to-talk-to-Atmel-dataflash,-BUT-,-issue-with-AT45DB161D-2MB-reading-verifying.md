Hi .

Proceeding with this new branch, with support for AT45DB161D , 
i am flashing 2MB firmware. 

With command, 
**python spi_flash_programmer_client.py -d COM4 -l 4096 -f dump.bin write**

i got error 

_C:\>python spi_flash_programmer_client.py -d COM4 -l 4096 -f dump.bin write_
_Connected to 'SPI Flash programmer v1.0'_
_length must be a multiple of the sector size 528_

So i changed it as 

**python spi_flash_programmer_client.py -d COM4 -l 4224 -f dump.bin write**

then,it proceeded with writing the FLASH.

_C:\>python spi_flash_programmer_client.py -d COM4 -l 4224 -f dump.bin write_
_Connected to 'SPI Flash programmer v1.0'_
_[################################] 8/8 - 00:00:03_
_Done_

But i cannot verify it, or read it back.
Also, it it now writing it too much speedily. 2MB file in just 3 seconds ?

**C:\>python spi_flash_programmer_client.py -d COM4 -l 4224 -f dump.bin verify**
_Connected to 'SPI Flash programmer v1.0'_
_Page 0x00000000 invalid          ] 0/8 - 00:00:00_
_Page 0x00000001 invalid          ] 1/8 - 00:00:00_
_Page 0x00000002 invalid          ] 2/8 - 00:00:00_
_Page 0x00000003 invalid          ] 3/8 - 00:00:00_
_Page 0x00000004 invalid          ] 4/8 - 00:00:00_
_Page 0x00000005 invalid          ] 5/8 - 00:00:00_
_Page 0x00000006 invalid##        ] 6/8 - 00:00:00_
_Page 0x00000007 invalid######    ] 7/8 - 00:00:00_
_[################################] 8/8 - 00:00:00_
_Done_

**C:\>python spi_flash_programmer_client.py -d COM4 -l 4096 erase**
_Connected to 'SPI Flash programmer v1.0'_
_length must be a multiple of the sector size 528_
_usage: spi_flash_programmer_client.py [-h] [-d DEVICE] [-f FILENAME]_
                                      _[-l LENGTH] [--rate BAUD_RATE]_
                                      _[--flash-offset FLASH_OFFSET]_
                                      _[--file-offset FILE_OFFSET]_
                                      _{ports,write,read,verify,erase}_

_Interface with an Arduino-based SPI flash programmer_

_positional arguments:_
  _{ports,write,read,verify,erase}_
                        _command to execute_

_optional arguments:_
  _-h, --help            show this help message and exit_
  _-d DEVICE             serial port to communicate with_
  _-f FILENAME           file to read from / write to_
  _-l LENGTH             length to read/write in bytes_
  _--rate BAUD_RATE      baud-rate of serial connection_
  _--flash-offset FLASH_OFFSET_
                        _offset for flash read/write in bytes_
  _--file-offset FILE_OFFSET_
                        _offset for file read/write in bytes_

**C:\>python spi_flash_programmer_client.py -d COM4 -l 4224 erase**
_Connected to 'SPI Flash programmer v1.0'_
_[################################] 8/8 - 00:00:00_
_Done_

I feel, instead of 528 bytes buffer size 512 is better ? as it sounds close to 1024, 4096, instead of 4224 , ?
I mean to say, does this exceed the final size of flash?> or the file size of file to be written ( if it affects it ?) i do not have idea !

(yes i lowered the Baud rate , with no better outcomes).

**There has been advancement. Atleast now, my Atmel Dataflash is being recongized better !!!!**