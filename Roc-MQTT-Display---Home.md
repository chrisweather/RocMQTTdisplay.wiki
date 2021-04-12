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
-	1x   Wemos D1 mini / Wemos D1 mini pro  ESP8266 min. 4MB
-	1x   I2C Multiplexer TCA9548A
-	8x   OLED Displays 0.91“ 128x32 I2C
### Software
-	https://github.com/chrisweather/RocMQTTdisplay
-	MQTT broker in your network (on Raspberry Pi, Windows, Linux, …)
-	Rocrail or another source that can generate the required MQTT messages

## 3. Wiring

![Roc-MQTT-Display Wiring](https://github.com/chrisweather/RocMQTTdisplay/blob/main/doc/RocMQTTdisplay_Wiring.jpg)


