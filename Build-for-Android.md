

### Build instruction for the Android build using the VS-Android project
* The demo project can also be compiled and build for the Android OS.
 * You need at least a device with Android 2.3.3 (API-10) with a graphic accelerator that supports OpenGL ES 2.0.
 * The build process is done in MS VisualStudio 2012 (yes, you read correctly!)
 * The project uses therefore the [VS-Android project](http://code.google.com/p/vs-android) definition that calls the Apache-ANT tool for building the JAVA layer and the apk (Android Package).
 * You need to install the following before being able to build SLProject for android. You can find a detailed description on how to set up vs-android [here](https://code.google.com/p/vs-android/wiki/Installation). A short guide for the different frameworks is listed below.
  * Java Development Kit (JDK) make sure to install the 32 bit variant.
  * [Android NDK](http://developer.android.com/sdk/ndk/index.html)
   * Download and Install the 32-bit version of the NDK
   * Unzip it somewhere
   * Set an environment variable named ANDROID_NDK_ROOT to point to where you unzipped the NDK. For example: setx ANDROID_NDK_ROOT c:\android-ndk-r10
  * [ANT](http://ant.apache.org/)
   * Unzip it somewhere you like.
   * Set an environment variable named ANT_HOME to point to where you unzipped ANT. For example: setx ANT_HOME c:\apache-ant-1.8.2 
  * [Android SDK](http://developer.android.com/sdk/index.html)
   * Use the installer version since it's the easiest way. Run the 'SDK Manager' after installing and update the android packages.
 * Connect an Android device with the USB cable.
  * Make sure your device has USB debugging enabled.
 * You can check the connection to your device by calling "adb devices" in the console. It starts the USB deamon and returns the device ID. The Android Debug Bridge (adb.exe) is located in {AndroidSDKPath}/plattform-tools. If there is no device ID listed you have a USB connection problem. For my Samsung Galaxy S2 it was not enough to install the Google USB driver from the SDK. I had also to install the Samsung Kies desktop application that installs its own USB driver.
 * The VS project is in general a static library project that is compiled with the GCC arm compiler provided in the Android NDK.
 * Start the build process by building the app-Demo-Android project. It compiles the C/C++ code, the JAVA classes and builds, signs and installs the apk on the device.
 * Until now I was not able to use the debugger via the adb (Android Debug Bridge).
 * The project has a prebuild step that copies all the assets (textures, models and shaders) into the apk folder (_globals/GUI/Android/apk/assets).
 * When the app runs the first time it extracts the compressed asset files into the apps folder on the device.
 * The debug configuration has a postbuild step that starts the logging with adb (adb logcat SLProject:I  `*`:S).
 * In the debug configuration the apk is automatically signed with a development certificate.
 * The realease version has to be properly signed with your certificate. Please read the [http://developer.android.com/tools/publishing/app-signing.html Android docs how to sign an app].
 * You can find the demo project also on the [Android Market](https://market.android.com/details?id=ch.fhnw.comgr&amp;feature=search_result#?t=W251bGwsMSwyLDEsImNoLmZobncuY29tZ3IiXQ). 
 * Final remark on Android development: I'm a newbie on Android development. After several days of struggeling and installing and reinstalling you really feel the nerdy linux background of the Android system. The qualtiy of the graphics driver is good on the block buster selling devices such as the Samsung Galaxys etc. But otherwise you get tons of GLSL compilation errors on rarer devices. There seems to be no debugging options for native apps. You just can log on the output stream and read that with adb. Native code development in Eclipse with deployment is a nightmare. The VS-Android project was a salvation.
 * This port was initially done with a lot of help from Patrick Uhlmann.
 