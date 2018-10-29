* All C++ projects can also be built with the free and platform independent IDE from Qt.
* You can download the [Qt Creator IDE](http://qt-project.org/). For Windows without Visual Studio download the MinGW version with the GNU toolchain. For Windows, we recommend to build and work with [Visual Studio](https://github.com/cpvrlab/SLProject/wiki/Build-on-Windows-with-VisualStudio).
* [Clone the GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice.
* Install the latest [**CMake**](https://cmake.org/). You need at least CMake Version 3.3.
* Open the QtCreator IDE.
* Choose **Open File or Project...** and select the top-level CMakeLists.txt file in the SLProject root folder.
* Expand the proposed **build configurations**. Uncheck all except the **Debug** and the **Release** configuration. Change or leave the proposed build directories. Press **Configure Project**:
![QtCreatorConfigurations](http://cpvrlab.github.io/SLProject_doc/images/SLProject-QtCreator1.png)
* **Parallel build**: Open the **Project Settings** on the left toolbar. Expand the **Build Steps**. In the field **Tool Arguments** enter **-j8**. This guides the make process to build the project in parallel with 8 threads.
![QtCreatorParallelBuild](http://cpvrlab.github.io/SLProject_doc/images/SLProject-QtCreator3.png)
* **Start Application**: Click on the **green run button** to start the selected application. You can select there the application and configuration to start as well:
![QtCreatorStartApplication](http://cpvrlab.github.io/SLProject_doc/images/SLProject-QtCreator2.png)