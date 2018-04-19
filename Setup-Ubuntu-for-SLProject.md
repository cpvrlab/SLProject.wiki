* Install latest LT Ubuntu Setup for 64 bit
  * Add appropriate keyboard layout in System Settings > Text Entry
* Open a terminal do the following installations:
  * sudo apt-get update
  * sudo apt-get install build-essential 
  * sudo apt-get install -y -f -q g++-4.8
  * sudo apt-get install -y -f -q libxxf86vm-dev libxcursor-dev libxrandr-dev libxi-dev libxinerama-dev
  * sudo apt-get install -y -f -q libpng-dev libfontconfig1 mesa-common-dev libglu1-mesa-dev -y
  * sudo apt-get install -y -f -q qtbase5-dev qt5-default qttools5-dev-tools libqt5opengl5-dev
  * sudo apt-get install -y -f -q qtcreator 
  * sudo apt-get install -y -f -q libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
  * sudo apt-get install -y -f -q python-dev python-numpy libtbb2 libtbb-dev
  * sudo apt-get install -y -f -q libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev libudev-dev
* Now we have to build the latest OpenCV from the sources:
  * git clone https://github.com/opencv/opencv.git
  * git clone https://github.com/opencv/opencv_contrib.git
  * cd ~/opencv
  * mkdir build
  * cd build
  * cmake -DCMAKE_BUILD_TYPE=Debug -DOPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules -DCMAKE_INSTALL_PREFIX=/usr/local ../../opencv
  * make -j4
  * sudo make install
* Clone SLProject
  * cd ~
  * git clone -q --branch=master https://github.com/cpvrlab/SLProject.git
  * git submodule update --init --recursive
* Open QtCreator
  * Open the SLProject project file SLProject.pro
  * **Important:** Click in the right bar on Project and **deselect the Shadow Build option**.
  * **Parallel Build:** To speed up the build time you can add the option -j8 (8 for NO. of threads) under Projects > Build Steps > Make Arguments. This make flag is valid for the clang and gcc compiler.
  * In the Build Step Details of the project dialogue deselect the QML Debugging.
  * Click on SLProject in the project tree and choose Rebuild.
  * Click the green run arrow to start the selected application.
  * Above the green run arrow you can choose another startup application.
  * Build all projects
  * Press Start
  