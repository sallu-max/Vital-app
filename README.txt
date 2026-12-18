VITAL — Native Android project for cloud APK builders
======================================================

This ZIP is structured as a native Android Gradle project and includes an explicit Gradle wrapper version (Gradle 8.7):
- settings.gradle
- root build.gradle
- app/build.gradle
- AndroidManifest.xml
- Kotlin MainActivity
- WebView-based VITAL wellness UI
- Android TYPE_STEP_COUNTER sensor bridge
- Runtime ACTIVITY_RECOGNITION permission request
- Animated onboarding, profile settings and Instagram/Developer links

Cloud builder:
1. Upload this ZIP (not the older VITAL_Android_Project.zip).
2. If asked for application/bundle identifier, enter: com.vital.app
3. Choose Build APK.

Android Studio:
1. Open the extracted folder as an existing project.
2. Let Gradle sync and install required SDK components.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).

Step counter:
- Requires a physical Android phone with a hardware TYPE_STEP_COUNTER sensor.
- Android 10+ asks for Physical activity permission.
- The app uses a WebView bridge to read the Android sensor.
- Some devices may not contain the sensor; manual activity tracking remains available.
- Sensor readings are cumulative since boot; VITAL stores a daily baseline.

This is project source, not a precompiled APK. A cloud builder/Android SDK must compile it.
General wellness tracker only; not a medical device.


Latest UI update:
- Bottom Help & Support screen with the exact developer-supplied QR image (support-qr.jpg).
- ₹9 amount display and non-verifying 'I've Paid' acknowledgement.
- Single clickable Instagram-logo developer link to @cleepy_.
