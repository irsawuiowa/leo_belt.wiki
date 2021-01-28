# Meeting Minutes for Fall 2020
## General Meeting - 11/16/2020
### Attended by Dennis, Tessa, Danny
* Caught Tessa up on project scope and specific technologies
* Schedule weekly standup meetings.. We will meet Sundays at 5pm and Wednesdays at 3:30pm
* Tessa may be able to do some 3D modeling for the camera mount

* Going forward
    * Tessa and Danny will start partner programming on the BLE functionality
    * We will check in Wednesday to see how everyone's progress is

## Lab 3 work - 11/18/2020
### Attended by Dennis and Tessa
* Got keypad and LCD working in unison
* Need to display time using time.h library
    * Didn't end up using time.h.. Used timers and manual logic to calculate time 

## General Meeting - 11/18/2020
### Attended by Daniel, Tessa and Dennis
* Discussed a bit of lab 3 and did the mid-lab checkoff
* We went over how to use the GitHub and make pull/branch requests
* Went over wiki pages and how to use them

* Daniel and Tessa are going to meet to discuss some BLE stuff
* Dennis is going to try to get the image to be displayed as the data is being printed to the terminal

## General Meeting - 11/22/2020
### Attended by Dennis, Tessa
* Tessa out of town Wednesday 11/25, Dennis/Danny still meeting
* Looked over Danny's Bluetooth research progress
* Discussed not modifying Dennis' code to start, simply try to get feather and pi to communicate
     * Try out BluePi Library in Python... on Pi, run two separate programs that gets data and processes images from camera and another that communicates with feather via Bluetooth. Programs on Pi will communicate via ports.
* Could Tessa get a Pi?
* Which feathers are we going to use?

## Weekly Standup - 11/23/2020
### Attended by Dennis, Daniel, Terry, Steve
* Things to go over
    * Dennis set up GitHub
    * Dennis successfully displayed camera image next to printed data output
    * Daniel got bluetooth working on raspberry pi using the raspberry pi as a master
    * Daniel got bluetooth working on feathers using them as client
    * Daniel and Dennis worked together to be able to read user input in the python terminal and send data to each feather, respective of the specified user input
* What's next?

## Weekly Standup 11/29/2020
### Attended by Dennis, Daniel, Tessa
* Danny submitted Bluetooth Pi code to GitHub
* Signed up for Lab3 check off time at 2:30pm Friday 12/4

## Weekly Standup 12/2/2020
### Attended by Daniel, Tessa
* Using Python to send signals between Pi(master uC) and Feathers(uC to control buzzing) --done
     * Essentially using socket connections via Bluetooth to send serial data
* Current issue: bridging python and C++ 
     * Camera to Pi code is in C++
     * Pi to feather code is in Python

## Weekly Standup 12/6/2020
### Skipped due to everyone being busy

## Weekly Standup 12/9/2020
### Attended by Daniel, Tessa and Dennis
* Dennis start working on bluetooth this week and re-submitted the files to be printed today
* Danny has been continuing work on bluetooth but has been busy with finals
* Filled in Tessa on the state of her equipment and the project

## Weekly Standup 12/14/2020
### Skipped

## Weekly Standup 12/16/2020
### Skipped

## Weekly Standup 12/20/2020
* Going to skip stand ups until January 3rd (Tuesday)
* None of us are really going to work on it this week. If we do it will be individually.
* Dennis worked on bluetooth. Realized he had to display the image on the RPi in order to accurately debug the bluetooth devices. Got stuck trying to display the image because of library dependencies.
    * Going to continue working on getting the image displayed on the RPi this week
* Danny has been researching
    * GUIs
    * Battery monitoring
* Danny is going to work on GUI stuff -> Either LCD or phone
* Tessa is going to be doing 3D modeling stuff (Won't start working until after the new year's)
    * Contingent on whether we are using battery monitoring hardware (that we have in our posession)
* Potential upgrade to enclosure for RPI, camera and battery

# Weekly Standup 1/28/2020
* Tessa received charger from the eshop and it works well. Tessa will continue to work on getting her RPi up and running.
* Dennis is taking a small break this week due to going over hours last week. He might work on the problem of displaying depth of a quadrant by changing the color.
* We have our first standup with the faculty on Tuesday. 
    * On Tuesday we will update them with the status of our project. Basically, all of the requirements due by the end of the semester are done, but we are not going to stop. We plan on continuing to work on the project and implement new features until the end.
    * We should start a google doc for the status update that we need to turn in prior to meeting.
    * We should be very explicit in what each member is doing now and plans to accomplish so that they aren't questioning work distribution.
* We should meet again when Danny is available to write the status update. 