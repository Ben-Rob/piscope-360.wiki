Welcome to the piscope-360 wiki!

This wiki will explain specifically how to install/troubleshoot and wire the Raspberry-Pi;
AlongSide with a BoM used in this project


BOM:
* Rpi 3 (https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
* Arduino HAT addon board DC+ stepper motor HAT (https://www.adafruit.com/product/2348)
* 2 12v DC engines (Recovered from an old Tracking telescope.)
* Pi camera.



The application exists in 2 big parts:
## The Agent
Basically the "telescope" listening for control packages to come in

## The client
An Application sending the packages; in this example it's a python application using the keyboard; but it could as well be an android/Iphone app.

## Streaming
sudo apt-get install vlc
