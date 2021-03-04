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
* Plug in Adafruit Feather into the USB port of Windows machine via the micro-USB cable
* Install Arduino IDE for Windows: [click here](https://www.arduino.cc/en/software)
  * Remember where you install this software! Default is C:\Program Files(x86)\Arduino
* Download the driver for the ESP32 Feather: [click here](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
  * Navigate to downloads > select **CP210x Universal Windows Driver**
  * Navigate to **Device Manager>Ports**, right click on **Communications Port (COM1)** and select "update driver". Then click "Browse my computer for driver software". From here, select the file path to which your Arduino driver path is. _This may happen automatically, if so, skip this step._
    * Again, default is C:\Program Files(x86)\Arduino\drivers)

## 2. Find Feather Connection in Arduino IDE
* Open Arduino IDE --> File --> Preferences
     * In the text box labeled "Additional Boards Manager URLs" paste this link: https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
* Tools --> Board: Arduino Uno --> Boards Manager: search for "esp32" and install the "esp32" by Espresif Systems
          * Wait for the installation to complete. This may take some time.
* Tools --> Board: Arduino Uno --> ESP32 Arduino: Select 'AdaFruit ESP32 Feather'

## 3. Flash `findMacAddress` to Each Slave Feather
* Find `findMacAddress` file in the repository
     * save the `findMacAddress` file in the 'Arduino' folder on your PC
* Open Device Manager on your Windows computer and select 'Ports (COM & LPT)' to verify which port belongs to the USB to UART bridge
* In Arduino IDE, Tools --> Port: Select corresponding port from the previous step
* Open the file and click the Arrow button to upload. This may take some time.
     * When this step is finished you will see a "Done uploading." message with red text displaying "Leaving... " below it. This is okay.
* In Arduino IDE, click the "Serial Monitor" magnifying glass in the upper right-hand corner
     * Record the MAC address for the current feather in a text editor, notepad, etc
     * Close the Serial Monitor window. _DO NOT CLOSE THE ARDUINO IDE._


## 4. Flash `ESP_NOW_Slave.ino` to Each Slave Feather
* Find `ESP_NOW_Slave.ino` file in the repository
     * save this file in the 'Arduino' folder on your PC
* Open Device Manager on your Windows computer and select 'Ports (COM & LPT)' to verify which port belongs to the USB to UART bridge
* In Arduino IDE, Tools --> Port: Select corresponding port from the previous step
* Tools --> Board: Arduino Uno --> ESP32 Arduino: Select AdaFruit ESP32 Feather
* Click the Arrow button to upload
     * When this step is finished you will see a "Done uploading." message with red text displaying "Leaving... " below it. This is okay.


* Switch which feather is connected to your PC, keeping track of which feather belongs to which MAC address, and **repeat Step 3 for _all but one feather_ starting at "Open Device Manager..." as the COM# may change with each feather and Step 4 starting at "Open Device Manager... "**

## 5. Flash Master Feather
* Connect last Adafruit Feather into the USB port of Windows machine via the micro-USB cable
* Open Device Manager on your Windows computer and select 'Ports (COM & LPT)' to verify which port belongs to the USB to UART bridge
* In Arduino IDE, Tools --> Port: Select corresponding port from the previous step
* Open `ESP_NOW_Master_with_Serial` from the repository
* Tools --> Board: Arduino Uno --> ESP32 Arduino: Select AdaFruit ESP32 Feather
* Using the recorded MAC addresses from before, replace the hexadecimal values at the top of the code in this file with your feather addresses
* File --> Save
* Click the Arrow button to upload
     * When this step is finished you will see a "Done uploading." message with red text displaying "Leaving... " below it. This is okay.





