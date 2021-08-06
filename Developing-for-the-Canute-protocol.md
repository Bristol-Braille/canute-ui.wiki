# Developing for the Canute protocol

We recommend that where possible developers implement support for Canute [using BRLTTY's BrlAPI](https://github.com/Bristol-Braille/canute-ui/wiki#Using_Canute_as_a_display_with_PCs). 

To implement support for the Canute protocol directly see below.


## Sources

- [canute-ui/ui/driver/comms_codes.py](https://github.com/Bristol-Braille/canute-ui/blob/master/ui/driver/comms_codes.py)
- [canute-ui/ui/driver/driver.py](https://github.com/Bristol-Braille/canute-ui/blob/master/ui/driver/driver.py)

For reference (please credit if you find any of the following useful in writing your own implementation):

- [brltty/Drivers/Braille/Canute/brldefs-cn.h](https://github.com/brltty/brltty/blob/master/Drivers/Braille/Canute/brldefs-cn.h)
- [brltty/Drivers/Braille/Canute/braille.c](https://github.com/brltty/brltty/blob/master/Drivers/Braille/Canute/braille.c)

## Definitions

## Framing


