* You must have installed a Visual Studio IDE with the "Desktop development with C++" option. The community version works fine.
* [**Clone the SLProject GIT repository**](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice
* Install the latest [**CMake**](https://cmake.org/). You need at least CMake Version 3.3.
* **Create a build folder** name e.g. _build-Win64-VS2017_ in the SLProject root folder.
  * Open a console and go into the build directory.
  * Type _cmake -G "Visual Studio 15 2017 Win64" .._ to build the project files for Visual Studio 2017. With _cmake -G_ you get all possible build systems that you could generate the project files for.
  * For Visual Studio 16 2019 the generation changed to: _cmake -G "Visual Studio 16 2019" -A x64 .._
* Double-click the generated **SLProject.sln** solution file to open Visual Studio.
* Build all projects by right-clicking > Build on the **ALL_BUILD** project. It should build all projects without error.
* To run an application you must first set it as the _startup project_ with **right-click > Set as Startup Project**.
  * To run the application you choose **Debug > Start without Debugging**.