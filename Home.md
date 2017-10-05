# Welcome to the ESP8266 Wemos Shields wiki!

Firmware for a Wemos d1 mini device using Wemos shields with MQTT and WiFi capabilities.

!!! WORK IN PROGRESS !!!

## General

Features:
* Supports OTA update (from Arduino IDE)
* Includes WiFiManager for easy configuration and WiFi configuration.
* Communicates via MQTT.
* Remote maneuvering of relay.
* Supports a number of Wemos shields, [see] [Hardware support]


Runs on this harware:
Wemos d1 mini @ https://www.wemos.cc

## Hardware support

These are the shields supported and what pins they use.   
Not all combinations are allowed due to conflicting pin usage.
For example the 2812LED and/or Relay shields cannot be used while any of the I2C shields are used.
AM2302 cannot be used in combination with DHT11.

 GPIO | Dx  | BMP180 | Button | 2812LED | Relay | DHT12 | AM2302 | DHT11 | Matrix | OLED
 ----:| --- | ------ | ------ | ------- | ----- | ----- | ------ | ----- | ------ | ----
 I2A-addr |     |  0x77  |        |         |       |  0xB8 |        |       |        | 0x3C
  13  | D7  |        |        |         |       |       |        |       |   DIN  |      
  14  | D5  |        |        |         |       |       |        |       |   CLK  |       
   5  | D1  |  SCL   |        |         |   X   |  SCL  |        |       |        |  SCL
   4  | D2  |  SDA   |        |    X    |       |  SDA  |        |       |        |  SDA
   2  | D4  |        |        |         |       |       |     X  |    X  |        |      
   0  | D3  |        |    X   |         |       |       |        |       |        |      

More HW to come:
* PN532 NFC/RFID 

## Flashing

Flashed in Arduino IDE with these parameters:
* Board:       Wemos D1 & R2 mini
* Flash size:  4M (1M SPIFFS)

If flashing OTA, select the port corresponding to the device you want to flash. When uploading enter the password "UPDATE_PW" when requested to.  
If there are errors during the upload, try to enter a wrong password, then the correct one.

## Configuration
Configuration of the firmware is done by a WiFiManager. The device acts as an accesspoint named "Sonoff-Switch-TeHu". Connect to it with a smartphone using password "wificonfig" will start a captive web portal where the configuration can be set.

There are two ways to set the device in configuration mode:
* When the device is initially flashed
* If the button on the device has been touched for more than 5 seconds three times in a row.

These are the parameters that can be configured:

* SSID - the SSID to connect to
* Password - Password to use for connection
* MQTT server URL
* MQTT server port
* MQTT server user
* MQTT server password
* Unit Id - Unique identifier of the device
* Group Id - An optional group id to combine devices with the same group id

## Operation

tbd

## MQTT
The firmware handles three "objects" in the sonoff device; relay, temp sensor and humidity sensor.  
The relay is obviously the internal relay turning on lights or whatever.
The sensors report values on demand or at a specified cycle, vam also be used to maneuver the relay.

### Subscribed topics

#### ping/nodes
When  a message is received on this topic a pong-message will be on the pong topic, see published topics below.

#### action/{unitid}/relay
Enables MQTT messages to turn on, turn off, toggle or query status of the relay.  
Acceptable payloads are: 0, off, 1, on, X, toggle, S, and status.

#### action/{groupid}/relay
Enables MQTT messages to turn on, turn off, toggle or query status of all relays with the same groupid.  
Acceptable payloads are: 0, off, 1, on, X, toggle, S, and status.

#### action/{unitid}/matrix
Enables MQTT messages to control the Matrix shield.  
An empty message clears the LED matrix.
The matrix contains 8x8 LEDs and each LED is addressed with two characters in the message, "00" represents the lower left LED and "77" the upper right. The message must be a number of character pairs representing pixels.
"0011223344556677" will light a diagonal line across the display.
"0010203040506070" a line at the bottom of the display and so on.

### Published topics

#### pong/{unitid}/status
When the device connects to the MQTT broker a message "connected" will be published on this topic.

#### pong/{unitid}/meta
A message containing metadata of the device is published on this topic when a ping-topic message has been received.  
Currently:     {"cfg_version":"004TEHU","mqtt_server":"10.0.1.50","mqtt_port":"1883","unit_id":"thsw1","group_id":"thswgrp1","local_ip":"10.0.1.29","rssi":-59,"chip_id":"3ba253","uptime":15}

#### sensor/{unitid}/temp
Publishes the temperature of a connected AM2301 (DHT21) sensor with two decimals.  

#### sensor/{unitid}/humid
Publishes the humidity of a connected AM2301 (DHT21) sensor with two decimals.

#### event/{unitid}/switch
A message is sent when the button on the device is pressed between 0.1 and 1 second. 
0 if the relay was ON.  
1 if the relay was OFF.  

#### event/{groupid}/switch
A message is sent when the button on the device is pressed longer than 1 second.   
0 if the relay was ON.  
1 if the relay was OFF. 

#### status/{unitid}/relay
A message that is sent whenever the relay changes state.  
0 when the relay turns off.  
1 when the relay turns on.  