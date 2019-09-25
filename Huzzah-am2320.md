This project incorporates the following elements to realize a durable, wireless, long lasting and Homeassistant friendly temperature/humidity sensor

## Hardware
* [Plastic casing 90x43X39 mm](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/images/IMG_1023.png)
* Adafruit Feather Huzzah ESP8266 Wifi
* [Rechargable (Lipo) JST-PH battery](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/images/IMG_1024.png) 
* [AM2320 sensor](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/images/IMG_1027.png)
* 2x 10K resistors
* [Adjustable prototyping board](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/images/IMG_1025.png)
* [Headers](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/images/IMG_1026.png)
* wire and soldering gear

## Arduino libraries
* Wifi - ESP8266WiFi
* Sensor - Adafruit_AM2320
* Time
  * WiFiUdp
  * NTPClient(!)
* Mqtt
  * WiFiClient - Mqtt
  * PubSubClient - Mqtt
  * ArduinoJson - Mqtt

## Description
In short, the ESP8266 chip comes alive and all applicable objects are initialized. Some delay is added to secure a high quality sensor reading, and also  the response from an asynchronous ntp request.
After the reading is secured, all the the applicable data is wrapped inside two separate json blocks, payload and attributes. In turn these are both published to a mqtt broker under different topics respectively. The main reason for publishing related data under different mqtt topics is that the Homeassistant mqtt sensor platform can only associate additional attributes to a state if they originate from a separate topic. Finally, ESP.deepSleep(sleepTime) is called, and the chip goes to sleep for the designated period of time. 

## Code
* Arduino - [../huzzah_am2320/huzzah_am2320.ino](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/huzzah_am2320.ino)
* Homeassistant - mqtt configuration
  * [../huzzah_am2320/homeassistant_configuration.yaml](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/homeassistant_configuration.yaml)
* Homeassistant - customize friendly names of mqtt states
  * [../huzzah_am2320/homeassistant_customize.yaml](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/homeassistant_customize.yaml)
  * Not required, but this is one way to work around a limitation of mqtt sensor platform which is that friendly names cannot be entered manually 

## Breadboard
![Huzzah am2320 breadboard](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/huzzah_am2320_bb.png)
--not complete--