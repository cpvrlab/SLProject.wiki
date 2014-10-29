#summary Build instructions for MS Visual Studio 2013.

  * Check out the SVN repository into a directory of your choice
  * In the root of your checkout directory open the file SLProject.sln with Visual Studio 2013
   ** You can download a free Version of !VisualStudio at [http://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx Microsoft]
  * You will see 11 projects in the solution:
    * *app-Demo-Android*: Demo application running the default scenes and SLProject gui for android devices. See the BuildAndroid wiki for instructions.
   * *app-Demo-GLFW*: Demo application running the default scenes and SLProject gui and using GLFW3 as a windowing system.
   * *app-Demo-Qt*: Demo application running the default scenes and SLProject gui and using Qt as a windowing system.
   * *app-Viewer-Qt*: Demo application running the default scenes. Window handling and custom GUI are done using Qt.
   * *app-!NewNodeTesting*: A small demo application that visualizes how nodes in a scene graph can be manipulated.
   * *ch09`_`!TextureMapping*: A minimal OpenGL ES app in C++. It uses the GLFW library for the GUI interface
   * *ch09`_`!TextureMapping_Net*: A minimal OpenGL ES app in C#. It uses the OpenTK library for the OpenGL wrapping.
   * *ch04`_`!HelloCube`_`Net*: Renders a wire frame cube with perspective projection without OpenGL. Demo for the simple use of a modelview and projection matrix.
   * *lib-SLExternal*: A collection of most of the external third party libraries used for SLProject.
   * *lib-SLProject*: The main SLProject library code.
   * *lib-SLExternal-Android*: A collection of most of the external third party libraries used for SLProject on android.
  * Set either the Debug or Release configuration and either the Win32 or x64 platform.
  * app-Demo-GLFW will compile without any further installation. To be able to compile and run app-Demo-Android please follow the steps listed under BuildAndroid in the wiki. To compile and build the two Qt demos follow the steps below.

*Compile and run app-Demo-Qt and app-Viewer-Qt with Visual Studio*

  * The Qt demos in SLProject are using a custom build step to be able to utilise the Qt metacompiler.
  * For this to work you must install Qt under your computer. 
    * Go to [http://qt-project.org/downloads] and download a specific version at the bottom. You'll need Qt with OpenGL for the projects to compile.
  * After the installation make sure that the environment variable *QTDIR* is pointing to the root of your Qt installation.
  * Make sure to close Visual Studio and open it again after the installation is complete because all the system information gets loaded on startup only.
 