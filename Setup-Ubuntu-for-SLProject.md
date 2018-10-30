* Install latest [LT Ubuntu Setup for 64 bit](https://www.ubuntu.com/#download)
  * Add appropriate keyboard layout in System Settings > Text Entry
* Open a terminal do the following installations:
  * sudo apt-get update
  * sudo apt-get install build-essential 
  * sudo apt-get install -y -f -q g++-4.8
  * sudo apt-get install -y -f -q libxxf86vm-dev libxcursor-dev libxrandr-dev libxi-dev libxinerama-dev
  * sudo apt-get install -y -f -q libfontconfig1 mesa-common-dev libglu1-mesa-dev -y
  * sudo apt-get install -y -f -q qtbase5-dev qt5-default qttools5-dev-tools libqt5opengl5-dev
  * sudo apt-get install -y -f -q qtcreator 
  * sudo apt-get install -y -f -q libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
  * sudo apt-get install -y -f -q python-dev python-numpy libtbb2 libtbb-dev
  * sudo apt-get install -y -f -q libpng-dev libjasper-dev libdc1394-22-dev libudev-dev
* Follow the [build instructions for QtCreator](https://github.com/cpvrlab/SLProject/wiki/Build-with-QtCreator).
  