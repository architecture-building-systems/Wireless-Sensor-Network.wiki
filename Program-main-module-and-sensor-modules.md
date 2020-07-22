The following instructions apply to the main module and to the sensor module. These instructions do not apply to the sensor module for heat fluxes since it uses a different microcontroller. Before you start, make sure that you have installed the [Arduino IDE](https://www.arduino.cc/en/Main/Software) with the required libraries. We recommend using the latest versions of the libraries through the Arduino IDE. However, we provide a [backup of the libraries](https://github.com/architecture-building-systems/Wireless-Sensor-Network/tree/master/Miscellaneous/Arduino/libraries) in this repository. Custom libraries for the [sensor modules](https://github.com/architecture-building-systems/Wireless-Sensor-Network/tree/master/Sensor_Node/Sensor_modules/Arduino/SensorModuleClass) and the [payload](https://github.com/architecture-building-systems/Wireless-Sensor-Network/tree/master/Sensor_Node/Main_module/Arduino/PayloadClass) management are included in this repository.
- Connect the ISP-programmer to the main module and the computer

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/main_module_with_isp_programmer.jpg| alt=Main module with ISP-programmer| width=300px]]

- Or connect the ISP-programmer to the sensor module and the computer

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/sensor_module_with_isp_programmer.jpg| alt=Sensor module with ISP-programmer| width=300px]]
- Open the Arduino IDE on your computer
- Under «Tools»
  - Configure the board as «Arduino Pro or Pro Mini»

    [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_select_board_arduino_pro_mini.png| alt=Set board to Arduino Pro Mini| width=300px]]
  - Configure the processor as «ATmega328P (3.3V, 8MHz)»

    [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_select_processor_atmega328p_3.3v.png| alt=Set board to Arduino Pro Mini| width=300px]]
  - Under "Port" select the serial port of the ISP-programmer

    [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_select_port_arduino_pro_mini.png| alt=Select programmer| width=300px]]

  - Under "Programmer" select the respective ISP-programmer

    [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_select_programmer_pro_mini.png| alt=Select programmer| width=300px]]
- Open the Arduino file you want to load onto the main module

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_open_sketch.png| alt=Open sketch| width=300px]]
- Verify the sketch. Proceed to the next step if no error messages appear. Otherwise, install the missing libraries.

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_verify_sketch.png| alt=Open sketch| width=300px]]

- Go to «Sketch» -> «Upload Using Programmer»

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/arduino_ide_upload_sketch_to_atmega328p_with_programmer.png| alt=Open sketch| width=300px]]
