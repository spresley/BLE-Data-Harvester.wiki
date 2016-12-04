This Xcode project implements a data harvester that collects data from BLE nodes advertising a specific service. In this case it is the Room Monitor Service.

# Configurable Parameters

There are three configurable parameters when interacting with the Room Sensing Node. These are:  

1. timerPauseInterval - the amount of time the app will pause between scans (currently 10 seconds)  
2. timerScanInterval - the amount of time the app will scan for (currently 2 seconds)  
3. gatherDataInterval - the amount of time the app will wait before collecting data from a node again (currently 60 seconds)  
  

# Accessing Characteristic Values  

Within the FirstViewController the variables rawLightLevel and rawActivityLevel will be updated with the most recently obtained values from the sensor node's _Most Recent Light Level_ and _Most Recent Activity State_ characteristics.