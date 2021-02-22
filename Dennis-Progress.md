# 11/16/2020
* Worked on BLE stuff for a bit
    * Looks like esp32 feather has less documentation/functionality than regular adafruit feather
    * Might be worth it to get 2 adafruit feathers from the eshop because it's quick and it may save us time
    * Got Danny's code flashed to feather. Basically just buzzes the feather
* Weekly stand up
* Created GitHub with irsaw profile as admin
    * Invited Danny, Tessa and my GitHub
    * Protected the three main branches
    * Going to commit real-sense code to that branch
* WOOO! I've pushed the initial real-sense code to the respective branch. 
    * I've tested it and one can clone the repository into a directory and run it immediately (as long as necessary dependencies are installed)
* Created placeholder files in the Dropbox
    * Things like setting up the pi, real-sense on windows, flashing the feather, etc.
    * I'll add these to the TODO

# 11/17/2020
* Added Dr. Russell and Dr. Braun to the GitHub repository

# 11/18/2020
* Walked Daniel and Tessa through the GitHub

# 11/20/2020
* Working on displaying camera image alongside terminal output
    * Some weird build dependencies trying to use ImGui library with hello-realsense.
    * Instead, I'm going to integrate my current code into the align-advanced project since it's already utilizing the ImGui library.
    * Successfully displaying image while posting data in terminal. Still trying to segment image into 7 or 8 sections.
* Displaying lines
    * I've kind of got it working.. Using std::memset, which is actually changing the data in memory. It's fine if I just parse the depth data prior to changing it, but it's obviously not the best way to do it. That, and it causes the frame to flicker quite a bit. I'm going to leave the "drawLines()" function commented out, just incase we want to use it for debugging purposes. It seems the depth data is being read pretty accurately.
    * I've made a post on the intel realsense community forums asking if other have tried doing the same thing with ImGui. I'll report back if anyone ever answers.

# 11/22/2020
* Standup meeting with Tessa
    * Caught her up to speed on a few things that we didn't clarify with her before
    * Discussed possibility of getting her a pi
# 11/23/2020
* Weekly meeting with everyone

# 11/25/2020
* Updating documentation
    * Making a parts list that includes everything that a functioning prototype will require to work
        * Some parts are left blank, such as the price and links for the belt, 3D printed camera mount, 3D printer feather boxes, shirt, ankle bracelets, etc. I will update these as soon as we get more information about them.
        * We should probably make a document to explain 3D printing. How to do it and where the files are that the future students will need to acquire feather boxes and the camera mount. I'll make this document now and leave it blank.
    * I've created the guide for setting up the raspberry pi. It is written in a Wiki page in the GitHub and there is currently a link in the Dropbox that links to the Wiki page. I decided to use Wiki to write this guide as it has better formatting for code and other things.
    * Updated the TODO list. Deleted some things that have been accomplished so far and added a few things that could/should be done in the coming weeks.
## **IF YOU'RE READING THIS** - It is important to note that Wiki has history functionality. So for example, you can see when someone edits a Wiki page and what was changed. So if we accidentally cross something off from our TODO list, then we can always go back to see what was crossed off and when. The same thing is true for progress reports and meeting minutes if that is ever relevant. 

11/27/2020
* Working on fixing some errors in collecting depth data of certain pixels 
    * Went through one frame at a time and collected the coordinates of the pixels showing inconsistent data and added them to a vector
    * Seems like all pixels on outer edge are weird and there's something weird with boundaries of the specified sections
* Fixing outer boundaries
    * So I've come across 3 discussion threads (which is a lot for this camera) that all mention bad data around the edges of the camera. I think I'm going to chalk this up to something beyond my limitations and just omit those data points. We're not really losing any FOV by doing this, we're talking the absolute edge pixels of the image.
* Fixing boundaries of specified sections
   * Yeah I'm just dumb.. In a few places I had > or < in my if-statements that should have been >= or <=. Oops. 
* I think all of the data is clean now! No inaccuracies that I can tell.
* The above statement is regarding the up-close depth data. Anything over ~8m seems to be iffy, but I assume that this is negligible as we probably only want to start buzzing the actuator at ~3m or so (if that). 

# 11/29/2020
* Helped Danny right before weekly standup push the initial code for the raspberry pi to the GitHub

# What to mention in 11/30/2020 meeting
* Fixing inaccurate data collected by the camera
    * Edge cases - I assume it's ok that I just omit these? It shortens the FOV, but we're talking 1 pixel of width and 1 pixel of depth.
    * Fixed section edges - < != <= 
* Finished parts list
    * Located in the Dropbox
* Setting up Raspberry Pi user guide
    * I've done this in the GitHub Wiki
    * The reason for this is that Wiki allows for terminal commands to be formatted in such a way that it is very simple for users to copy and paste the commands into a terminal. I will include a link to the GitHub Wiki page in the Drobox.
    * So far I've updated the guide to the point where the user should be able to connect to their raspberry pi via VNC viewer

# 12/2/2020
* Starting to look over 3D print stuff for the feather boxes and the GoPro camera 
* The bottom of the feather box was still accessible in the old files in the Dropbox. The top is no where to be seen.
    * There are other feather boxes available online, but none that have the small circular hole that house the vibration motor.
    * Decided to just make a top for the current enclosure bottom that is available. Slightly modified the current enclosure because it has small things that aren't needed (spot for wires to leave the box, weird screw positioning, etc.)
* There is a single GoPro mount 3D file available online for another similar camera (T200 series). I modified the 3D file to fit the D435i camera mounting screws. 
* Submitting 3D print orders for both the feather enclosure and the camera mount
* Submitting an order for some screws to mount the camera and some batteries for my caliper for measurements :) 

# 12/3/2020
* Got the prints today
* First impressions:
    * The print quality is terrible. I knew this would be the case, but they are so much worse than I remember. It will work for a prototype, but you would honestly want a better quality for anything you're looking to show off.
    * Due to the print quality, the top of the feather enclosure does not fit snuggly with the bottom of the feather enclosure. I know that this is due to the print quality from the eshop, but I may adjust the tolerance of the lid to allow for poor quality prints for the time being. There's no reason the lid has to fit snuggly since we will eventually order screws to keep the lids on the enclosures.
    * I messed up the file for the camera mount. I know where I went wrong and now that I have batteries for my caliper I can fix it. 

# 12/6/2020
* Starting to work on BLE stuff today
* Looking into ESP NOW
    * Unlimited # of slaves
* Serial communication between pi and feather master

# What to talk about in 12/7 meeting
* Last week I worked on 3D prints
    * Bottom part of feather enclosure was in Dropbox, but top wasn't
    * Had to design a new top
    * New camera -> new 3D GoPro mount. Designed one
    * Quality is even worse than I remember, but it will suffice for a prototype
    * Due to quality, the top of the enclosure won't mesh with the bottom of the enclosure. I will increase the tolerance of the top to allow for poor quality print. This will be fine since the enclosures will eventually be held together with machine screws.
    * I messed up on the camera mount, but I bought batteries for my caliper so I can take more accurate measurements now so the next print will be golden.
    * I also purchased batteries and machines screws for my caliper and to mount the camera.

* Documentation for a new developer to setup a RPi and run my code on it is complete.
    * From start to finish, every single step is written down and well-documented. I truly believe that by following my guide to a T, someone who has no prior experience will be able to set this system up.

# 12/8/2020
* Continued working with the esp32 feathers
* Think I'm making some progress, but I don't want to speak too soon

# 12/9/2020
* Submitted files to be printed
    * Top of enclosure
    * Camera mount

# 12/11/2020
* Received files
    * Camera mount works! It works well enough. The screws I currently have it in are too long, but the shop doesn't have any different lengths in this size so we'll have to order some eventually.
    * The top of the enclosure is so-so. It will work for now, but I'm hesitant to print more. I'm going to see about creating a new file that will allow for a switch to be embedded.
* Working on bluetooth again
    * Right now, the master feather can send individual signals to feathers. I've tested 10 at one time and it seems to work fine. I'm limited to 10 because of cables, but I suppose I could charge batteries and see how many I can run at once.
    * Next step is to get serial communication between the RPi and the master feather working. 

# 12/12/2020
* Bluetooth work
    * RPi and master feather now have serial communication (both ways). RPi can tell the master feather to send a signal to slave feather 1,2,3... and it will do it.
    * Time is negligible. Serial communication happens quicker than the camera can process frames so the camera is the bottleneck (good thing). 
    * Can also send varying data across bluetooth now. So, rather than just interpreting whether there is a message, the slave feathers can parse a message and change vibration intensities accordingly. 
    * This basically completes the bluetooth work. Only thing left to do is send varying data according to the depth data being processed.

# 12/16/2020
* Bluetooth work
    * Varying intensities now works very well. I ran a test function that communicates with a single feather. If the closest pixel on the screen is less than .3m then it vibrates at 255. If it is further then it vibrates at 50.
    * I'm unsure as to what I want to do next. I'm thinking of trying to test the full system, but it's going to be annoying/almost impossible without 8 feather boxes so I may just wait.
* Displaying image
    * I finished the code to display the image alongside the depth data a few weeks ago, but I never integrated the existing code with it on the RPi. I'm going to do that now since we'll need the picture to gauge whether our prototype is accurate.

# 12/19/2020
* Continuing work on getting the image displayed next to data on the RPi
    * Giving up for the day.. No luck

# 12/22/2020
* Grabbed the additional libraries on Daniels wiki page
* Pushed updated branch to GitHub
* Image now can now be displayed on the RPi and the current version of the project is pushed to GitHub
* Updated RPi user guide to reflect current state of GitHub main branch

# 12/23/2020
* Now that image is displayed on RPi I could start adding all of the feathers, but I only brought two back with me so I'm going to try to get the image to display a different color based on depth.
    * This GUI library is terrible to deal with. Going to try 3 approaches to get some form of color displayed over a range of pixels
        * [X] Overlay a new window over the old window and have it be colored, but transparent
        * [X] Change the color of each pixel over a certain range dependent on closest depth in that range (pretty sure this will overwrite the picture)
        * [] Incorporate another GUI library. Don't really want to do this
* None of the above worked. I haven't tried adding another GUI library yet, but I want that to be last case scenario as that will make the project even more confusing more future students.

# 12/27/2020
* Continuing work on the displaying color depth data. 
    * Worked for a few hours. Not really anything worth noting, but I am not sure where to go from here. Posted on a few forums hoping for a response.
 
# 12/30/2020
* Still no progress on displaying a single rectangle on the screen. A big difficulty for me has been the fact that there are rarely compiler errors when trying to draw/add anything to the GUI so I have nothing to go off of. Rather than getting an error to give me some sense of direction, I just won't get the results I want on screen. 

# 1/5/2020
* I've been in contact with Tyler Bell regarding the realsense library
* I realized that the old project had a convenient carrying case to house 8 of the actuator boxes. I've taken dimensions and given them to Tessa so that she can model a new one to house the new actuator boxes.
* Cleaned up a lot of the hardware I've been given over the course of the project. I'll be returning quite a bit to the office sometime this week. I will also pick up a few things when I go to the office like the remaining ankle bracelets, the vest to house the actuator boxes, etc.

# 1/6/2020
* Starting work on putting all of the pieces together.. First step is to merge the old project with the new project. Adding the serial stuff into the new gui stuff.
    * Why are there always so many library conflictions?
    * Fixed them.

# 1/7/2020
* Now that the serial communication works with the new project I am going to start out with two feathers. I will have to quadrants, left and right, that correspond to feather 1 and 2. There will be two intensities: on and off.
    * I want to take this one step at a time. I could immediately add functionality for 8 feathers for 255 intensities, but it would be SUPER difficult to try to test accuracy and for debugging.
* It seems the boxes are a bit slow in changing intensities. I'm not sure how I would find a quantifiable number for that, but it just *seems* slow. 

# 1/8/2020
* Trying to fix the laggy bluetooth today
    * So I guess it was my serial communication that was the iffy part. I increased the baud rate and adjusted a few other things and it seems to be speedy!

# 1/9/2020
* Two quadrants with on/off seems to work great! Going to do varying intensity now.
* As of now there are 7 intensities, including an off intensity. If an object is further than 2 meters, then the feather will not vibrate. The intensity increases down to 0 meters away. These numbers are subject to change, but they work great for now!

# 1/10/2020
* Danny confirmed that the program works well with two feathers and has given the go ahead for expanding to more.

# 1/11/2020
* Today could be the day! I just got 4 quadrants working perfectly. I'm going to try for all 8 quadrants now.
* All 8 quadrants are working!!! WOOOOOOOOO!!!!!
* Looking forward to printing boxes
    * Looking at pushbutton switch options now. I want to include these prior to printing the boxes as we'd just have to print them twice
    * Eshop catalog 13091 is the one I'm going with. I asked my old co-worker to find one to my specifications and this is what he came up with
    * I'll order these this week and hopefully have a few boxes printed my next week at minimum.


# Meeting Monday 1/11/2021
* Tessa will join us next week for meetings (potentially). She will have to get her work schedule figured out. Now would be a good time to look forward at this semester and determine a new time that won't conflict with our new schedules.
* This week I worked on putting all the pieces together. At the time of writing this two feathers work super well. They're quick and accurate. I'm waiting to see what Tessa and Daniel say when they run it then I will expand to 8 of them. 
* The guy who helped me last weekend did not have time this weekend. He also said that he would not be a person of contact (just doesn't want anything extra on his plate).
* I'll update for Tessa -> I asked her to make a 3D model of a holding container for 8 feather boxes and she completed that this week. I believe she also started designing the box to contain the RPi, master feather, etc. She also showed interest in designing the GUI (phone or LCD.. she'll report back to us with her findings)
* It's working!!!!'
* Going forward: I'm going to start printing boxes this week along with soldering a pushbutton switch to each one. I'm also going to go back and clean up the code a bit. There's a lot of commented code that can be done away with. I'm also going to start looking at documentation and updating that.

# 1/12/2021
* Cleaned up some of the code. Added comments and clarifications

# 1/13/2021
* Removed unnecessary libraries. I've barely dented it, but it's going to drive me crazy passing on a project with hundreds of libraries when it only utilizes ~30. It's just confusing for the next group.
* Went to the office and picked up components. I now have the shirt with pockets so I should be able to put the apparatus together and test it out.

# 1/14/2021
* Continued removing libraries.

# 1/15/2021
* Continued removing libraries.

# 1/18/2021
* Submitted order for the new pushbuttons. There's some pushbuttons that I got from the office too and I will have to make the decision as to which one should be used. 
* Designed new feather box with hole in it for pushbutton to go.
* Realizing I'm going to have a lot of design iterations for this feather box
    * M1: Simply the first box that is based off the old design
    * M2: Changed tolerances for the lid so as to get a better press fit.

# 1/19/2021
* Starting M3
    * M3: Drastically reduced total volume of the box. This is an issue, especially with the ankle sleeves as mark 1 will not fit in them. I also received the 8 pushbuttons from the eshop today so M3 also contains a place for me to install them. 
    * M3: Box needs to be ~3-5mm longer. The battery currently only fits at an angle. The place for the USB to be plugged in also needs to be shifted to one side and the place for the button needs to be shifted to the other side.
* Starting M4
    * M4: USB port and pushbutton hole are not centered and are on opposite sides of the same face. The USB port has been moved up. The entirety of the box is 3mm longer.
    * M4: It turned out almost perfect. I had not accounted for the button being placed in the box to affect how the lid fit.
> Sidenote: the original cost of mark 1 to be printed at the eshop was ~$9. The cost to print M3 at home is $0.34.

# 1/20/2021
* Starting M5
    * M5: The only thing changing with M5 is the lid. I'm removing part of the press fit to allow for space where the button will be.
    * M5: Looks good! 
* I just soldered the pushbutton to the battery and assembled the enclosure and it all works and look good. We now have one feather box officially done!

# 1/21/2021
* I've been having trouble with the 3D printer since I got the first box assembled and have not had a successful print since. I'm going to continue diagnosing issues. It's difficult because my prints are getting ~70% done before messing up so debugging the issue is both time intensive and wastes a lot of material.
* Printer issues seem to be fixed. Second box is done.
* Can confirm 5 hours later the printer is still fixed. Should be able to have 6 boxes completed today.

# 1/23/2021
* Continuing prints.. Continuing to have some issues but we're up to 5 boxes complete.

# 1/24/2021
* Completed a full set of 8 boxes. 
* Had to redesign the box holder using Tessa's previous design to better fit the new boxes. Going to print the holder for the boxes now. 

# 1/25/2021
* Holder for the boxes just finished the 17 hour print and it works great.

# Meeting 1/25/2021
* Last week was mainly cleaning up code and libraries
* This week has been designing and printing the new feather boxes. It took 5 design iterations to get to the one that I went with, but it's primary focus is reduction in volume. The original box was huge and wouldn't even fit in the ankle bracelets. The new design is about half the volume and fits in the ankle bracelet. New box has on/off button, but no power indication so that is something to think about for the future.
* Also printed the box holder. Had to make modifications to Tessa's original box holder to adjust for the new boxes, but it was easy since she had already completed it.
* Going forward: I won't be working a whole lot this week. I went over 40 this past week so it will even out this week. I can start looking into/doing whatever needs to be done. 

# 2/2/2021
* Completely read through all of Imgui.h and took notes along the way
* Going to read through all setup procedures and general tips on the wiki tomorrow

# 2/3/2021
* Went through all documentation and setup guide for new project
* Created a new project (completely independent from LEO) and practiced displaying some UI elements on it

# 2/4/2021
* Continued working on this new project
    * I think I have a good understanding of how this library works and the pre-requisites to display UI elements and graphical images
* Looking into exactly how the streamed data from the camera is displayed using the library

# 2/5/2021
* Still confused as to how the SDK 2.0 plays with the Imgui.h library to display processed data. I've gone through all source code, but I'm still having trouble
* Found a helpful thread on the forums where an Intel dev tries to explain it. Still not making total sense to me. I do think I'm narrowing down where the issue might be from. 

# 2/6/2021
* I need a break from reading code like a book. I am going to try on the first prototype and get a feel for how accurate it is. I know this would be a lot better with the UI colorization, but I just need to work on something else.
* I'm realizing that I messed up the ordering of the feathers at some point. I'm going to re-flash all of the feathers and update MAC addresses.
* MAC addresses have been updated and I just tested the whole apparatus again.
* I *think* that it is functioning really well, but it's just so hard to tell. A couple thoughts:
    * I need a USB-A to USB-C cable so that I can run the RPi off of a portable battery. I had one until I gave Tessa the other camera and the included cable.
    * The shirt needs to be TIGHT in order for the feedback to be very noticeable. I noticed the middle actuators (where the shirt is tightest) are really responsive/feel perfect, but on the left and right sides the vibration is much duller due to the shirt being not as tight.
    * Some potential fixes to this are 
        * tailor a better fitting shirt
            * This would need to differ per user so maybe not the best way to go
        * tailor an adjustable apparatus/shirt/vest piece
        * Buy other vibration motors that are more powerful.
 * Ok BIG progress on the UI.
    * So I can now paint a pixel some color on a grayscale.. I've tried this countless times, but I think I realize what was happening this entire time and I will try to explain. 
    * Each frame that is being processed by the camera contains some data and metadata associated with that frame. When I color a singular pixel a different color in memory, the metadata of that frame is being changed. There is a lot of frame processing going on in the backend, but it is all very vague up front. In short, the reason these functions never "worked" is due to the order of operations that I was calling things. I believe what was happening is I would try to color a pixel, but then the frame was being processed in the backend and all updated metadata was being scrubbed. So what was happening was I was successfully coloring in some pixels in a range, but some process in the backend would scrub this data before being shown, thus resulting in a regular picture. 
    * From here I would certainly be able to draw borders of all quadrants. I think after this I will go about displaying a number (1-6) over each quadrant to inform the user what the closest pixel is and the intensity of the corresponding feather actuator. 

# 2/9/2021
* Added 8 quadrants with lines
* Added functionality for buzzers to turn off after program shutdown 
* So I think I have one idea for showing the intensity of each actuator and I'm going to try my best to implement it, but this will likely be the last shebang for this specific GUI. The way I'm doing things is abysmal and I'm honestly ashamed of the code, but this is a prototype after all so oh well.. Going forward, if any more GUI elements are to be added I honestly suggest the GUI be started from a clean slate using OpenCV. It's a lot more convenient and offers more functionality than the Imgui library and I wish I would have found it sooner.

# 2/11/2021
* Making progress on the GUI I started Monday that shows the intensity of each actuator

# 2/12/2021
* Finished the GUI that shows the intensity of each actuator

# Weekly Meeting 2/15/2021
* Added functionality for all feathers to shut off if the program is no longer running
* Created the GUI to show vibration intensity for each actuator/feather
* OpenCV
    * Just something to mention. It really depends on what Dr. Russell/Dr. Braun want me to be working on
* What should I work on?
    * Make the distance adjustable
    * Mess with general things to try to get the apparatus to work "better"?
        * One thing that I've discovered is the intensity setting 1/6 (or 1/6 the total vibration) is practically nothing. Maybe have the lowest intensity be 1/2 the total vibration and go up increments from there? 
    * Prepare for the first prototype test? Such as figuring out how to record screen for research purposes.

# 2/16/2021
* Worked on having the minimum/maximum distance adjustable

# 2/17/2021
* Yesterday I realized that I should know what intensities work best before I do start changing the scalable distance
* 1/2 of 255 seems to be a good starting point. I will continue research on this to get the best fit

# 2/18/2021
* Back at working on the scalable distance
* I will be able to add a sliding bar for the user to adjust this on their own

# 2/19/2021
* Continued work on the scalable distnaced
* Looked into recording software for when we do our trials
    * Kazam seems to be our best option

# Weekly Meeting 2/22/2021
* Started work on a scalable minimum/maximum distance
    * I will try to use a sliding bar for the user to adjust this distance
* Started testing what the minimum intensity for the actuators should be
    * 1/2 of 255 is much better than starting at 1/6, but I'm going to play around with it more
* Looked into screen recording software for when we meet
    * We can use Kazam to record our tests/sessions and save each test as a video file