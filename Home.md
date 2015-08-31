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
* 1x DS18B20 1-Wire Digital Thermometer (Sparkfun | Adafruit)
* 1x 4.7k resistor
* 1x 470 ohm resistor
* 1x LED (any colour)


