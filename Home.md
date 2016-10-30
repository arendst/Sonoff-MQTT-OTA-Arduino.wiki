<img alt="Sonoff" src="https://github.com/arendst/arendst.github.io/blob/master/media/sonoff.jpg" height="200" align="right" /> 
## Sonoff-MQTT-OTA-Arduino
Provide ESP8266 based Sonoff, Sonoff Dual, Sonoff TH10/TH16 and ElectroDragon IoT Relay with Serial, Web and MQTT control allowing 'Over the Air' or OTA firmware updates using Arduino IDE.

## Supported hardware devices
Version 2.0 supports the following devices with Serial, Web and MQTT control:
<img alt="Sonoff" src="https://github.com/arendst/arendst.github.io/blob/master/media/sonoff_th.jpg" height="320" align="right" /> 
- [itead Sonoff](https://www.itead.cc/sonoff-wifi-wireless-switch.html)
- [itead Sonoff SV](https://www.itead.cc/sonoff-sv.html)
- [itead Sonoff Dual controlling both relays](https://www.itead.cc/sonoff-dual.html)
- [itead Sonoff TH10/TH16 with temperature sensor](https://www.itead.cc/sonoff-th.html)
- [itead Sonoff Pow (Experimental until tested)](https://www.itead.cc/sonoff-pow.html)
- [itead S20 Smart Socket](https://www.itead.cc/smart-home/smart-socket-eu.html)
- [Electrodragon IoT Relay Board but relay 1 only](http://www.electrodragon.com/product/wifi-iot-relay-board-based-esp8266/)

## Features
The following features are available:
- Multiple devices can be addressed by ```grouptopic```
- Firmware upload by OTA or via web page upload
- Expanded Status messages
- UDP syslog messages can be filtered on program name starting with ```ESP-```
- The button can send a different MQTT message defined with ```buttontopic```
- Initial Wifi setup by user_config.h, Serial, Smartconfig, Wifi manager or WPS config
- A web server provides control of Sonoff and contains a firmware upload facility
- Support for Electrodragon controlling relay 1 by button 1
- Support for DHTxx or DS18B20 temperature sensors as used in Sonoff TH10/TH16
- Telemetry data can be send using optional different prefix from status messages
- Native Domoticz support
