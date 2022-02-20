# Set Up
* Download [Android Studio](https://developer.android.com/studio) and [Flutter SDK](https://docs.flutter.dev/get-started/install)
* Put Flutter in environment variables:

   * [Windows](https://docs.flutter.dev/get-started/install/windows#update-your-path)
   * [Mac](https://docs.flutter.dev/get-started/install/macos#update-your-path)
* In Android Studio, ensure that File -> Settings -> Languages & Frameworks -> Dart -> Dart SDK path: FLUTTER_DIRECTORY\bin\cache\dart-sdk
* In Android Studio, ensure that File -> Settings -> Appearance & Behavior -> System Settings -> Android SDK
* Android SDK is saved in U:\Users\USER\AppData\Local\Android for Windows
* For Windows, under SDK Tools download Android Emulator Hypervisor Driver for AMD Processors
    * Potential issue with failed download, try solution in https://github.com/google/android-emulator-hypervisor-driver-for-amd-processors/issues/31
* [Set up emulator](https://developer.android.com/studio/run/emulator) in Android Studio
_OR_ [Run on physical device](https://developer.android.com/studio/run/device)