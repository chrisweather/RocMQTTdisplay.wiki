Copyright (c) 2020-2021, Christian Heinrichs. All rights reserved.

# Roc-MQTT-Display

**Welcome to the Roc-MQTT-display Wiki!**
**The content will be updated and completed soon, stay tuned!**

Dynamic Passenger Information system for Model Railroad Stations controlled by Rocrail.
Communicates with Rocrail via MQTT messages.
A Wemos D1 mini ESP8266 and a TCA9548A I2C Multiplexer can drive up to eight 0.91" 128x32
I2C OLED displays. 
Several D1 mini can run together so the total number of displays is not limited.

## 1. Architecture
 ![Roc-MQTT-Display Architecture](https://github.com/chrisweather/RocMQTTdisplay/blob/main/doc/RocMQTTDisplay_Architecture.jpg)



## 2. Requirements

### Hardware for one Roc-MQTT-Display controller
-	1x   Lolin Wemos D1 mini, Lolin Wemos D1 mini pro or a clone of them. It should be an ESP8266 with min. 4MB memory
-	1x   I2C Multiplexer TCA9548A
-	1-8x   OLED Displays 0.91“ 128x32 I2C

### Software
-	https://github.com/chrisweather/RocMQTTdisplay
-	MQTT broker in your network segment (on Raspberry Pi, Windows, Linux, …) 
-	Rocrail or another source that can generate the required MQTT messages

## 3. Wiring

![Roc-MQTT-Display Wiring](https://github.com/chrisweather/RocMQTTdisplay/blob/main/doc/RocMQTTdisplay_Wiring.jpg)


## 4. Rocrail configuration settings to work with Roc-MQTT-Display

File / Rocview Properties…
Enable „UTF-8“


File / Rocrail Properties…
Hostname: Enter here the IP address of your MQTT Broker


File / Rocrail Properties…
Define an MQTT Controller


MQTT Controller Properties


## 5. Installation
* Serial Monitor if needed: 38400 Baud
* Firewall ports for OTA must be allowed
* Install required libraries in your Arduino IDE or the IDE of your choise
* Compile and Upload the RocMQTTdisplay.ino sketch 
* **Important:** Upload the files from the data folder via ‘Tools/ESP8266 LittleFS Data Upload’ !!!
  If this option is not available install the plugin from here: [ESP8266 LittleFS Data Upload Tool](https://github.com/earlephilhower/arduino-esp8266littlefs-plugin)
  Do **NOT** use ‘Tools/ESP8266 Sketch Data Upload’, it will not work. It was for the on ESP8266 deprecated SPIFFS file system.

## 6. Configuration
* Preconfigure 'rmdsec.txt' from the data folder with your WIFI SSID and WIFI Password
* Launch web based configuration via ‘http://your controller IP address’



