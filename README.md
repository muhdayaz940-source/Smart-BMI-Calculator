# Smart BMI Calculator (Android)

A lightweight native Android BMI calculator written in Java. It works offline and stores the latest 10 calculations locally on the device.

## Features
- BMI calculation using metric (kg/cm) or imperial (lb/feet/inches) units
- Age entry and sex field (sex is not used to alter adult BMI thresholds)
- Adult BMI category and estimated healthy-weight range
- Local calculation history with clear-history option
- No internet permission and no analytics SDK
- Android 6.0+ support (minSdk 23)

## Build with Android Studio
1. Install the latest stable Android Studio.
2. Install Android SDK Platform 36 and a compatible Android Gradle Plugin/Gradle version when prompted.
3. Choose **Open** and select this `SmartBMICalculator` folder.
4. Let Gradle sync. Android Studio may prompt you to install missing build components.
5. Connect an Android phone with USB debugging enabled, or create an emulator.
6. Press **Run** to install and test.

## Create a Play Store bundle
1. In Android Studio, choose **Build > Generate Signed Bundle / APK**.
2. Select **Android App Bundle**.
3. Create and securely back up your upload keystore and passwords. Do not share them.
4. Build the signed `.aab` bundle.
5. Upload the `.aab` in Google Play Console and complete the store listing, app-content declarations, data-safety form, and testing requirements.

## Important notes
- This is a starter MVP source project. It has not been compiled or device-tested in this environment.
- BMI is a screening measure, not a diagnosis. Adult BMI categories are not appropriate for children and teenagers; their BMI must be interpreted using age- and sex-specific growth charts.
- The app stores history only on the device using Android SharedPreferences. It does not send measurements to a server.
- Before public release, test on real devices, review accessibility and localization, add Play Store screenshots, and complete Google's current policy declarations.
- Package/application ID currently: `com.smartbmi.calculator`. Choose the final unique ID before first publication; changing it later creates a different Play Store app.
