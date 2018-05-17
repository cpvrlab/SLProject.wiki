* Clone the GIT repository into a directory of your choice

```sh
cd <Path where ever you want the SLProject folder>
git clone --recursive https://github.com/cpvrlab/SLProject.git
cd SLProject
git submodule update --init --recursive
```

* In the root directory open the file SLProject.sln with Visual Studio 2015 or newer.
* You can download a [free Version of VisualStudio](https://www.visualstudio.com/products/visual-studio-community-vs) for Windows.

* Set either the **Debug or Release** configuration and the **x64 platform**.
* Set the **app-Demo-GLFW** project as the active one by right-click > Set as Startup Program
* Build the project by right-click > Build. It should build without error.

**Compile and run app-Demo-Qt and app-Viewer-Qt with Visual Studio**
* The Qt demos in SLProject are using a custom build step to be able to utilize the Qt metacompiler.
* For this to work you must install Qt on your computer. [Download](http://qt-project.org/downloads) a specific version at the bottom. You'll need Qt with OpenGL for the projects to compile.
* After the installation make sure that the environment variable **QTDIR** is pointing to the root of your Qt installation.
* Make sure to close Visual Studio and open it again after the installation is complete because all the system information gets loaded on startup only.