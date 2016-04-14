* Clone the GIT repository into a directory of your choice
* In the root directory open the file SLProject.sln with Visual Studio 2013
* You can download a [free Version of VisualStudio](https://www.visualstudio.com/products/visual-studio-community-vs)
  * Note on VS 2015: After the project conversion the lib-SLProject project remains on the Toolset for VS2013. You have to manually change it in the properties > General > Platform Toolset and set it to Visual Studio 2015 (v140) 

* You will see the following projects in the solution:
  * **External**: Virtual folder for external libraries
    * **lib-assimp**: The Assimp library for the import of various 3D file formats.
    * **lib-ovr**: The Oclulus Rift library 
    * **lib-SLExternal**: A collection of most of the external third party libraries
    * **lib-SLExternal-Android**: The same as above but with different settings for Android.
  * **app-Demo-Android**: Demo application running the default scenes for Android devices. See the [Build for Android](https://github.com/cpvrlab/SLProject/wiki/Build-for-Android) wiki for instructions.
  * **app-Demo-GLFW**: Demo application running the default scenes using GLFW3 as a windowing system.
  * **app-Demo-GLFW-OPENCV**: Demo application with GLFW and OpenCV for live camera stream.
  * **app-Demo-Qt**: Demo application running the default scenes using Qt as a windowing system.
  * **app-Viewer-Qt**: Demo application running the default scenes. Window handling and custom GUI are done using Qt.
  * **app-NewNodeTesting**: A small demo application that visualizes how nodes in a scene graph can be manipulated.
  * **ch09_TextureMapping**: A minimal OpenGL ES app in C++. It uses the GLFW library for the GUI interface
  * **ch09_TextureMapping_Net**: A minimal OpenGL ES app in C#. It uses the OpenTK library for the OpenGL wrapping.
  * **ch04_HelloCube_Net**: Renders a wire frame cube with perspective projection without OpenGL. Demo for the simple use of a modelview and projection matrix.
  * **lib-SLProject**: The main SLProject library code.

* Set either the **Debug or Release** configuration and the **x64 platform**.
* Set the **app-Demo-GLFW** project as the active one. It will compile without any further installation.

**Compile and run app-Demo-Qt and app-Viewer-Qt with Visual Studio**
* The Qt demos in SLProject are using a custom build step to be able to utilise the Qt metacompiler.
* For this to work you must install Qt under your computer. [Download](http://qt-project.org/downloads) a specific version at the bottom. You'll need Qt with OpenGL for the projects to compile.
* After the installation make sure that the environment variable **QTDIR** is pointing to the root of your Qt installation.
* Make sure to close Visual Studio and open it again after the installation is complete because all the system information gets loaded on startup only.