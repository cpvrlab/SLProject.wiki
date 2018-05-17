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
* If you build one of the **exercises projects** you must set the correct working directory:
  * Right-click on the project > Properties
  * Choose Configuration Properties > Debugging
  * Set Working Directory to **$(TargetDir)**