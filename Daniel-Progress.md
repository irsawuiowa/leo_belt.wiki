
## Bluetooth Progress
> * Bluetooth was a huge pain, considering how little documentation there is on libraries for rf communication
> * Raspberry pi now connects automatically to the feather
> * Using a simple python script, a bluetooth socket connection is made with the feather from the pi's RFCOMM port and can send serial data. 
> * I currently have this program very simple and it is capable of sending the serial data "1" to the feather, which listens for any bluetooth serial input and will execute a subroutine listed below: 
> > * SUBROUTINE: Buzz the actuator as well as turn on the built-in red LED light to give the developer an easier time seeing if a signal was received.
> * DEPENDENCIES FOR PYTHON SCRIPT (to my knowledge)
> > *pybluez

# STARTING DAILY PROGRESS HERE

## 12/20/2020
> * Research GUI techniques and the most ergonomically friendly UI that is available to use
> * Finished with flashing to feathers wiki

## 12/21/2020
> * Found a method to call function from the feathers for battery monitoring
> * Building a list of all GUI requirements (ASK)
> * Going to attempt to create eye tracking software GUI (ask about python vs. C++ and if we can use eye tracking and eye tracking GUI independently. 
> * Attempting to get rs-align-advanced working on the pi so Dennis can embed his code, many linker errors
> * New error popped up on rs-align-advanced... Linker Error, working on linking OpenGL to the project. After that, we should be good to go.
> * UPDATE: LINKAGE ERRORS GONE, RS-ALIGN-ADVANCED 100% FUNCTIONAL WITH NO ERRORS
> * rs-align-advanced.cpp works on raspberry pi, allowing us to place side by side image of depth and regular image. 

## 12/22/2020
> * Created a wiki page to help Dennis import CMakeLists.txt file and import necessary libraries.
> > * [setting up rs align advanced on pi](https://github.com/irsawuiowa/leo_belt/wiki/Setting-up-rs-align-advanced-on-pi)
> * Dennis changed git hub folders for simplicity and documentation purposes, full functional code is ready to be pulled from git

## 12/28/2020
> * Creating plan for eye tracker
> > * The plan is to develop on windows. If the ESP-NOW configuration of the features is platform independent like we discussed, we can bypass the raspberry pi for testing purposes. 
> > * I will embed code for buzzing the feathers into the eye tracking program. 
> > * This will allow for one connection to the master through the windows machine, and test the accuracy of the feathers at the anatomical position of the body. 
> * Eye Tracker code does not build and documentation does not lead to a successful outcome
> > * Need dynamic link libraries of the software that I do not have (maybe develop on the eye tracker computer instead of PC?)
> * Eye tracker code works! Now we just need the actual tracker hooked up.
> * Got in contact with SR support (tracker company) and got a free copy of EyeLink SDK for us to develop in
> * Next step is to prototype the feathers into the code given, would be nice to see the code run in person first with the tracker

## 1/1/2021
> * Looked into eye tracker code and figured out its functionality and what each file does
> * Going to embed feathers into code as soon as possible using ESP-NOW functionality
> > * Waiting on feather code for ESP-NOW 
> * Plan is to test feather triggering with shapes on different parts of screen as soon as feather code recieved

## 1/4/2021
> * Waiting on ESP-NOW code to be pushed to the repo
> * As soon as it's pushed, I am going to embed it into the eye tracking software
> > * After this, we should be in the clear to start running tests on the actuators and their accuracy

## WEEKLY MILESTONE UPDATE 
> * Got the eye tracker software to compile and run
> * Shapes now show up to the screen
> * Talked to SR support and got free access to the Eyelink software as well as the SDK that contains all the necessary files to prototype
> > * Username: *SpatialAwareness*
> > * Password: *Leobelt1* 
> * Figured out how the code for the eye tracker works
> * Need ESP-NOW feather code
> * Ready to integrate ESP-NOW code into the feathers so that testing may begin
> * Need documentation on main computer functions for EPS-NOW as well

#### NEXT STEPS
> * Test actuators on respective places on body to test accuracy and efficacy. 

## 1/5/2021
> * Met with Terry and Steve in the hospital 
> * Got dongle for EyeLink software
> * Going to attempt to create experiment builder file
> * Attempting to write serial information to COMM port on windows
> > * Much easier on linux
> * Spent pretty much the entire day looking up libraries

## 1/6/2021
> * Figured out how to write to serial ports on windows
> * Simple function tested to turn on/off the built in LED on the feather
> > * Next step -> embed into eye tracking code
> * Just figured out eye tracker is coded in C, not C++. Can't even use objects for serial ports. Stuck now
> * Stopping for day, looking for an efficient way to either convert C++ to C code or use C to communicate with ports
> > * May use the command line to send args, but will be less efficient

## 1/7/2021
> * Serial communication to the feather thru COMM works!
> * Able to send generic signal to power on the built in LED light
> > * For experimentation purposes, I am leaving the signal as digital instead of analog, since no depth in shapes on screen
> * Looking for documentation on eye tracker code to grab pixel values of shapes. Not having any luck with that at the moment.
> * Current progress: Serial signal turns on LED on feather every time a shape appears on the screen (now we need logic behind it).

## 1/8/2021
> * Serial communication now has logic backed to it
> * It now actually takes in bytes and processes them instead of just a dummy function detecting an arbitrary signal from the computer
> * We now have a link from windows -> master feather, which will communicated with slave feathers
> * Next is to take Dennis's ESP-NOW feather code and make it work with the windows machine using my COMM port code. 
> * UPDATE: Dennis's ESP-NOW feather code works with my COMM code for the master, but we are debugging the slave still.

## 1/10/2021
> * Windows ESP-NOW functionality is 100% complete. 
> * User can input an integer of which feather to buzz in visual studio and the corresponding feather will buzz at 5V intensity
> * Next step is to (again) figure out how to embed this in the main EyeLink code for testing.
> > * Possibly get in contact with Riley (I believe he made the code) to learn what functions and variables mean.
> * Tested Dennis's ESP-NOW code on pi, works
> * Leaving for the day with a working eye tracker code, and a working esp-now windows code. Need to merge after contact with Riley. 

## 1/12/2021
> * Talking extensively with SR support on a good approach to our problem with the eye tracker
> * Learning the experiment builder software to create new experiments
> * So far I have found out how to make multiple trials that display shapes to the screen. 
> * SR support says there is a way to extract pixel values for my program straight off of their applications

## 1/18/2021
> * Found delay in master code for the espnow code that was causing major issues in the eye tracker. 

## 1/19/2021
> * Got the feathers to buzz corresponding to which shape shows up on the screen
> * Used old code by Riley, and adding a bunch of functions to serve as the bridge between his code and our ESP-NOW code. 
> * Bug with the top left corner of the screen at the moment. 
> * This code will work with the eye tracker (supposedly by his comments on the code)
> * Need to schedule a visit with Mitch to test the eye tracker with my software, so far it is looking good!

## 1/22/2021
> * Got Tessa up to speed on the project and brainstormed ideas for future additions to the prototype
> * Explained to Tessa the scope of the entire project and walked her through everything that was completed to this day so she had a sufficient knowledge base to hop in the project
> * Tessa will be in charge of creating the host computer box as well as creating a power switch for the host
>  > * Worried about safe shutdown process of the pi 

## 1/31/2021
> * Updated some information on the raspberry pi configuration guide 
> * * This was because there is an outdated process that is no longer needed to save the user time

## 2/2/2021
> * Starting researching how to apply two cameras on to the pi for a wider FOV
> > * We can do one of two things:
> > > * Two pipelines (each camera transmit data asynchronously, we will need to redefine quadrants so the cameras load balance each other)
> > > * Image stitching of both cameras into one image (CPU intense, probably not the most efficient option)
> * Waiting until I am back until Iowa City for results on eye tracker success


## 2/8/2021
> * Immensely researched combining two camera streams to provide a wider FOV
> * Began rewriting documentation for setting up raspberry pi 
> > * Adding Mac instructions in addition to windows 

## 2/10/2021
> * Fixed eye tracking code (new huge bug showed up with delays)
> * Modified a ton of the original eye tracking code that was not programmed correctly for our configuration
> * Planning on going into the eye tracking lab tomorrow to test out code (only have 6 working feathers)
> * Refined and added more components to raspberry pi documentation named "Setting up Raspberry Pi on Windows"

## 2/11/2021
> * Went into eye tracker laboratory to test code 
> * Code is very unpredictable on lab computer (both mine and code already on it)
> * For now, I just have shapes appearing on the screen from my code, but no connectivity yet to master feather thru COM port
> * Left for the day getting the following done
> > * Updated drivers on machine
> > * Added USB to UART bridge for ESP32 Feather
> > * Got prototyped code to run, but no feather buzzing yet 
> > > * I believe this is a problem with the legacy driver that I need to use since computer is windows 7. 
> > > * One possible solution is to bring laptop in and run it on TV with eye tracker to see if it works, then possible OS upgrade if that is the limiting factor?? Not sure for now, but just some thoughts based on what I was dealing with.

## 2/12/2021 
> * Helped Tessa get through a major bug in our documentation process. The CMakeLists.txt file that we used was only supporting one version of the realsense2 SDK and did not work on updated versions. 
> * Bug is fixed, will update documentation as well as CMakeLists.txt file soon
> * Reached 20 hour limit and then some, going to wait until Monday to attempt to get eye tracking code to work. 

## 2/15/2021
> * Went into eye tracking lab again
> * I think I have narrowed down the problem to the driver being outdated
> * If we want this software to function properly on that windows machine, we are going to need to do a OS update. 
> * The driver is from 2014 and is not relaying serial information to the ESP32 feather correctly
> > * The reason that I know this is because I had ran echo commands on my PC and on my laptop both to the feather with the new driver and it works properly, however when I ran it with the PC in the lab with Windows 7 and an outdated driver, it does not seem to work.
> > * It receives serial information, but it is gibberish (I already made sure the baud rates and settings were the same). 

## WEEKLY MILESTONE UPDATE
> * Researched image stitching methods for two camera setup (not a likely solution) 
> * Came to conclusion of making multicamera setup with two, independent, asynchronous streams
> * Went into eye tracking laboratory to test out my eye tracker code, did not perform 100%. 
> > * Mostly reason being that the machine is a legacy OS and did not have any drivers or software that I need
> * Updated necessary drivers on eye tracking computer 2 (not the eyelink computer, the one with the visuals).
> * Going in on Monday to test progress

## 3/16/2021
> * Updated eye tracker code to include all 8 feathers instead of the ones I had at the time
## 3/21/2021
> * Made MacOS guide for configuring the raspberry pi (very similar to the windows, just a few minor changes)

## 4/16/2021
> * Sorry, have been neglecting the thread for a while
> * In the last week, I have performed
> > * Full backup of raspberry pi system... will continue to do differential backups as we go and add on more
> > * Configured nano router for when we test the device (need smooth video instead of relying on eduroam)

## PROGRESS TO DATE:
> * Configured Raspberry Pi
> * Got realsense viewer to load on pi
> * Imported SDK on the raspberry pi and figured out how to link libraries to our main program and prototype
> * Attempted (long time) bluetooth communication on raspberry pi and got a functional, but very inefficient program to control 7 feathers from the pi
> * Found out how to flash code to the HUZZAH ESP32 Feather through Arduino and installed 3rd party drivers. 
> * Tested power supply lifetime and performed CPU stress test with our software running.
> * Linked our main program to necessary GUI libraries
> * Figured out eye tracker software and got it to load and show shapes to screen
> * Got license key and necessary SDK from SR-support (EyeLink company) to prototype eye tracker software
> * Got ESP-NOW to work on windows, and opened the door to serial communication through hardware COMM ports.
> > * This is used for testing with the eye tracker
> * Developed Eye Tracker Program to send signals to micro controllers based on which position shapes appear on a screen
