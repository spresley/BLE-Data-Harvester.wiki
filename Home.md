This Xcode project implements a data harvester that collects data from BLE nodes advertising a specific service. In this case it is the Room Monitor Service.

# Configurable Parameters

There are three configurable parameters when interacting with the Room Sensing Node. These are:  

1. timerPauseInterval - the amount of time the app will pause between scans (currently 10 seconds)  
2. timerScanInterval - the amount of time the app will scan for (currently 2 seconds)  
3. gatherDataInterval - the amount of time the app will wait before collecting data from a node again (currently 60 seconds)
