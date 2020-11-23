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

