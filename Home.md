Copyright (c) 2020-2021, Christian Heinrichs. All rights reserved.

# Roc-MQTT-Display

**Welcome to the Roc-MQTT-display Wiki!**
**The content will be updated and completed soon, stay tuned!**

### What is Roc-MQTT-Display for?
It's a dynamic Passenger Information system for Model Railroad Stations controlled by Rocrail.
Communicates with Rocrail via MQTT messages.
A Lolin/Wemos D1 mini ESP8266 and a TCA9548A I2C Multiplexer can drive up to eight 0.91" 128x32 I2C OLED displays. 
Several D1 mini controllers can run together so the total number of displays is not limited.
The goal was to create an easy to integrate, non expensive, scalable and flexible system of displays for railroad systems.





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



