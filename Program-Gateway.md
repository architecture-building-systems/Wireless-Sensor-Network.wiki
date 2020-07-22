### Gateway Mega
- Connect the USB cable to the Arduino Mega.
- Open the Arduino IDE on your computer.
- Under «Tools»
  - Configure the board as «Arduino Mega 2560».

    [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_select_board_arduino_mega.png| alt=Arduino IDE, select board, Arduino Mega 2560| width=300px]]
  - Configure processor as «ATmega2560».

    [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_select_processor_atmega2560.png| alt=Arduino IDE, select processor, ATmega2560| width=300px]]
  - Under "port", select the serial port of the Arduino Mega.

    [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_select_port_arduino_mega.png| alt=Arduino IDE, select port| width=300px]]
- Open the Arduino file you want to load onto the main module.

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_open_sketch.png| alt=Arduino IDE, select sketch| width=300px]]
- Verify the sketch. Proceed to the next step if no error messages appear. Otherwise, install the missing libraries.

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_verify_sketch.png| alt=Open sketch| width=300px]]
- Click «Upload»

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_upload_sketch_to_atmega2560_via_serial.png| alt=Arduino IDE, upload sketch to Arduino Mega| width=300px]]

### Gateway Feather FONA
Warning: We found the Adafruit Feather 32u4 FONA (revision B) to be unreliable, especially in cases with medium to low cellular reception. In these cases, the Feather 32u4 FONA gets stuck in a reset loop. We could not determine the exact cause of these issues. Hence, we are currently using an Arduino Mega and a FONA Mini Cellular GSM breakout board as a gateway (see above).
- The Adafruit Feather 32u4 FONA is not a standard Arduino device. Therefore the Arduino IDE needs to be setup for this board. Setup the Arduino IDE following these instructions: [https://learn.adafruit.com/adafruit-feather-32u4-fona/setup](https://learn.adafruit.com/adafruit-feather-32u4-fona/setup)
- Connect the USB Micro cable to the Feather 32u4 FONA.
- Open the Arduino IDE on your computer.
- Under «Tools»
  - Configure the board as «Adafruit Feather 32u4».
  - Under port, select the serial port of the Feather 32u4 FONA.
- Open the Arduino file you want to load onto the main module.
- Click «Upload»