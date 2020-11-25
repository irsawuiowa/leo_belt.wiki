# Required Components
    * PC running windows 10
    * Raspberry Pi 4B 8gb
    * USB-C Raspberry Pi power supply
    * MicroSD card
    * MicroSD card reader - This can be a USB or an SD card, just as long as the PC can read and write data to the microSD card

# Installing Raspbian and Connecting via VNC 
1. Downloading Raspbian Buster with desktop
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
    * Paste the following contents into the file, replacing "NETWORK-NAME" with your Wi-Fi name and "NETWORK-PASSWORD" with your Wi-Fi password

            country=US
            ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
            update_config=1
 
            network={
                ssid="NETWORK-NAME"
                psk="NETWORK-PASSWORD"
            }

    * Save the file as an **All Files** type (Not a .txt file)
> It is advised to use a non 5gHz Wi-Fi network

5. Eject the MicroSD card
* Right-click on **Boot** and select the **Eject** option

6. Boot the Raspberry Pi from the MicroSD card
* Remove the MicroSD card from whichever reader you have been using
* Plug the MicroSD card into the Raspberry Pi
* Plug the Raspberry Pi into a power supply
* Allow the Pi enough time to boot up (This can take up to 90 seconds)

7. Login remote over Wi-Fi

> Your computer should be connected to the same Wi-Fi that you specified in the Wi-Fi configuration file located on the MicroSD card

* Install Bonjour 
    * Go to https://support.apple.com/kb/DL999?locale=en_US and press download
    * Run the installer

* Install Putty 
    * Go to https://www.putty.org/
    * Download the 64-bit version
    * Run the installer

* Running Putty
    * Launch Putty
    * Set the **Host Name** field to **raspberrypi.local**
    * Ensure the **Port Number** is set to **22**
    * If a security alert pops up, select **Yes**
    * A new terminal window should appear, prompting you for a username
    * The default username is **pi**
    * The default password is **raspberry**

* Change the hostname and password of the Raspberry Pi

> Make sure you're at the Pi command line: 

        sudo raspi-config

* Hello