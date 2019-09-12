The following software and hardware are required to set up a Raspberry Pi with the Horizon GUI. Interacting with the Pi can be done directly with a USB keyboard, or remotely via SSH on another machine on the same network as the device.

## Software:
* [Balena Etcher](https://www.balena.io/etcher/)
* Raspbian Lite custom image (downloadable from this repository)

## Hardware:
* Raspberry Pi 3
* A MicroSD card (and reader)
* USB power cable

### Required for remote connection and internet access:

* Ethernet cable

### Required for direct connection:
* HDMI cable
* Monitor with HDMI in
* USB keyboard

***

## Python tool/GUI requirements:
These are installed already when using the provided image file.
* `sudo apt-get install python-setuptools`
* `sudo apt-get install build-essential`
* `sudo apt-get install libgtk2.0-dev`
* `pip install git+https://github.com/octophin/scute`