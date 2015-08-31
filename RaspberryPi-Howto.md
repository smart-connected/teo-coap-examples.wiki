This document describes how to connect RaspberryPi with 1-wire temperature sensors to smart-connected.us service.

Connection is achieved with Python client, which can be modified to accomodate the needs of your application

Note: this howto assumes you know how to install RaspberryPi's OS, use SSH and how to read electronic schematics and assemble simple circuits.

## 1. Registering to smart-connected.us

In this step you will create your online account and add definition of your node. Follow the instructions below:

1. Please create and log into your account using the youtube [guide](https://www.youtube.com/watch?v=Wvgxj_ttqS4). 

2. Click on settings menu (little gear sign) and select "Register Node":
![Node registration](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/register_node.png)

3. Enter node name:
![Entering node name](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/node_name.png)

4. Click on "Resources" tab and choose the following settings:

 Name        | CoAP URI     | Value type | Scaling | Refresh type | Delay | Read only 
-------------|--------------|------------|---------|--------------|-------|-----------
 Temperature | /node/temp   | Decimal    | 0       | Periodic     | 60s   | Yes       
 Status      | /node/status | Integer    | 0       | Status       | 15s   | Yes       
 LED         | /node/led    | Integer    | 0       | Connect      | 60s   | No

    To add a new resource click on "+" button.
![Adding node resources](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/node_resources.png)

5. Click "Register". Your node should appear on the list (its status is "offline" for now):
![Node list](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/node_list.png)

6. Click on node's name, and select "Configure node" from settings menu:
![Configure node button](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/configure_node.png)

7. Copy node's serial number from the settings screen and save it for later.
![Node's serial number](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/node_serial.png)
    Optionally you may set your node's location as well.

## 2. Setting up hardware

In this step you will connect thermometer and LED to your RaspberryPi.  You will also add 1-wire support to your RaspberryPi's OS. You will need:
* 1x RaspberryPi with Ethernet port (1B, 1B+ or 2B) and standard accessories: SD card, Ethernet cable, power supply
* 1x DS18B20 1-Wire Digital Thermometer ([Sparkfun](https://www.sparkfun.com/products/245) | [Adafruit](https://www.adafruit.com/products/374))
* 1x 4.7k resistor
* 1x 470 ohm resistor
* 1x LED (any colour)

Follow the instructions below:

1. Install RaspberryPi operating system on an SD card (for example [Raspbian](https://www.raspbian.org/))

2. Assemble the schematic below:
![Circuit schematic](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/sketch_schem.png)

3. You may use breadboard for quick prototyping:
![Breadboard drawing](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/sketch_bb.png)
    Schematics were created with [Fritzing](http://fritzing.org).

4. Insert card into RaspberryPi, plugin Ethernet cable to Raspberry Pi, power up

5. Log in to your RaspberryPi using SSH

6. Now you have to enable 1-wire support in RaspberryPi. First open the file:

        sudo nano /boot/config.txt

    And add the following line at the end of the file:

        dtoverlay=w1-gpio

    Save and close the file and restart the RaspberryPi:

        sudo reboot

    You'll be disconnected from SSH. Connect again and verify 1-wire operation:

        ls /sys/bus/w1/devices/

    Directory listing should look like below:

        28-000006b30e15  w1_bus_master1

    "28-000006b30e15" or similar identifier is your 1-wire thermometer. If you get only "w1_bus_master" it means that thermometer is not detected. Verify the electrical connections and try again.

## 3. Setting up software

In this step you will install the necessary libraries, and run software that connects to smart-connected.us service. Follow the steps below:

1. Verify connectivity to the Internet (ping smart-connected.us)
2. Install packages:

        sudo apt-get install python-dev
        sudo apt-get install python-pip
        sudo pip install txthings
        sudo pip install msgpack-python
        sudo pip install w1thermsensor

3. Install pigpio package by following instructions on its [download page](http://abyz.co.uk/rpi/pigpio/download.html). Installation may take several minutes - be patient.
4. Clone the repository with smart-connected RaspberryPi client:

        git clone https://github.com/smart-connected/teo-coap-examples.git
        cd teo-coap-examples

5. Insert your serial number into teo_coap.py file. First open the file:

        nano teo

    Find line:

        UUID = "A85557F1D0161B9B44F3921AE60C496A6DDDBA79AB22262DA605BAA40E51E93D" #Insert your serial number here

    Replace the "UUID" with the serial number you obtained from node registration in step 1.

6. Run pigpio daemon:

        sudo pigpiod

7. Run smart-connected.us client.
There are two methods to run the client:

  a) As a python script (good for testing):

        python teo_coap.py

    This method is good for preliminary testing - you will see debug messages on the console. However if you logout from RaspberryPi the program will stop running.

  b) With twistd daemonizing tool:

        twistd -y teo_coap.py

    With this method the program will run in the background as a daemon. You won't see debug messages on the console, but you don't have to be logged in for the client to operate.

## 4. Accessing measurements

At this stage your RaspberryPi should be sending temperature measurements to smart-connected.us service. You can now access your data:

1. Log in to smart-connected.us account. Your node should be marked as "online":
![Node online](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/node_online.png)
2. Click on the node and then click on the button "Add widget":
![Add widget](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/add_widget.png)
3. Set parameters for widget:

 Widget type      | Chart                                         
------------------|-----------------------------------------------
 Widget label     | Temperature                                   
 Y axis min value | Min. expected temperature in your application 
 Y axis max value | Max. expected temperature in your application 
 Decimal places   | For DS18B20 "1" is fine  

    The settings should look like below:
![Widget type](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/widget_type.png)

4. Select "Widget measurements" tab and choose data source for the widget - in this case Temperature:
![Widget measurements](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/widget_measurements.png)
5. Now you can access your measurements:
![Chart](https://github.com/smart-connected/teo-coap-examples/blob/master/blob/images/chart.png)              