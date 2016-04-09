After cloning the GIT repository you will have the following folders in the trunc folder:

* **_data**: Folder with assets loaded at run time
 * **images**: Folder with texture images
   * **fonts**: Folder with font images
   * **textures**: Folder with texture images
 * **models**: Folder with 3DS model files
* **_lib**: static library files linked by the applications. Pre-built only for Mac OSX. For all other OS the libraries are generated during the build process. 
* **app-Demo-Android**: VisualStudio project that builds the demo app for android (APK).
* **app-Demo-GLFW**: VisualStudio or QtCreator project that builds the demo app with the GLFW GUI library.
* **app-Demo-iOS**: XCode Project for Mac OSX for iOS5 demo app.
* **app-Demo-Qt**: VisualStudio or QtCreator project that builds the demo app with the Qt GUI library.
* **app-NodeManipulationDemo**: VisualStudio or QtCreator project that builds an app for demonstration of transforms.
* **app-Viewer-Qt**: VisualStudio or QtCreator project that builds the extended viewer app with the Qt GUI library.
* **app-VolumeRendering**: A minimal OpenGL application for testing different volume rendering approaches.
* **exercises**: Folder with module exercises:
 * **ch04_HelloCube_Java**: A minimal Java application that draws a spinnig cube in 3D without OpenGL. It demonstrates the core transforms of the cubes vertices with a viewport, modelview and projection matrix. 
 * **ch04_HelloCube_Net**: The same as the previous but in .NET-C# that runs also in Mono-C#.   
 * **ch06_ColorCube**: Folder for minimal OpenGL application with minimal GLSL shader.  
 * **ch07_DiffuseCube**: Folder for minimal OpenGL application with minimal diffuse lighting shader.  
 * **ch09_TextureMapping**: Folder of the minimal OpenGL ES C++ application with texture mapping (IDE: VisualStudio or Qt Creator).
 * **ch09_TextureMapping_Java**: Folder of the minimal OpenGL ES Java application with texture mapping (IDE: Eclipse).
 * **ch09_TextureMapping_Net**: Folder of the minimal OpenGL ES C# application with texture mapping (IDE: Visual Studio).
 * **ch09_TextureMapping_WebGL**: Folder of the minimal OpenGL WebGL/JavaScript application with texture mapping (IDE: any text editor).
* **includes**: Folder with all SLProject header files. All classes containing OpenGL code begin with SLGL.
* **lib-SLExternal**: External libraries such as ASSIMP, JPEG, PNG, ZLIB & GLFW
* **lib-SLProject**: The SLProject library used by all apps.
 * **source**: Folder with all SLProject source files. All classes containing OpenGL code begin with SLGL.
   * **Math**: All math classes for vectors and matrices
   * **oglsl**: OpenGL GLSL shader files
   * **SL**: Core classes of the SLProject
* **SLProject.sln**: VisualStudio 2013 solution file for all projects.
* **SLProject_no_Qt.sln**: VisualStudio 2013 solution file without Qt GUI apps.
* **SLProject.pro**: QtCreator solution file
* **SLProjectCommon.pro**: SLProject common definitions project file