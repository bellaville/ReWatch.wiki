# Required
* Android Studio (2025.2.1 or newer)
* Android 16.0 "Baklava" (API Level 36 or newer)
* Samsung Health Sensor SDK (v1.4.1 or newer)
* Android SDK Platform-Tools (36.0.0 or newer)
* Android SDK Command-line Tools (latest)
* Android Emulator (if no physical watch) (36.2.12 or newer)
* NDK (Side by side)
* CMake

# Steps
1. Clone the git repo to your system (https://github.com/bellaville/ReWatch.git)
2. In Android Studio, select open project and navigate to where you saved the project, and select ReWatch/wearos as the project. (Important to make sure wearos was selected as the folder otherwise the project won't work properly)
3. Connect your device
* Follow this guide for connecting the smartwatch to the IDE: [Watch Developer Options](https://developer.samsung.com/health/sensor/guide/connect-watch.html) and [Health Services Developer Options](https://developer.samsung.com/health/sensor/guide/developer-mode.html)
* Create a new Android Emulated Device. Select Device Manager->Create Virtual Device->Wear OS->Wear OS Small Round, then click finish.
4. At the top of your screen, select the device you want run the app on
5. Press run to start the run process