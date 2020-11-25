# Required Components
    * PC running windows 10
    * Raspberry Pi 4B 8gb
    * USB-C Raspberry Pi power supply
    * MicroSD card
    * MicroSD card reader - This can be a USB or an SD card, just as long as the PC can read and write data to the microSD card

# Installing Raspbian and Connecting via VNC 
#### 1. Downloading Raspbian Buster with desktop
    * Go to this website: https://www.raspberrypi.org/software/operating-systems/
    * Download the option labeled "Raspberry Pi OS with desktop and recommended software"

2. Burn the Raspbian image to the SD card
    * Download Etcher from here: https://www.balena.io/etcher/
    * Run the installer and start the program
    * Plug the MicroSD card into your computer
    * Once Etcher is running
        * Click **Select Image** - browse to the zipped folder containing your Raspbian Buster image downloaded in the previous step
        * Click **Select Drive** - This will be your MicroSD card
        * Click **Flash!** 

> If your computer no longer recognizes the MicroSD card as a drive, simply unplug it and plug it back in

3. Enable SSH to allow remote login
* We must add a configuration file to the root of the Raspbian Buster image
    * In the root of the Raspbian Buster image (located on the MicroSD), create a new file using Notepad and name it **ssh**
    * Add a *single* white space in the file
    * **IMPORTANT** - Save the file as an **All Files** type. Do *NOT* save it as a .txt file

4. Add Wi-Fi network information
* Like the step above, we must create a file in the root of the Raspbian Buster image to configure the Wi-Fi settings
    * In the root of the Raspbian Buster image (located on the MicroSD), create a new file using Notepad and name it **wpa_supplicant.conf**
    * Paste the following contents into the file

            country=US
            ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
            update_config=1
 
            network={
                ssid="NETWORK-NAME"
                psk="NETWORK-PASSWORD"
            }

    * Save the file as an **All Files** type (Not a .txt file)