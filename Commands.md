The firmware supports a **serial**, **MQTT** and **Web** Man Machine interface. The serial interface is set to 115200 bps except for Sonoff Dual where it is set to 19200 bps. The MQTT commands are constructed as ```cmnd/sonoff/<command>```. Version 2.0.0 allows commands like ```cmnd/sonoff/1/<command>``` to address a specific relay where applicable.

The following commands are recognised by both topic and grouptopic:

Command | Version | Description
------- | ------- | -----------
power | | Show current power state as On or Off
power on | | Turn power On
power off | | Turn power Off
power toggle | | Toggle power
power 1 | | Turn power On
power 0 | | Turn power Off
power 2 | | Toggle power
light | | Show current power state as On or Off
light on | | Turn power On
light off | | Turn power Off
light toggle | | Toggle power
light 1 | | Turn power On
light 0 | | Turn power Off
light 2 | | Toggle power
ledstate | 1.0.13 | Show current led state as On or Off
ledstate on | 1.0.13 | Show power state on led
ledstate off | 1.0.13 | Do not show power state on led
ledstate 1 | 1.0.13 | Show power state on led
ledstate 0 | 1.0.13 | Do not show power state on led
ssid | | Show current Wifi SSId
ssid 1 | | Reset Wifi SSId to ```user_config.h``` value and restart
ssid your-ssid | | Set Wifi SSId and restart
password | | Show current Wifi password
password 1 | | Reset Wifi password to ```user_config.h``` value and restart
password your-password | | Set Wifi password and restart
teleperiod | 1.0.28 | Show current telemetry period in seconds
teleperiod off | 1.0.28 | Disable telemetry messages
teleperiod 0 | 1.0.28 | Disable telemetry messages
teleperiod 1 | 1.0.28 | Reset telemetry period to ```user_config.h``` value
teleperiod your-secs | 1.0.28 | Set telemetry period between 2 and 3600 seconds
status | | Show abbreviated status information
status 0 | 1.0.15 | Show all status information
status 1 | | Show more status information
status 2 | | Show firmware information
status 3 | 1.0.8 | Show syslog information
status 4 | 1.0.8 | Show memory information
status 5 | 1.0.9 | Show network information
status 6 | 1.0.14 | Show MQTT information
status 7 | 1.0.20 | Show Real Time Clock information
seriallog 0 | 1.0.7 | Disable serial logging
seriallog 1 | 1.0.7 | Show only error messages
seriallog 2 | 1.0.7 | Show error and info messages
seriallog 3 | 1.0.7 | Show error, info and debug messages
seriallog 4 | 1.0.7 | Show all messages
weblog 0 | 1.0.27 | Disable web logging
weblog 1 | 1.0.27 | Show only error messages
weblog 2 | 1.0.27 | Show error and info messages
weblog 3 | 1.0.27 | Show error, info and debug messages
weblog 4 | 1.0.27 | Show all messages
syslog 0 | 1.0.7 | Disable syslog logging
syslog 1 | 1.0.7 | Show only error messages
syslog 2 | 1.0.7 | Show error and info messages
syslog 3 | 1.0.7 | Show error, info and debug messages
syslog 4 | 1.0.7 | Show all messages
loghost | 1.0.7 | Show current syslog host
loghost 1 | 1.0.7 | Reset syslog host to ```user_config.h``` value
loghost your-host | 1.0.7 | Set syslog host
logport | 1.0.26 | Show current syslog port
logport 1 | 1.0.26 | Reset syslog port to ```user_config.h``` value
logport your-port | 1.0.26 | Set syslog port between 2 and 32766
grouptopic | | Show current MQTT group topic
grouptopic 1 | | Reset MQTT group topic to ```user_config.h``` value and restart
grouptopic your-grouptopic | | Set MQTT group topic and restart
timezone | | Show current timezone
timezone -12 .. 12 | | Set timezone
timezone 99 | 1.0.20 | Use Daylight Saving parameters from ```user_config.h```
restart 1 | | Restart sonoff
restart 99 | 1.0.23 | Force restart sonoff without config save
reset 1 | | Reset sonoff parameters to ```user_config.h``` values and restart
reset 2 | 1.0.9 | Erase flash, reset sonoff parameters to ```user_config.h``` values and restart
mqtthost | | Show current MQTT host
mqtthost 1 | | Reset MQTT host to ```user_config.h``` value and restart
mqtthost your-host | | Set MQTT host and restart
mqttport | 1.0.22 | Show current MQTT port
mqttport 1 | 1.0.22 | Reset MQTT port to ```user_config.h``` value and restart
mqttport your-port | 1.0.22 | Set MQTT port between 2 and 32766 and restart
mqttuser | 1.0.22 | Show current MQTT user name
mqttuser 1 | 1.0.22 | Reset MQTT user name to ```user_config.h``` value and restart
mqttuser your-user | 1.0.22 | Set MQTT user name and restart
mqttpassword | 1.0.22 | Show current MQTT password
mqttpassword 1 | 1.0.22 | Reset MQTT password to ```user_config.h``` value and restart
mqttpassword your-password | 1.0.22 | Set MQTT password and restart
webserver | 1.0.23 | Show current web server state
webserver 0 | 1.0.23 | Stop web server
webserver 1 | 1.0.23 | Start web server in user mode
webserver 2 | 1.0.23 | Start web server in admin mode
otaurl | | Show current otaurl
otaurl 1 | | Reset otaurl to ```user_config.h``` value
otaurl your-otaurl | | Set otaurl
upgrade 1 | | Download ota firmware from your web server and restart
upload 1 | 1.0.23 | Download ota firmware from your web server and restart
smartconfig 1 | | (Deprecated - use wificonfig) Start smart config for 1 minute
smartconfig 2 | 1.0.22 | (Deprecated - use wificonfig) Start wifi manager (web server at 192.168.4.1)
wificonfig | 1.0.32 | Show current config tool
wificonfig 0 | 1.0.32 | Start current config tool
wificonfig 1 | 1.0.32 | Start smart config for 1 minute and set as current config tool
wificonfig 2 | 1.0.32 | Start wifi manager (web server at 192.168.4.1) and set as current config tool
wificonfig 3 | 1.0.32 | Start WPS config for 1 minute and set as current config tool
savedata | 1.0.35 | Save parameter changes and show current state as Manual, On or every x seconds
savedata on | 1.0.35 | (default) Save parameter changes every second
savedata off | 1.0.35 | Save parameter changes only manually
savedata 1 | 1.0.35 | (default) Save parameter changes every second
savedata 0 | 1.0.35 | Save parameter changes only manually
savedata your-secs | 1.0.35 | Save parameter changes between every 2 and 3600 seconds

The following commands are recognised by topic only:

Command | Version | Description
------- | ------- | -----------
hostname | 1.0.26 | Show current hostname
hostname 1 | 1.0.26 | Reset hostname to ```user_config.h``` value and restart
hostname your-host | 1.0.26 | Set hostname and restart
mqttclient | 1.0.22 | Show current MQTT client
mqttclient 1 | 1.0.22 | Reset MQTT client to ```user_config.h``` value and restart
mqttclient your-client | 1.0.22 | Set MQTT client and restart. May use wildcard %06X to be replaced by last six characters of MAC address
topic | | Show current MQTT topic
topic 1 | | Reset MQTT topic to ```user_config.h``` value and restart
topic your-topic | | Set MQTT topic  AND button topic and restart
buttontopic | 1.0.10 | Show current MQTT button topic
buttontopic 0 | 1.0.10 | Disable use of MQTT button topic
buttontopic 1 | 1.0.10 | Set MQTT button topic to MQTT topic as defined in ```user_config.h```
buttontopic your-topic | 1.0.10 | Set MQTT button topic