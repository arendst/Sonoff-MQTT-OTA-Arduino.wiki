## Prerequisite
Install the ESP8266 Arduino development environment from [esp8266 Arduino](https://github.com/esp8266/Arduino). The software is tested on a Windows PC with Arduino IDE versions 1.6.5r5, 1.6.8, 1.6.9 and 1.6.10 and esp8266 Arduino versions 2.1.0, 2.2.0 and 2.3.0.

- I prefer a standalone version of the IDE allowing easy ESP8266 file manipulation. This can be achieved by downloading the Arduino IDE ZIP file for non admin install. After unzipping and before executing ```arduino.exe``` add an empty directory called ```portable```
- Follow the procedure to install the ESP8266 Arduino development environment
- Copy the ```sonoff``` directory to your sketchfolder

Download and unzip the [pubsubclient](https://github.com/knolleary/pubsubclient) MQTT library into directory ```portable\sketchbook\libraries``` and rename to pubsubclient. Update default values in file ```pubsubclient\src\PubSubClient.h```  
- Change ```MQTT_MAX_PACKET_SIZE``` from 128 to at least 256  
- Change ```MQTT_KEEPALIVE``` from 15 to 120  

Install php and a local web server (ie apache) for OTA and copy directory ```api``` in webroot.

If you want to be able to upload the OTA file from the IDE to your web server perform the following changes to the Arduino IDE environment:

- Copy file ```espupload.py``` to directory ```portable\packages\esp8266\hardware\esp8266\2.3.0\tools``` and change LOCALADDR to refer to your web server
- Replace files ```boards.txt``` and ```platform.txt``` in directory ```portable\packages\esp8266\hardware\esp8266\2.3.0```

This will provide an additional option ```Tools - Upload Using: OTA_upload```.
## Compile and upload
For sonoff select from ```Tools Board Generic ESP8266 Module``` and set the following options:

- Flash Mode: DIO
- Flash Frequency: 40MHz
- Upload Using: Serial
- CPU Frequency: 80MHz
- Flash Size: 1M (64K SPIFFS)
- Debug Port: Disabled
- Debug Level: None
- Reset Method: ck
- Upload Speed: 115200
- Port: Your COM port connected to sonoff

Update ```user_config.h``` with your specific Wifi and MQTT parameters.

Verify source and upload once to sonoff using the serial connection as shown in [Peter Scargill's blog](http://tech.scargill.net/itead-slampher-and-sonoff). 
<img alt="Connection diagram" src="https://github.com/arendst/arendst.github.io/blob/master/media/ProgramESP8266.jpg" height="260" /> 

**Do not connect AC power during the flash cable connection**. 

Verify and upload an OTA image to your web server with option ```Upload Using: OTA_upload```.

Since version 1.0.26 you also may use sonoffs web server and upload the file directly.

Enable debug messages by selecting option Tools Debug Port: Serial.