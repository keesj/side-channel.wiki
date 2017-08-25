picocom is a very nice and simple terminal emulator.


picocom -b 115200 /dev/ttyUSB0 

picocom -b 115200 /dev/ttyUSB0 


# Force upload via xmodem (as opossed to ymodem)

picocom -b 38400 -s "sz -X" /dev/ttyACM0