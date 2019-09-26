## Research Papers:

**Poster: Frequency Scaling in Time Synchronization for Wireless Sensor Networks (2018)**

**Farzad Asgarian, Khalil Najafi**

Summary

**Precise synchronization time stamp generation for Bluetooth low energy (2016)**

**Carl C. Rheinländer, Norbert Wehn**

Summary

**CheepSync: A Time Synchronization Service for Resource Constrained Bluetooth LE Advertisers (2016)**

**Sabarish Sridhar, Prasant Misra, Jay Warrior**

Summary: CheepSync is a time synchronization service for BLE devices that is able to handle timing requirements as precise as 10us. This time synchronization is only for BLE advertisement, which is a one-way communication mode that can be held between multiple devices without a formal bonded connection. They use a custom version of the nRF24Cheep beacon for broadcasting and an Android phone as a passive listener.

Critique: CheepSync uses custom hardware for their research, which means that it is not available for public use. In our project, we plan to use widely available, well documented, and commonly used boards with BLE to ensure that time synchronization is available for public use with minimal barriers.


## Software Repositories:


## Hardware Datasheets:

We will be syncing BLE between three different embedded systems devices. Currently, our top candidates include:

* **LaunchPad Development Kit**
* **SensorTag**
* **ESP32**


