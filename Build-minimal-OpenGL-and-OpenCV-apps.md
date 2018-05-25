**Minimal OpenGL and OpenCV Apps**

* The minimal **OpenGL** with different languages apps are located in the folder exercises and begin with ch04_* to ch09_*.
* The minimal **OpenCV** apps in C++ are in the same folder exercises and begin with cv**_*. 

The purpose of these minimal OpenGL apps is:
* To help students to have a minimal OpenGL app in their language up & running.
* To help somebody to migrate an OpenGL app from one language to another, why ever this has to be done. The code in these examples is therefore as similar as it can be.
* To demonstrate how platform independent and portable OpenGL is.
* To demonstrate how easy it is to use modern (core profile) OpenGL in a specific language.
* It's not the goal to learn OpenGL or GLSL from these apps. They only draw a textured rectangle that can be rotated with the mouse. But it's done with core profile OpenGL with vertex buffer objects and two simple GLSL shaders for diffuse lighting. The biggest difference among the languages is the loading of the texture file.
* It's also not the goal to prove that it doesn't matter which language you use for big OpenGL projects. The SLProject will always remain in C++ because you can never have enough performance.

**Minimal OpenGL or OpenCV Apps in **C++** in Visual Studio**
  * Open the SLProject solution file SLProject.sln in Visual Studio
  * Set one of the projects as Startup project (menu Project)
  * Build & run the application.

**Minimal OpenGL or OpenCV Apps in **C++** in Qt Creator**
* Download the Qt Creator IDE at http://qt-project.org/.
  * The minimal app does NOT use the Qt library itself. Qt Creator is just a good and free IDE.
* Open the SLProject.pro file with the menu File > Open File. 
  * Choose the proposed build configuration for your desktop environment.
  * Deselect the Shadow Build option in the project settings.
* Open the SLProject_exercises.pro file. 
  * Choose the proposed build configuration for your desktop environment.
  * Deselect the Shadow Build option in the project
* Select one of the exercises apps and build and run it.

**Minimal OpenGL App in **C#** in Visual Studio**
* Open the SLProject solution file SLProject.sln in Visual Studio
* Set the ch09_TextureMapping_Net project as Startup project (menu Project)
* Build & run the application.
* The app uses the OpenTK framework for OpenGL binding. The OpenTK.dll is in the project folder for simplicity. Please see the [OpenTK](http://www.opentk.com) website for further information.

**Minimal OpenGL App in **Java** (needs improvements on OSX)**
* Be sure that you checked out the GIT repository to a local drive and not to a network drive.
* The project requires the Eclipse IDE. Please [download](http://www.eclipse.org/downloads) & install it first.
* The project uses JOGL for the OpenGL JNI (Java Native Interface) binding to OpenGL.
* Start Eclipse and choose any workspace you want.
* Use the menu {File > Import > General > Existing Project into Workspace} to import the project in the folder ch09_TextureMapping_Java.
* Run the build.ant script that extracts the right jogl archives into the lib folder.
* Press F5 to refresh the project tree. You should see now the lib folder.
* Build & run the application.
* This port was done with a lot of help from Simon Spörri.
* On Mac OSX it seems to work only with Java 1.6 so far.

**Minimal App in WebGL and JavaScript**
* [WebGL](http://www.khronos.org/webgl/wiki/Main_Page) is the JavaScript binding for OpenGL ES2.
* For security reason the HTML-page that includes the WebGL HTML5 canvas needs to be called from a web server. For local development we therefore need a simple local web server. I suggest to download the language Python that provides such a simple web server.
* Start the python web server with: python -m http.server 8000
* I recommend the Google web browser Chrome for WebGL development.
* Open the file !TextureMapping.WebGL.html in Chrome with the URL: http://localhost:8000/TextureMapping.WebGL.html
* The Chrome browser has good development tool integrated. Look for them in the menu.