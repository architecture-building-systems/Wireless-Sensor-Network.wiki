# Setup web server
We recommend using a web hosting service. However, for testing purposes, a web server on a local computer could be used as well. 
## Setup local web server
- XAMPP is an open-source cross-platform web server solution.
- Download XAMPP from [https://www.apachefriends.org/index.html](https://www.apachefriends.org/index.html)
- Install XAMPP.
- Start XAMPP.
- In the XAMPP control panel, start the Apache module and MySQL module
- Test web server
  - Open a web browser and go to 127.0.0.1
  - You should see a welcome page of the XAMPP web server
- To access your local web server from outside your local LAN, the port forwarding on your router needs to be reconfigured.

## Setup MySQL database
- Import database files
  - Go to 127.0.0.1/phpmyadmin
  - In the left-hand side panel click on «New»
  - Enter «ddr» as the database name.
  - Click «Create»
  - Go to «Import»
  - Choose «Web\_Server\MySQL\database\_structure\_v1.sql» from the repository.
  - Leave all other settings as they are.
  - Click «Go» on the bottom of the page
  - Now, you should be able to see the tables of the database in the left-hand side panel. They are named «wsn\_input», «wsn\_input\_raw», «wsn\_measurement\_campaign», and «wsn\_sensor\_module\_type».
- Add a user account to MySQL database
  - In the left-hand side panel, click on the «ddr» database
  - Go to «Privileges»
  - Click to «Add user account» on the bottom.
  - Add «wsn\_user» as username.
  - Add «localhost» as hostname
  - Type a password of your choosing.
  - Re-type your password
  - Check the «Data» in the «Privileges» section.
  - On the very bottom, click on «Go»
- Prime database
  - Before you are able to receive data and log it into the database, the «wsn_sensor_module_type» table needs to be populated. A sample table is available under «Web\_Server\MySQL\database\wsn_sensor_module_type_data.sql». Alternatively, you can create your own sensor module type definitions.
  - Within the phpMyAdmin interface, the above sql-file can imported:
  - Go to the phpMyAdmin interface
  - Select the «wsn_sensor_module_type» table
  - Go to the «Import» tab 
  - Under «File to import» select the file «Web\_Server\MySQL\database\wsn_sensor_module_type_data.sql» from the repository and click «Go» at the bottom

## Setup server-side scripts
- Install PHP scripts
  - Create a new folder called &quot;wsn&quot; in the directory &quot;C:\xampp\htdocs&quot;
  - Copy the content from «Web\_Server\PHP» from the repository to &quot;C:\xampp\htdocs\wsn&quot;
  - Open the script «C:\xampp\htdocs\wsn\config.php» in a text editor.
  - Add the name of the database. ($db\_name = &#39;&#39; &#39;&#39;;)
  - Add the password for the database user ($db\_password = &#39;&#39; &#39;&#39;;)
  - Add the an e-mail address of the admin  ($e\_mail\_address\_admin = &quot;&quot;;)
  - Go to «http://127.0.0.1/vis/isituprightnow\_v4.php»
    - You should now see a table, with red cells. This means that the web server setup is working. However, there is no recent data in the database.