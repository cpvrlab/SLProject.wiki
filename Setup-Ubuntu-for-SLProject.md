* Install latest LT Ubuntu Setup for 64 bit
  * Add appropriate keyboard layout in System Settings > Text Entry
* Open a terminal do the following installations:
  * sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y
  * sudo add-apt-repository ppa:ubuntu-sdk-team/ppa -y
  * sudo apt-get update -qq -y  * 
  * sudo apt-get install -qq g++-4.8
  * sudo apt-get install libxxf86vm-dev libxcursor-dev libxrandr-dev libxi-dev libxinerama-dev libpng-dev libudev-dev
  * sudo apt-get install -f qtbase5-dev qt5-default qttools5-dev-tools libqt5opengl5-dev
  