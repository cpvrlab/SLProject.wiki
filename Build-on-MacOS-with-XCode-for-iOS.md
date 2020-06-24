* [**Clone the SLProject GIT repository**](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice
* Install the latest [**CMake**](https://cmake.org/). You need at least CMake Version 3.3.
* Open a terminal in the SLProject root folder and enter:
```
mkdir build_ios
cd build_ios
cmake .. -GXcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_SYSTEM_PROCESSOR=arm -DCMAKE_OSX_DEPLOYMENT_TARGET=8.0
```