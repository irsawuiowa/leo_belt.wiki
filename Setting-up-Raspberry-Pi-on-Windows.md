# Required Components
    * PC running windows 10
    * Raspberry Pi 4B 8gb
    * USB-C Raspberry Pi power supply
    * MicroSD card
    * MicroSD card reader - This can be a USB or an SD card, just as long as the PC can read and write data to the microSD card

# Installing Raspbian and Connecting via VNC 
## 1. Downloading Raspbian Buster with desktop
* Go to the [Raspbian webpage](https://www.raspberrypi.org/software/operating-systems/)
* Download the option labeled "Raspberry Pi OS with desktop and recommended software"

## 2. Burn the Raspbian image to the SD card
* Download [balenaEtcher](https://www.balena.io/etcher/)
* Run the installer and start the program
* Plug the MicroSD card into your computer
* Once Etcher is running
    * Click **Select Image** - browse to the zipped folder containing your Raspbian Buster image downloaded in the previous step
    * Click **Select Drive** - This will be your MicroSD card
    * Click **Flash!** 

> If your computer no longer recognizes the MicroSD card as a drive, simply unplug it and plug it back in

## 3. Enable SSH to allow remote login
* We must add a configuration file to the root of the Raspbian Buster image
    * In the root of the Raspbian Buster image (located on the MicroSD), create a new file using Notepad and name it **ssh**
    * Add a *single* white space in the file
    * **IMPORTANT** - Save the file as an **All Files** type. Do *NOT* save it as a .txt file

## 4. Add Wi-Fi network information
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

## 5. Eject the MicroSD card
* Right-click on **Boot** and select the **Eject** option

## 6. Boot the Raspberry Pi from the MicroSD card
* Remove the MicroSD card from whichever reader you have been using
* Plug the MicroSD card into the Raspberry Pi
* Plug the Raspberry Pi into a power supply
* Allow the Pi enough time to boot up (This can take up to 90 seconds)

## 7. Login remote over Wi-Fi

> Your computer should be connected to the same Wi-Fi that you specified in the Wi-Fi configuration file located on the MicroSD card (same band as well)
* Open the command prompt (Type *cmd* into the windows search bar)
* Type the following command into the command prompt: 

         ssh pi@raspberrypi

   * This will allow you to find the raspberry pi on your network without knowing its internal ip address

* Enter the default password **raspberry**
> * Sometimes it will ask if you are sure you want to connect. Be sure that this raspberry pi is the only pi on your network, then type *yes*.



## 8. Get the latest updates

> Make sure you're at the Pi terminal: 

        sudo apt-get update -y
        sudo apt-get upgrade -y
        sudo apt dist-upgrade -y

## 9. Enable VNC and 
> Make sure you're at the Pi terminal:

        sudo raspi-config

* Select **Interfacing Options** 
* Select **VNC**
* For the prompt to enable VNC, select **Yes (Y)**
* For the confirmation, select **Ok**

## 10 Change default password (security complications)
> You should still be in the raspi-config menu
* Select **System Settings**
* Select **Password** and press **Ok**
   * You will be brought back to the command line prompting you to change your password. Choose something secure that you will remember
   * This is done to prevent unauthorized personnel from easily logging into your pi and maliciously changing settings
* After password change is successful, press **Ok**

## 10. Change the default screen resolution

> You should still be in the raspi-config menu

* Select **Advanced Options**
* Select **Resolution**
* Select anything but the default 
* Select **Ok**

> This is important as the VNC viewer may have display issues if the default resolution is picked
> You will be able to change the resolution from within VNC in later steps

## 11. Install VNC Viewer on your PC

* Go to [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/)
* Run the installer

## 12. Connect over VNC

* Run VNC Viewer
* Type **raspberrypi** into the **Connect** address bar
* Enter **pi** as the username and your **custom password** as the password

* You should be now have access to the Pi via VNC!

# Setting up Intel-Realsense on the Raspberry Pi via VNC
> Note... this documentation uses *nano* editor for certain processes instead of *vi*. This is because nano is a bit easier to describe. However, if you are more comfortable with the other, it will not change any outcome.

* Start by updating, upgrading, and installing dependencies and tools

        sudo apt-get update && sudo apt-get dist-upgrade
        sudo apt-get install automake libtool vim cmake libusb-1.0-0-dev libx11-dev xorg-dev libglu1-mesa-dev
* Expand the filesystem by selecting the *Advanced Options* menu entry, and select yes to rebooting:

        sudo raspi-config
* Increase swap to 2GB by changing the file below from having *CONF_SWAPSIZE=100* to *CONF_SWAPSIZE=2048*:

        sudo nano /etc/dphys-swapfile

   * Navigate using the arrow keys down the file until you find *CONF_SWAPSIZE=100*
   * Change *100* to *2048*
   * Confirm the changes by pressing **Ctrl + O** and pressing **enter** 
   * Press **Ctrl + X** to exit the viewer (use this method whenever changing variables in the future of this documentation)

* Apply the change:

        sudo /etc/init.d/dphys-swapfile restart swapon -s
* Create a new *udev* rule:

        cd ~
        git clone https://github.com/IntelRealSense/librealsense.git
        cd librealsense
        sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/ 
* Apply the change (needs to be run by root):

        sudo su
        udevadm control --reload-rules && udevadm trigger
        exit

* Open the *bashrc* file
        
        sudo nano ./bashrc

* Modify the path by adding the following line to the *.bashrc* file:

        export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

* Apply the change:

        source ~/.bashrc
## Installation
* Install *protobuf* -- Google's language-neutral, platform-neutral, extensible mechanism for serializing structured data:

        cd ~
        git clone --depth=1 -b v3.10.0 https://github.com/google/protobuf.git
        cd protobuf
        ./autogen.sh
        ./configure
        make -j1
        sudo make install
        cd python
        export LD_LIBRARY_PATH=../src/.libs
        python3 setup.py build --cpp_implementation 
        python3 setup.py test --cpp_implementation
        sudo python3 setup.py install --cpp_implementation
        export PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=cpp
        export PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION_VERSION=3
        sudo ldconfig
        protoc --version
* Install *libtbb-dev* parallelism library for C++:

        cd ~
        wget https://github.com/PINTO0309/TBBonARMv7/raw/master/libtbb-dev_2018U2_armhf.deb
        sudo dpkg -i ~/libtbb-dev_2018U2_armhf.deb
        sudo ldconfig
        rm libtbb-dev_2018U2_armhf.deb
* Install RealSense SDK *librealsense*: 

        cd ~/librealsense
        mkdir  build  && cd build
        cmake .. -DBUILD_EXAMPLES=true -DCMAKE_BUILD_TYPE=Release -DFORCE_LIBUVC=true
        make -j1
        sudo make install

* Install RealSense SDK *pyrealsense2* Python bindings for *librealsense*:

        cd ~/librealsense/build
        cmake .. -DBUILD_PYTHON_BINDINGS=bool:true -DPYTHON_EXECUTABLE=$(which python3)
        make -j1
        sudo make install
* Modify the path by adding the following line to the *.bashrc* file:

        export PYTHONPATH=$PYTHONPATH:/usr/local/lib
* Apply the change:

        source ~/.bashrc
* Install *OpenGL*:

        sudo apt-get install python-opengl
        sudo -H pip3 install pyopengl
        sudo -H pip3 install pyopengl_accelerate==3.1.3rc1
* Install additional libraries

        sudo apt-get build-dep glfw
        sudo apt-get install freeglut3
        sudo apt-get install freeglut3-dev
        sudo apt-get install binutils-gold
        sudo apt-get install g++ cmake
        sudo apt-get install libglew-dev
        sudo apt-get install g++
        sudo apt-get install mesa-common-dev
        sudo apt-get install build-essential
        sudo apt-get install libglew1.5-dev libglm-dev
* Change pi settings (enable *OpenGL*):

        sudo raspi-config
        "7. Advanced Options" – "A8 GL Driver" – "G2 GL (Fake KMS)"
## Making sure it works
* Plug the D435i into one of the two blue USB ports on the RPi
* Open the *realsense-viewer* application by running the following command:

        realsense-viewer
> The USB must be BLUE. This signifies that the port is type USB 3.0 which is required for the camera

## Cloning the LEO_Belt project
* Clone the project

        git clone https://github.com/irsawuiowa/leo_belt.git
* Run the project

        cd ~
        cd leo_belt/build
        ./rs-hello-realsense

**You're Done!!**