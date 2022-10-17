SLProject can be built to run in a web browser. We use the [Emscripten](https://emscripten.org/) toolchain, which compiles C/C++ code to a binary instruction format called [WebAssembly](https://webassembly.org/). The generated WASM module can be loaded by ordinary JavaScript at runtime. The browser then compiles the instructions to native machine code and runs it, making it possible to run high-performance code in the browser. To access OpenGL functions, browsers expose the [WebGL API](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API), which Emscripten wraps in standard OpenGL headers. SLProject uses WebGL 2, which is equivalent to OpenGL 3.0 ES.

# Installation
1. Clone the Emscripten SDK:
```
git clone https://github.com/emscripten-core/emsdk.git
```
2. Install and activate the latest SDK version:
```
cd emsdk
./emsdk install latest
./emsdk activate latest
```

# Building
## Terminal
1. Set up the Emscripten environment:
```
. <emsdk>/emsdk_env
```
2. Go into the SLProject directory and checkout the ```wasm``` branch:
```
cd <SLProject>
git checkout wasm
```
3. Create the build directory:
```
mkdir cmake-build-emscripten-debug
```
4. CMake by itself doesn't recognize the Emscripten toolchain. However, Emscripten provides a CMake wrapper (```emcmake```) which adds additional arguments to the CMake command to make it use the Emscripten toolchain. Run CMake with this wrapper:
```
cd cmake-build-emscripten-debug
emcmake cmake -DSL_BUILD_WAI=OFF -DSL_BUILD_WITH_KTX=OFF -DSL_BUILD_WITH_OPENSSL=OFF ..
```
5. Build the demo:
```
cmake --build . --target app-Demo-SLProject
```
6. Copy the data directory into the build directory:
```
cp -r ../data .
```

## CLion
1. Go into the SLProject directory and check out the ```wasm``` branch:
```
cd <SLProject>
git checkout wasm
```
2. Open the SLProject directory in CLion:
3. Register the Emscripten toolchain:
    - Go to ```File > Settings > Build, Execution, Deployment > Toolchains```
    - Add a new toolchain and name it ```Emscripten```
    - Set ```C compiler``` to ```<emsdk>/upstream/emscripten/emcc.bat``` (\<emsdk\> being the path to your Emscripten SDK)
    - Set ```C++ compiler``` to ```<emsdk>/upstream/emscripten/em++.bat``` (\<emsdk\> being the path to your Emscripten SDK)
4. Register the Emscripten Debug profile:
    - Go to ```File > Settings > Build, Execution, Deployment > CMake```
    - Add a new profile and name it ```Debug-Emscripten```
    - Set the toolchain to ```Emscripten```
    - Set the following CMake options: ```-DCMAKE_TOOLCHAIN_FILE=<emsdk>/upstream/emscripten/cmake/Modules/Platform/Emscripten.cmake -DSL_BUILD_WAI=OFF -DSL_BUILD_WITH_KTX=OFF -DSL_BUILD_WITH_OPENSSL=OFF``` (\<emsdk\> being the path to your Emscripten SDK)
5. Build the project with the ```Debug-Emscripten``` profile
6. Copy the ```data``` directory into the ```cmake-build-emscripten-debug``` directory

# Running
6. Run the server script:
```
cd <SLProject>/cmake-build-emscripten-debug
python server.py
```

7. Open your browser and enter [http://localhost:8080](http://localhost:8080)