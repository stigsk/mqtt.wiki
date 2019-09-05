This project incorporates the following elements to realize a durable, wireless, long lasting and Homeassistant friendly temperature/humidity sensor

Hardware
* Plastic casing
* Adafruit Feather Huzzah ESP8266 Wifi
* Rechargable (Lipo) JST-PH battery 
* AM2320 sensor
* 2x 10K resistors
* Adjustable prototyping board
* Headers/wire/soldering gear

Software
* ESP8266WiFi - Wifi
* Adafruit_AM2320 - Sensor
* NTPClient - Time
* WiFiClient - Time
* WiFiUdp - Time
* PubSubClient - Mqtt
* ArduinoJson - Mqtt

Code
* Arduino - [../huzzah_am2320/huzzah_am2320.ino](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/huzzah_am2320.ino)
* Homeassistant configuration - [../huzzah_am2320/homeassistant_configuration.yaml](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/homeassistant_configuration.yaml)
* Homeassistant customize - [../huzzah_am2320/homeassistant_customize.yaml](https://github.com/stigsk/mqtt/blob/master/huzzah_am2320/homeassistant_customize.yaml)