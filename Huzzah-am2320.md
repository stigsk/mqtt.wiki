This project incorporates the following elements to realize a durable, wireless, long lasting and Homeassistant friendly temperature/humidity sensor

## Hardware
* Plastic casing
* Adafruit Feather Huzzah ESP8266 Wifi
* Rechargable (Lipo) JST-PH battery 
* AM2320 sensor
* 2x 10K resistors
* Adjustable prototyping board
* Headers/wire/soldering gear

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
In short, the ESP8266 chip comes alive and all applicable objects are initialized. Some delay is added now and then to secure high quality sensor reading, and response for an asynchronous request for current time.
After taking the reading, all the information is wrapped in a two separate json blocks, payload and attributes, which in turn are both published to a mqtt broker. Finally, ESP.deepSleep(sleepTime) is called, and hence the chip goes a sleep for a designated period of time.

## Code
* Arduino - [../huzzah_am2320/huzzah_am2320.ino](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/huzzah_am2320.ino)
* Homeassistant configuration - [../huzzah_am2320/homeassistant_configuration.yaml](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/homeassistant_configuration.yaml)
* Homeassistant customize - [../huzzah_am2320/homeassistant_customize.yaml](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/homeassistant_customize.yaml)
  * Not required, but this is one way to work around a limitation of mqtt sensor platform which is that friendly names cannot be entered manually 

--not complete--