* All C++ projects can also be built with the platform-independent IDE **CLion** from [JetBrains](https://www.jetbrains.com/clion/specials/clion/clion.html). The advantage is that CLion uses cmake directly and does not create an additional project definition. For Windows without Visual Studio download the MinGW version with the GNU toolchain. For Windows, we recommend to build and work with [Visual Studio](https://github.com/cpvrlab/SLProject/wiki/Build-on-Windows-with-VisualStudio).
* [Clone the SLProject GIT repository](https://github.com/cpvrlab/SLProject/wiki/How-to-clone-SLProject) into a directory of your choice.
* Open the CLion IDE.
  * Choose _Import Project from Sources_ on the Welcome screen.
  * Select the top-level CMakeLists.txt file in the SLProject root folder.
  * Choose _Open Existing Project_
  * Wait for the configuration to complete.
* Press the _Hammer Button_ on the top toolbar to build all projects.
  * **Note**: CLion on Windows uses NMake as the default build system. NMake doesn't support parallel builds, which makes the compilation process incredibly slow. It's highly recommended that you switch to a better build system such as [Ninja](https://ninja-build.org/).
    * Go to _File > Settings... > Build, Execution, Deployment > CMake_
    * Add _-G Ninja_ to the CMake options of the Debug configuration
* Press the _Run Button_ on the top toolbar to run the selected app|configuration.
* The CLion defines by default only the _Debug_ configuration. The Release configuration has to be added manually:
  * Go to _File > Settings... > Build, Execution, Deployment > CMake_
  * Press the _+_ button to add a new configuration (CLion automatically chooses the Release configuration)
  * Add the CMake option _-G Ninja_ if you use Windows and want to run parallel builds
  * Press on _OK_
