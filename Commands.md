The firmware supports a **serial**, **MQTT** and **Web** Man Machine interface. The serial interface is set to 115200 bps except for Sonoff Dual where it is set to 19200 bps. The MQTT commands are constructed from MQTT Topic for   ```cmnd/sonoff/<command>``` and MQTT Message for ```<parameter>``` and are NOT case sensitive. Version 2.0.0 allows commands like ```cmnd/sonoff/1/<command>``` to address a specific relay where applicable.

The following command tables are available:
- Commands recognised by both topic and grouptopic
- Commands recognised by topic only
- Additional Domoticz Commands
- Additional Commands recognised by Sonoff Pow only


### Topic and Grouptopic
The following commands are recognised by both topic and grouptopic:

#### Main commands
Command | Version | Description
------- | ------- | -----------
Power | | Show current power state as On or Off
Power on | | Turn power On
Power off | | Turn power Off
Power toggle | | Toggle power
Power 1 | | Turn power On
Power 0 | | Turn power Off
Power 2 | | Toggle power
Light | | Show current power state as On or Off
Light on | | Turn power On
Light off | | Turn power Off
Light toggle | | Toggle power
Light 1 | | Turn power On
Light 0 | | Turn power Off
Light 2 | | Toggle power
LedState | 1.0.13 | Show current led state as On or Off
LedState on | 1.0.13 | Show power state on led
LedState off | 1.0.13 | Do not show power state on led
LedState 1 | 1.0.13 | Show power state on led
LedState 0 | 1.0.13 | Do not show power state on led
<<<<<<< HEAD
Status | | Show abbreviated status information
Status 0 | 1.0.15 | Show all status information
Status 1 | | Show more status information
Status 2 | | Show firmware information
Status 3 | 1.0.8 | Show syslog information
Status 4 | 1.0.8 | Show memory information
Status 5 | 1.0.9 | Show network information
Status 6 | 1.0.14 | Show MQTT information
Status 7 | 1.0.20 | Show Real Time Clock information
Status 8 | 2.0.5 | (Sonoff Pow only) Show Power usage
Status 9 | 2.0.6 | (Sonoff Pow only) Show Power thresholds

#### Wifi Commands
Command | Version | Description
------- | ------- | -----------
SSId | | Show AP1 current Wifi SSId
SSId 1 | | Reset AP1 Wifi SSId to ```user_config.h``` value and restart
SSId \<your-ssid\> | | Set AP1 Wifi SSId and restart
SSId1 | 2.1.2 | Show AP1 current Wifi SSId
SSId1 1 | 2.1.2 | Reset AP1 Wifi SSId to ```user_config.h``` value and restart
SSId1 \<your-ssid\> | 2.1.2 | Set AP1 Wifi SSId and restart
SSId2 | 2.1.2 | Show AP2 current Wifi SSId
SSId2 1 | 2.1.2 | Reset AP2 Wifi SSId to ```user_config.h``` value and restart
SSId2 \<your-ssid\> | 2.1.2 | Set AP2 Wifi SSId and restart
Password | | Show AP1 current Wifi password
Password 1 | | Reset AP1 Wifi password to ```user_config.h``` value and restart
Password \<your-password\> | | Set AP1 Wifi password and restart
Password1 | 2.1.2 | Show AP1 current Wifi password
Password1 1 | 2.1.2 | Reset AP1 Wifi password to ```user_config.h``` value and restart
Password1 \<your-password\> | 2.1.2 | Set AP1 Wifi password and restart
Password2 | 2.1.2 | Show AP2 current Wifi password
Password2 1 | 2.1.2 | Reset AP2 Wifi password to ```user_config.h``` value and restart
Password2 \<your-password\> | 2.1.2 | Set AP2 Wifi password and restart
AP | 2.1.2 | Show current selected Wifi Access Point (AP)
AP 0 | 2.1.2 | Switch to other Wifi Access Point (AP)
AP 1 | 2.1.2 | Select Wifi Access Point 1 (AP)
AP 2 | 2.1.2 | Select Wifi Access Point 2 (AP)
SmartConfig 1 | | (Deprecated - use wificonfig) Start smart config for 1 minute
SmartConfig 2 | 1.0.22 | (Deprecated - use wificonfig) Start wifi manager (web server at 192.168.4.1)
WifiConfig | 1.0.32 | Show current config tool
WifiConfig 0 | 1.0.32 | Start current config tool
WifiConfig 0 | 2.1.2 | Disable wifi config but restart (used with alternate AP)
WifiConfig 1 | 1.0.32 | Start smart config for 1 minute and set as current config tool
WifiConfig 2 | 1.0.32 | Start wifi manager (web server at 192.168.4.1) and set as current config tool
WifiConfig 3 | 1.0.32 | Start WPS config for 1 minute and set as current config tool

#### MQTT Commands
=======
SSId | | Show current Wifi SSId
SSId 1 | | Reset Wifi SSId to ```user_config.h``` value and restart
SSId \<your-ssid\> | | Set Wifi SSId and restart
Password | | Show current Wifi password
Password 1 | | Reset Wifi password to ```user_config.h``` value and restart
Password \<your-password\> | | Set Wifi password and restart
>>>>>>> parent of 1bb7835... Add second AP
TelePeriod | 1.0.28 | Show current telemetry period in seconds
TelePeriod off | 1.0.28 | Disable telemetry messages
TelePeriod 0 | 1.0.28 | Disable telemetry messages
TelePeriod 1 | 1.0.28 | Reset telemetry period to ```user_config.h``` value
TelePeriod \<your-secs\> | 1.0.28 | Set telemetry period between 2 and 3600 seconds
SerialLog 0 | 1.0.7 | Disable serial logging
SerialLog 1 | 1.0.7 | Show only error messages
SerialLog 2 | 1.0.7 | Show error and info messages
SerialLog 3 | 1.0.7 | Show error, info and debug messages
SerialLog 4 | 1.0.7 | Show all messages
WebLog 0 | 1.0.27 | Disable web logging
WebLog 1 | 1.0.27 | Show only error messages
WebLog 2 | 1.0.27 | Show error and info messages
WebLog 3 | 1.0.27 | Show error, info and debug messages
WebLog 4 | 1.0.27 | Show all messages
SysLog 0 | 1.0.7 | Disable syslog logging
SysLog 1 | 1.0.7 | Show only error messages
SysLog 2 | 1.0.7 | Show error and info messages
SysLog 3 | 1.0.7 | Show error, info and debug messages
SysLog 4 | 1.0.7 | Show all messages
LogHost | 1.0.7 | Show current syslog host
LogHost 1 | 1.0.7 | Reset syslog host to ```user_config.h``` value
LogHost \<your-host\> | 1.0.7 | Set syslog host
LogPort | 1.0.26 | Show current syslog port
LogPort 1 | 1.0.26 | Reset syslog port to ```user_config.h``` value
LogPort \<your-port\> | 1.0.26 | Set syslog port between 2 and 32766
GroupTopic | | Show current MQTT group topic
GroupTopic 1 | | Reset MQTT group topic to ```user_config.h``` value and restart
GroupTopic \<your-grouptopic\> | | Set MQTT group topic and restart
Timezone | | Show current timezone
Timezone -12 .. 12 | | Set timezone
Timezone 99 | 1.0.20 | Use Daylight Saving parameters from ```user_config.h```
Restart 1 | | Restart sonoff
Restart 99 | 1.0.23 | Force restart sonoff without config save
Reset 1 | | Reset sonoff parameters to ```user_config.h``` values and restart
Reset 2 | 1.0.9 | Erase flash, reset sonoff parameters to ```user_config.h``` values and restart
MqttHost | | Show current MQTT host
MqttHost 1 | | Reset MQTT host to ```user_config.h``` value and restart
MqttHost \<your-host\> | | Set MQTT host and restart
MqttPort | 1.0.22 | Show current MQTT port
MqttPort 1 | 1.0.22 | Reset MQTT port to ```user_config.h``` value and restart
MqttPort \<your-port\> | 1.0.22 | Set MQTT port between 2 and 32766 and restart
MqttUser | 1.0.22 | Show current MQTT user name
MqttUser 1 | 1.0.22 | Reset MQTT user name to ```user_config.h``` value and restart
MqttUser \<your-user\> | 1.0.22 | Set MQTT user name and restart
MqttPassword | 1.0.22 | Show current MQTT password
MqttPassword 1 | 1.0.22 | Reset MQTT password to ```user_config.h``` value and restart
MqttPassword \<your-password\> | 1.0.22 | Set MQTT password and restart
WebServer | 1.0.23 | Show current web server state
WebServer 0 | 1.0.23 | Stop web server
WebServer 1 | 1.0.23 | Start web server in user mode
WebServer 2 | 1.0.23 | Start web server in admin mode
OtaUrl | | Show current otaurl
OtaUrl 1 | | Reset otaurl to ```user_config.h``` value
OtaUrl \<your-otaurl\> | | Set otaurl
Upgrade 1 | | Download ota firmware from your web server and restart
Upload 1 | 1.0.23 | Download ota firmware from your web server and restart
<<<<<<< HEAD
=======
SmartConfig 1 | | (Deprecated - use wificonfig) Start smart config for 1 minute
SmartConfig 2 | 1.0.22 | (Deprecated - use wificonfig) Start wifi manager (web server at 192.168.4.1)
WifiConfig | 1.0.32 | Show current config tool
WifiConfig 0 | 1.0.32 | Start current config tool
WifiConfig 1 | 1.0.32 | Start smart config for 1 minute and set as current config tool
WifiConfig 2 | 1.0.32 | Start wifi manager (web server at 192.168.4.1) and set as current config tool
WifiConfig 3 | 1.0.32 | Start WPS config for 1 minute and set as current config tool
>>>>>>> parent of 1bb7835... Add second AP
SaveData | 1.0.35 | Save parameter changes and show current state as Manual, On or every x seconds
SaveData on | 1.0.35 | (default) Save parameter changes every second
SaveData off | 1.0.35 | Save parameter changes only manually
SaveData 1 | 1.0.35 | (default) Save parameter changes every second
SaveData 0 | 1.0.35 | Save parameter changes only manually
SaveData \<your-secs\> | 1.0.35 | Save parameter changes between every 2 and 3600 seconds
SaveState | 2.0.3 | Show current SaveState state
SaveState on | 2.0.3 | (default) Save power changes and set relay after restart
SaveState off | 2.0.3 | Do not save power changes and do not set relay after restart
SaveState 1 | 2.0.3 | (default) Save power changes and set relay after restart
SaveState 0 | 2.0.3 | Do not save power changes and do not set relay after restart
ButtonRetain | 2.0.3 | Show current button MQTT retain flag state
ButtonRetain on | 2.0.3 | Set ButtonTopic to Topic and enable MQTT retain flag on button press
ButtonRetain off | 2.0.3 | (default) Disable use of MQTT retain flag
ButtonRetain 1 | 2.0.3 | Set ButtonTopic to Topic and enable MQTT retain flag on button press
ButtonRetain 0 | 2.0.3 | (default) Disable use of MQTT retain flag
MqttUnits | 2.0.5 | Show current MqttUnits state
MqttUnits on | 2.0.5 | Add units to MQTT messages
MqttUnits off | 2.0.5 | (default) Do not show units to MQTT messages
MqttUnits 1 | 2.0.5 | Add units to MQTT messages
MqttUnits 0 | 2.0.5 | (default) Do not show units to MQTT messages
MessageFormat | 2.0.7 | Show current MQTT message format (0 = Legacy, 1 = JSON)
MessageFormat 0 | 2.0.7 | (default) Send legacy messages
MessageFormat 1 | 2.0.7 | Send JSON messages if possible
SwitchMode | 2.0.18 | Show current external switch mode
SwitchMode 0 | 2.0.18 | (default) Set switch mode to TOGGLE
SwitchMode 1 | 2.0.18 | Set switch mode to FOLLOW (0 = Off, 1 = On)
SwitchMode 2 | 2.0.18 | Set switch mode to inverted FOLLOW (0 = On, 1 = Off)


### Topic only
The following commands are recognised by topic only:

Command | Version | Description
------- | ------- | -----------
Hostname | 1.0.26 | Show current hostname
Hostname 1 | 1.0.26 | Reset hostname to ```user_config.h``` value and restart
Hostname \<your-host\> | 1.0.26 | Set hostname and restart
MqttClient | 1.0.22 | Show current MQTT client
MqttClient 1 | 1.0.22 | Reset MQTT client to ```user_config.h``` value and restart
MqttClient \<your-client\> | 1.0.22 | Set MQTT client and restart. May use wildcard %06X to be replaced by last six characters of MAC address
Topic | | Show current MQTT topic
Topic 1 | | Reset MQTT topic to ```user_config.h``` value and restart
Topic \<your-topic\> | | Set MQTT topic  AND button topic and restart
ButtonTopic | 1.0.10 | Show current MQTT button topic
ButtonTopic 0 | 1.0.10 | Disable use of MQTT button topic
ButtonTopic 1 | 1.0.10 | Set MQTT button topic to Topic
ButtonTopic \<your-topic\> | 1.0.10 | Set MQTT button topic


### Domoticz
The following Domoticz commands are recognised:

Command | Version | Description
------- | ------- | -----------
DomoticzInTopic | 2.0.7 | Show current Domoticz MQTT In Topic
DomoticzInTopic 1 | 2.0.7 | Reset Domoticz MQTT In Topic to ```user_config.h``` value and restart
DomoticzInTopic \<your-topic\> | 2.0.7 | Set Domoticz MQTT In Topic and restart
DomoticzOutTopic | 2.0.7 | Show current Domoticz MQTT Out Topic
DomoticzOutTopic 1 | 2.0.7 | Reset Domoticz MQTT Out Topic to ```user_config.h``` value and restart
DomoticzOutTopic \<your-topic\> | 2.0.7 | Set Domoticz MQTT Out Topic and restart
DomoticzUpdateTimer | 2.0.7 | Show current Domoticz update timer value in seconds
DomoticzUpdateTimer off | 2.0.7 | (default) Disable sending interrim Domoticz status
DomoticzUpdateTimer 0 | 2.0.7 | (default) Disable sending interrim Domoticz status
DomoticzUpdateTimer \<your-secs\> | 2.0.7 | Send status to Domoticz between every 1 and 3600 seconds
DomoticzIdx | 2.0.7 | Show current Domoticz relay index
DomoticzIdx off | 2.0.7 | (default) Disable use of Domoticz
DomoticzIdx 0 | 2.0.7 | (default) Disable use of Domoticz
DomoticzIdx \<idx\> | 2.0.7 | Set Domoticz relay index
DomoticzKeyIdx | 2.0.7 | Show current Domoticz key index
DomoticzKeyIdx off | 2.0.7 | (default) Disable use of key index
DomoticzKeyIdx 0 | 2.0.7 | (default) Disable use of key index
DomoticzKeyIdx \<idx\> | 2.0.7 | Set Domoticz key index. To use it you'll need to enable ButtonTopic too


### Sonoff Pow additions
The following additional commands are recognised by Sonoff Pow only:

Command | Version | Description
------- | ------- | -----------
Status 8 | 2.0.5 | Show Power usage
Status 9 | 2.0.6 | Show Power thresholds
PowerLow | 2.0.6 | Show current power low threshold value
PowerLow off | 2.0.6 | (default) Disable power low threshold
PowerLow 0 | 2.0.6 | (default) Disable power low threshold
PowerLow \<watt\> | 2.0.6 | Set power low threshold value
PowerHigh | 2.0.6 | Show current power high threshold value
PowerHigh off | 2.0.6 | (default) Disable power high threshold
PowerHigh 0 | 2.0.6 | (default) Disable power high threshold
PowerHigh \<watt\> | 2.0.6 | Set power high threshold value
VoltageLow | 2.0.6 | Show current voltage low threshold value
VoltageLow off | 2.0.6 | (default) Disable voltage low threshold
VoltageLow 0 | 2.0.6 | (default) Disable voltage low threshold
VoltageLow \<voltage\> | 2.0.6 | Set voltage low threshold value
VoltageHigh | 2.0.6 | Show current voltage high threshold value
VoltageHigh off | 2.0.6 | (default) Disable voltage high threshold
VoltageHigh 0 | 2.0.6 | (default) Disable voltage high threshold
VoltageHigh \<voltage\> | 2.0.6 | Set voltage high threshold value
CurrentLow | 2.0.6 | Show current current low threshold value
CurrentLow off | 2.0.6 | (default) Disable current low threshold
CurrentLow 0 | 2.0.6 | (default) Disable current low threshold
CurrentLow \<milliamps\> | 2.0.6 | Set current low threshold value
CurrentHigh | 2.0.6 | Show current current high threshold value
CurrentHigh off | 2.0.6 | (default) Disable current high threshold
CurrentHigh 0 | 2.0.6 | (default) Disable current high threshold
CurrentHigh \<milliamps\> | 2.0.6 | Set current high threshold value
