* All C++ projects can also be built with the free and platform independent IDE from Qt.
* You can download the [Qt Creator IDE](http://qt-project.org/). For Windows without Visual Studio download the MinGW version with the GNU toolchain. For Windows, we recommend to build and work with [Visual Studio](https://github.com/cpvrlab/SLProject/wiki/Build-on-Windows-with-VisualStudio).
* [Clone the GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice.
* Install the latest [**CMake**](https://cmake.org/). You need at least CMake Version 3.3.



* **Under Linux:**
  * See wiki on [Setup Ubuntu for SLProject](https://github.com/cpvrlab/SLProject/wiki/Setup-Ubuntu-for-SLProject)
  * [Clone the GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice
  * Start the Qt Creator and open the SLProject.pro file
  * **Important:** Click in the right bar on Project and **deselect the Shadow Build option**.
  * In the Build Step Details of the project dialogue deselect the QML Debugging.
  * Click on SLProject in the project tree and choose Rebuild.
  * Click the green run arrow to start the selected application.
  * Above the green run arrow you can choose another startup application.
* **Parallel Build:** To speed up the build time you can add the option -j8 (8 for NO. of threads) under Projects > Build Steps > Make Arguments. This make flag is valid for the clang and gcc compiler.
