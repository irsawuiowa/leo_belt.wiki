# How to have rs-align-advanced work on the pi

### First, copy and paste the librealsense library to the desktop (this will be used for developing) 
> * Navigate to examples and rs-align-advanced, and use this as the development folder

### Next, install the additional necessary libraries
> * sudo apt-get update 
> * sudo apt-get build-dep glfw
> * sudo apt-get install freeglut3
> * sudo apt-get install freeglut3-dev
> * sudo apt-get install binutils-gold
> * sudo apt-get install g++ cmake
> * sudo apt-get install libglew-dev
> * sudo apt-get install g++
> * sudo apt-get install mesa-common-dev
> * sudo apt-get install build-essential
> * sudo apt-get install libglew1.5-dev libglm-dev

### Copy the CMakeListsRSALIGN.txt file and replace your CMakeLists.txt file components.

* [CMakeListsRSALIGN.txt](https://github.com/irsawuiowa/leo_belt/blob/b2e508982552aad238013a16c1ab4dc28c0c2c58/CMakeListsRSALIGN.txt)

^^^^^CHANGED IN GIT, 
















Created by Daniel: Tuesday, Dec 22