* [**Clone the SLProject GIT repository**](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice
* Install the latest [**CMake**](https://cmake.org/). You need at least CMake Version 3.3.
* Open a terminal in the SLProject root folder and enter:
```
mkdir build_ios
cd build_ios
cmake .. 
  -GXcode 
  -DCMAKE_SYSTEM_NAME=iOS 
  -DCMAKE_SYSTEM_PROCESSOR=arm 
  -DCMAKE_OSX_DEPLOYMENT_TARGET=8.0 
  -DDEVELOPMENT_TEAM_ID="858Y9EWZ4B" 
  -DAPP_BUNDLE_IDENTIFIER="ch.bfh.ti.cpvrlab.demo-sl" 
  -DCODE_SIGN_IDENTITY="Apple Development: Marcus Hudritsch (AC3R56ZPYR)"
```