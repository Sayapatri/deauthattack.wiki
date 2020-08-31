
***
# ESP8266 Deauther
  # Installation Guide
   
Hardware Requirements
  
 1. Nodemcu board(esp8266)
 2.USB Micro for nodemcu board
 For Nodemcu Board I always recommend the v1.0 (might be sold under a different version number).
It's the board from Amica. It is cheap, breadboard friendly and uses the cp2102, 
a better alternative to the old CH340 USB to serial chip.

Software Requirements
You can install software into esp8266 in two ways
 1.using flash tool to upload(flash) .bin file into esp8266 board
 2.using arduinoIDE to compile and upload it into esp8266 board
 
       Using flash tool 

NodeMCU flasher is a firmware programmer for NodeMCU DEVKIT V0.9.
You can use it to program NodeMCU DEVKIT or your own ESP8266 board.
you MUST set GPIO0 to LOW before programming, and NodeMCU DEVKIT V0.9 will do it automatically
make sure that your esp8266 dev board (nodemcu) is connected to you pc

   > download the necessary flash tools files from [here](https://github.com/Sayapatri/deauthattack/tree/master/flashtool)
   > select folder Win32/Win64 according to your computer OS bit
   > open release folder and run espflasher.exe file.
> select the COM port you Nodemcu is connected to.
![image](https://github.com/Sayapatri/deauthattack/blob/master/flashtool/Resources/Images/NodeMCU-Flasher-Begin.png)

> go to config and select your .bin file at 0x000000. and flash  it