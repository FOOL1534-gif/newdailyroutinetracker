# Daily Routine Tracker — Android project

This is an Android Studio project wrapping the offline Daily Routine Tracker HTML app in a WebView.

## Build an APK
1. Install Android Studio and an Android SDK (API 35 recommended).
2. Open this folder (`DailyRoutineTrackerAndroid`) in Android Studio.
3. Allow Gradle sync and install any prompted SDK components.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK is typically at `app/build/outputs/apk/debug/app-debug.apk`.

The app stores habit state in WebView local storage on the device and does not need internet for routine tracking.
