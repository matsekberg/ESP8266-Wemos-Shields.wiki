# Welcome to the ESP8266-Wemos-Shields wiki!

Firmware to use a Sonoff TH10/16 device as a remote relay and temp/humidity sensor with MQTT and WiFi capabilities.

!!! WORK IN PROGRESS !!!

## General

Features:
* Supports OTA update (from Arduino IDE)
* Includes WiFiManager for easy configuration and WiFi configuration.
* Communicates via MQTT.
* Remote maneuvering of relay.
* Supports a number of Wemos shields:
** Reads temperature and humidity from an attached sensor.
** 8x8 LED Matrix shield
** DHT11 shield
** 2815 LED shield
** Button shield
** OLED shield

Runs on this harware:
https://www.itead.cc/wiki/Sonoff_TH_10/16



## Flashing

Flashed in Arduino IDE with these parameters:
* Board:       Generic ESP8266 Module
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