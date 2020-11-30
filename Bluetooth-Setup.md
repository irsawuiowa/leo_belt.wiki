# Connect Feather Microcontrollers to Raspberry Pi 
# Required Components
    * Raspberry Pi 4B 8gb
    * USB-C Raspberry Pi power supply
    * Adafruit HUZZAH32 - ESP32 Feather (x7)
    * Micro-USB Cable
    * A Windows 10 Machine
  
# Summary
> This tutorial will describe how to set up the Adafruit feathers, as well as connect them to the Raspberry Pi to be used as peripheral devices. 

## 1. Setting up Arduino IDE
* Install Arduino IDE for Windows: [click here](https://www.arduino.cc/en/software)
  * Remember where you install this software! Default is C:\Program Files(x86)\Arduino
* Download the driver for the ESP32 Feather: [click here](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
  * Navigate to downloads > select **CP210x Universal Windows Driver**
  * Drag this .zip file into your **drivers** folder (C:\Program Files(x86)\Arduino\drivers)
  * Navigate to **Device Manager>Ports**, right click on **Communications Port (COM1)** and select "update driver". Then click "Browse my computer for driver software". From here, select the file path to which your Arduino driver path is.
    * Again, default is C:\Program Files(x86)\Arduino\drivers)

## 2. Flashing to the Feather in Arduino IDE
* Open **SourceCodePlaceholder.ino** in the repository 
* Plug in Adafruit Feather into the USB port of windows machine via the micro-USB cable
* Select Tools>Port>COM(#) (This will usually be the first drop down on the list, if there are more than one)
* Change the contents of the string in **SerialBT.begin** to whatever you would like the current feather to be called (ex. Feather1)
* Press **upload** and wait for "Hard Reset" to show up in console
* Unplug feather and plug in new feather 
* Change port to the new port that appears in Tools>Port
* Repeat these steps until all 7 feathers have been flashed

## 3. Finding feathers on Raspberry Pi
* Open the bluetooth module on the desktop GUI of the raspberry pi 
* Select **Add Device**
* Connect to all 7 feathers (if you get an error message stating "no usable devices", it is okay)
* Open the terminal
* Run command: **hcitool scan**
* REMEMBER ALL OF THESE MAC ADDRESSES

## 4. Setting up PyBluez and the Python Wrapper
* Open terminal 
* Run command: **pip install pybluez**
* Open SendSignals.py
* Replace MAC addresses with MAC addresses from **hcitool scan** command in step 3

