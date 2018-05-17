* All C++ projects can also be built with the free and platform independent IDE from Qt.
* Make sure that you have defined the QTDIR environment variable.
* Make sure that you add the QTDIR/bin folder to the path environment variable.
* You need a C++ 11 ready compiler. The latest versions of GCC or LLVM clang are ok.
* You can download the [Qt Creator IDE](http://qt-project.org/). For Windows without Visual Studio download the MinGW version with the GNU toolchain. For Windows we recommend to build and work with [Visual Studio](https://github.com/cpvrlab/SLProject/wiki/Build-on-Windows-with-VisualStudio).

**Build SLProject for Qt**
* **Under Windows:**
  * [Clone the GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice
  * Start the Qt Creator and open the SLProject.pro file.
  * We recommend the Microsoft Platform tools with the VisualStudio compiler. MinGW compiles very slow and is not recommended.
  * **Important:** Click in the right bar on Project and **deselect the Shadow Build option**.
  * In the Build Step Details of the project dialogue deselect the QML Debugging.
* **Under Mac OSX:**
  * [Clone the GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice
  * Start the Qt Creator and open the SLProject.pro file
  * Choose **Desktop Qt 5.x for clang 64bit** build environment and press Configure
  * **Important:** Click in the right bar on Project and **deselect the Shadow Build option**.
  * In the Build Step Details of the project dialogue deselect the QML Debugging.
  * Ignore the errors due to the OpenCV dylibs.
  * If the error occurs because of a missing library **libwebp.dylib** you have to install the Google libwebp library. You do this best with [Mac-Ports](https://developers.google.com/speed/webp/docs/precompiled).
  * Click on SLProject in the project tree and choose Rebuild.
  * Click the green run arrow to start the selected application.
  * Above the green run arrow you can choose another startup application.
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
