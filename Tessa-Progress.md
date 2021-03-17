## 11/18/2020
* Worked with Danny
    * Discussed game plan for Bluetooth
    * Downloaded VNC viewer and connected to Danny's pi
    * Got a tutorial using Linux command window
## 1/05/2021
* Designed holder for feather boxes

## 1/06/2021
* Quick research on LCD vs phone app GUI

## 1/15/2021
* Set up pi
     * Step 1: Downloading `Raspberry Pi OS with Desktop and Recommended Software` takes approximately 20 minutes depending on internet speed
          * Does this need to be saved somewhere special to be used in Step 2?
     * Step 2: Etcher is a quick, easy download and install. It only took about one minute.
          * Does the zip folder from Step 1 need to be uncompressed to access the disc image file?
          * Missing SD card and SD card reader right now
* GUI
     * We could create a GUI on the Pi and access it via VNC on an external device such as a computer, mobile phone, etc
          * This would probably be easiest in Python using either Tkinter or QT, or Swing if we wanted to use Java
     * We could create a GUI on the Pi using PyGame and use an LCD
          * [This guide](https://pygame-gui.readthedocs.io/en/latest/quick_start.html) looks helpful if this was the route we wanted to pursue

## 1/18/2021
* Picked up microSD card reader from Danny

## 1/20/2021
* Picked up microSD card from Engineering Library

## 1/22/2021
* Met with Danny to discuss project for senior design
     * Possibly add power button to main pi box?
     * Design pi box -- needs to have pi, power supply, master feather, camera
* Step 2: complete!
     * First time running step 2, the flash failed... It might have been my own fault for not unzipping the raspio file and saving the image file somewhere else...? Maybe note this in Step 1
* Step 3: "Open Notepad. Add _one single whitespace_ to the file. Save to "boot" as **All File Types** named **ssh**
* Step 4: same note as Step 3, just an order thing in my opinion
* Step 5: straightforward 
* Step 6: add a note on what indicates if the pi has booted successfully
     * what do the red/green lights mean?
     * the power supply seems to have a _pretty_ loose grip in the port on the pi
          * sometimes both red and green turn off, sometimes the red light will be on with the green light on/flickering/blinking/off?

* Step 7: Keep getting "PuTTy Fatal Error - No supported authentication methods available (server sent: publickey)"
     * having trouble getting the pi to stay connected to power and green ACT led illuminated... power port is not tight enough to hold solid connection
     * ![](https://virtual-hike.com/wp-content/uploads/2014/07/putty-error1.png)

## 1/23/2021
* Power supply for pi is wack :/

## 1/26/2021 
* Ordered new power supply from e-shop

## 1/28/2021
* New power supply is good!
* Still having significant issues with PuTTy... :/

## 1/29/2021
* Editing wifi network from 5GHz to a 2.4GHz did not fix anything
* I am thinking I will just completely restart the Pi Setup procedure...

## 1/31/2021
* Tips from Danny saved me some struggles. No need for PuTTy after all so perhaps we should update the 'Setting Up Raspberry Pi' page for future reference
* Steps 8 and 9 are good
* Step 10: `Resolution` is in `Display Options`
     * Perhaps add a note of when to click **Finish** and **Yes** _Reboot pi_ in the raspi-config window
* Already have VNC viewer downloaded....
* **mypi.local** never worked!
     * **What did work:** typing in the pi's IP address that was shown in the command window into the **Connect** address bar
     * Do I change or leave the default username and password???

#### Setting up Intel Realsense
* after updating, upgrading and installing dependencies and tools, I got a message about using 81% of disc space and do I want to continue? I clicked yes?
* Successfully expanded file system and rebooted
* `sudo vi /etc/dphys-swapfile` what the heck do I do after I type this???
     * `sudo nano /etc/dphys-swapfile` change _SWAP_FILE_ from 100 to 2048 then enter then ctrl+o, enter then ctrl+x and boom, done
* Now confused about how to edit _.bashrc_ file. Where do I find this file and how do I edit it??
     * `sudo nano /.bashrc` in terminal to add that line to the path
     * after adding line, ctrl+x to exit, yes save and edit file
#### Installation
* python3 setup.py test --cpp_implementation
     * FAILED (failures=1, skipped=10) Test failed: <unittest.runner.TextTestResult run=821 errors=0 failures=1>
* Installing additional libraries had an error "You must put some 'source' URIs in your sources.list"
     * fixed by `sudo nano /etc/apt/sources.list`, uncomment `deb-src` lines and following command line with `sudo apt-get update`
* **Adding in queues to indicate when instructions have been completed successfully or not would be very helpful**

## 2/4/2021
* Picked up camera from Dennis
* Emailed Terry and Steve about UI specs -- more discussion on this in Monday's meeting

## 2/6/2021
* Edits to project proposal and Gantt chart

## 2/7/2021
* Should I have gone through the "Welcome to Raspberry Pi" setup window when I first setup my pi? This window has been there since day 1 but I just today went through it for it to do the language, location and wifi setup as well as software downloads and installation
* I don't think I cloned the github correctly to my pi... I will need help fixing that probably
* Camera is set up and RealSense Viewer works
     * New software update installed
     * How should the camera settings be configured? How do you get the camera view to show up in RealSense Viewer?
          * jk I figured it out... 2D vs 3D rendering

## 2/8-2/10/2021
* Senior design project proposal updates
* Update meeting w/ Dennis, tried to figure out why librealsense2 errors were popping up when running the leo-belt file

## 2/12/2021
* Troubleshooting librealsense2.so.2.39 error with Danny
     * Took a frustratingly long time, but finally resolved by editing CMake file

## 2/13/2021
* Looked into GUI creation, imgui vs qt, decided on imgui since it should already be installed
     * Continuous issues with the imgui.h library, keep getting an error 'imgui.h: no such file or directory'
          * Tried copying/pasting the leo-belt project into a new folder to utilize the cmake file that works but this was unsuccessful. Frustrated with these issues that never seem to end getting this thing set up

## 2/14/2021
* The imgui.h library issue continues...
     * Possibly resolved???
* Running ./leo-belt runs the leo-belt project everytime, so copying/pasting the leo-belt directory for the UI gui is confusing bc every time I try to run the "gui" leo-belt file it just runs the original leo-belt app
     * Fixed this issue by remaking the build files and compiling the new file **BUT** now the issue with the imgui.h library continues _AGAIN_
     * More frustrating hours wasted on this issue with no resolution at this time... _sigh ..._
* imgui.h library issue fixed I think, but new issue with openfl_glfw_imgui library during compiling
     * /usr/bin/ld: cannot find -lopenfl_glfw_imgui
          * Adding a new export LD_LIBRARY_PATH line to the .bashrc didn't work
          * Re-installing, updating and upgrading libraries did not work
          * It doesn't look like this file exists on my pi at all, I can't find the library file using command window or searching through file directory

## 2/15/2021
* Continuing to try to fix `/usr/bin/ld: cannot find -lopenfl_glfw_imgui` compile error. Reading through `ld --help` documentation was minorly helpful.

## 2/16/2021
* **_FINALLY_** got library dependency issues figured out!!
* Started working on gui, have 8 "slider bar" for the intensity of the feathers but they do not slide independently of one another, if one is moved then they all move

## 2/18/2021
* Figured out slider bar issue, they all move independently of one another and the slider value is now saved instead of automatically returning to zero

## 2/21/2020
* Status indicator for active/inactive of each actuator added
     * Buttons do not work independently of each other similar to my slider issue previously
* Working on the positioning of items on the screen
     * Errors trying to use a table...

## 2/22/2021
* Working on adjusting positioning of items on screen for easier visibility

## 2/25/2021
* Trying to add new "window" page to have different screens for testing the system and a "home" screen for the current status of the system

## 3/1/2021
* New window appears!!

## 3/3/2021
* Bluetooth documentation rewrite
* Set up Bluetooth feathers, currently not working

## 3/5/2021
* Obtained additional feathers from Dennis
     * Need to solder the actuators to the feathers... I do not have solder or a soldering iron

## 3/7/2021
* Updated the style of the gui to a "light" color theme
* Fixed active/inactive buttons to display as green or red
* Updated the layout of the gui such that there is a collapsible menu to see the current status of the system, test the system, and adjust the system settings
     * added system settings tab, still in progress
*overall I made a lot of good changes today, it was nice to successfully make progress without running into issue after issue
* references in case needed later
     * https://magnum.graphics/showcase/imgui/
     * https://github.com/ocornut/imgui/issues/2144
     * https://ruurdsdevlog.wordpress.com/2020/03/07/c-desktop-application-with-dear-imgui/

## 3/10/2021
* tried reflashing arduino code to feathers and rerunning leo-belt, still no luck

## 3/12/2021
* senior design presentation slides

## 3/14/2021
* reflashed Bluetooth code to all feathers
     * the master can communicate with the slaves when the master is still connected to laptop and a hard signal is sent
     * the master can communicate with the slaves serially when the master is still connected to laptop and a serial monitor signal is sent
     * the master does not communicate with the slaves serially when connected to the pi and leo-belt is running
* the issue then is either the serial communication on the pi or the leo-belt code

## 3/15/2021
* senior design presentation practice
* Dennis sent me new code to try out to continue troubleshooting Bluetooth issue

## 3/16/2021
* new code from Dennis did not yield any results... 
     * attempted to monitor the Serial print and write statements from the Arduino code on the feathers via the command terminal on the pi
     * using a new version of the leo-belt code with these print/write statements did not turn out to do anything as of now