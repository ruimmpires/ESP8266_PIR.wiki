# Opportunity
I had one PIR from an old alarm system.
That was it: time to spend and a learning opportunity!

# Objective
Turn the old PIR part of my home automation by sending MQTT messages when alarmed.

# Construction
## MQTT broker
Installed in a RPI2b.
## PIR
Standard Normally Closed (NC) PIR.
When the PIR raises the alarm, 2 connectors open up. I've chosen to power one pin with 3.3v and the other has a 1kOhm pull down resistor. So, when the contacts open, the signal to the ESP will be 0.
## 

# Code
Quite easy code, with a lot of "copying with pride";-)

# Problems
* the RPI2b is not stable and disconnects itself from time to time. Would a RPI3 or RPI4 solve this?
 

# Future improvements 
* better fininshing
* better looking
* smaller footprint
* app consolidating the MQTT messages
* app automating actions upon MQTT messages
* easier access to the ESP8266 after assembling
* more stable server running the MQTT broker
* shorter date format

