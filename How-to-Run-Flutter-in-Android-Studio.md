# Set Up
* Download [Android Studio](https://developer.android.com/studio) and [Flutter SDK](https://docs.flutter.dev/get-started/install)
* Put Flutter in environment variables:

   * [Windows](https://docs.flutter.dev/get-started/install/windows#update-your-path)
   * [Mac](https://docs.flutter.dev/get-started/install/macos#update-your-path)
* In Android Studio, ensure that File -> Settings -> Languages & Frameworks -> Dart -> Dart SDK path: FLUTTER_DIRECTORY\bin\cache\dart-sdk
   * Note: If cloning the project from Git, you may need to manually install the Flutter and Dart plugins before this options shows up. To do this, go to File -> Settings -> Plugins, then search for and install "Flutter" by flutter.dev. This will also install the Dart plugin.
* In Android Studio, ensure that File -> Settings -> Appearance & Behavior -> System Settings -> Android SDK
* Android SDK is saved in U:\Users\USER\AppData\Local\Android for Windows
* For Windows (this step is not needed for Mac), under SDK Tools download Android Emulator Hypervisor Driver for AMD Processors
    * Potential issue with failed download, try solution in https://github.com/google/android-emulator-hypervisor-driver-for-amd-processors/issues/31
* [Set up emulator](https://developer.android.com/studio/run/emulator) in Android Studio
_OR_ [Run on physical device](https://developer.android.com/studio/run/device)

# Running Emulator
* [Android Studio](https://developer.android.com/training/basics/firstapp/running-app)
* [Command Line/Terminal](https://developer.android.com/studio/run/emulator-commandline)
    * In command line or terminal, cd to flutter directory
    * Run `flutter emulators` to view available emulators
    * Run `flutter emulators --launch EMULATOR_NAME` to start emulator
    * Select emulator in Android Studio
    * Update your code, see live changes on emualator
    * ctrl-c in command line/terminal to shut down the emulator

# Exporting the App
* From main mobile app directory, find ...\build\app\outputs\apk\app.apk and copy that file onto an Android phone
* Not sure how newer phones might deal with this, but previous team copied the .apk file directly into the Internal Storage folder and used a file explorer app to find the file and install the app
    * Many guides say to build the .apk, but don't clarify where to find that option. Previous team found the above workaround, but it might be important to take note of those instructions
* File -> Profile or Debug APK -> navigate to ...\build\app\outputs\apk\app.apk and select the .apk file
* In the app.apk window, Build -> Generate Signed Bundle / APK
* Select APK for a manual installation, and Bundle for the Play Store
* Create a new key and keep it somewhere in the main directory
* If all goes well, the file will be in ...\build\app\outputs\apk\release
