- Before you start:
  - Make sure to use an anti-static mat and an anti-static ground strap wrist band. XBees seem to be very sensitive to ESD.
  - This guide is based on XCTU 6.3.1.
- Install X-CTU from [[digi.com|https://www.digi.com/products/xbee-rf-solutions/xctu-software/xctu]]
- Plug XBee into the SparkFun XBee Explorer board
- Connect SparkFun XBee Explorer USB board with a USB cable to the computer
- Click on «Add devices»

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/screenshot_x-ctu_start.png| alt=X-CTU - Add devices| width=500px]]
- Select the Serial Port of the XBee Explorer USB board and click «Finish»


  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/screenshot_x-ctu_add_radio_module.png| alt=X-CTU - Add radio module| width=250px]]
- Click «Add selected devices»
- Select the XBee you want to program in the left-hand side panel

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/screenshot_x-ctu_select_radio_module.png| alt=X-CTU - Select radio module| width=500px]]
- Click on «Profile» -> Load configuration file

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/screenshot_x-ctu_load_profile.png| alt=X-CTU - Load profile| width=500px]]
- Choose the appropriate XBee configuration file from the repository
  - [XBee configuration file for the gateway](../tree/master/Sensor_Node/Xbee_Profiles)
  - [XBee configuration file for the main module](../tree/master/Gateway/XBee_Profiles)
  - [XBee configuration file for the router node](../tree/master/Router_Node/XBee_Profiles/)
- Change the node identifier manually (optional)
- Write settings to Xbee

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/screenshot_x-ctu_add_node_identifier.png| alt=X-CTU - Change node identifier & upload settings| width=500px]]
- About the naming convention: The XBee profiles were numbered as follows:
  - Coordinator devices were numbered as multiple of hundred, e.g. 100, 200, 300, etc. The XBee profile for coordinator nr. 100 is named «Coordinator_C100.xml». XBees programmed as coordinators are used for the gateways.
  - End device numbers follow the number of coordinators, e.g. 101, 102, 103, etc. these end devices belong to the coordinator 100. The XBee profile for the end device nr. 101 is named «Endnode_E1xx.xml». XBees programmed as end devices are used for the main modules
  - Router nodes start from 80, e.g. 180, 181, 182, etc. the router nodes belong to the coordinator 100. The XBee profile for router node nr. 180 is named «Router_R180x.xml». XBee programmed as routers are used for the router nodes.

# Debugging XBee network
- Connect the XBee module programmed as coordinator to the computer using the SparkFun Explorer USB board.
- Open the XBee module in X-CTU (see above).
- In the top right corner of the X-CTU window, click on the mesh network button.

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/screenshot_x-ctu_debugging_mesh_network.png| alt=X-CTU - X-CTU visualize mesh network| width=500px]]
- Click on «Scan».

  [[https://github.com/architecture-building-systems/Wireless-Sensor-Network/blob/master/Miscellaneous/Images/instructions/screenshot_x-ctu_debugging_mesh_network_scan.png| alt=X-CTU - X-CTU scan mesh network| width=500px]]
- All XBee modules connected to the coordinator will show up.