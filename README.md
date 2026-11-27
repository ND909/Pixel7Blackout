# Pixel Blackout (experimental)

A minimal Android Studio project that adds black overlay windows at the top and bottom of the display. Heights and corner radius are adjustable in dp.

## Build
1. Install Android Studio and its Android SDK.
2. Open this folder in Android Studio.
3. Let Gradle sync, then choose **Build > Build APK(s)**.
4. Install the debug APK on your Pixel 7.

## Enable
1. Open Pixel Blackout.
2. Tap **Grant overlay permission** and allow it.
3. Tap **Enable blackout**.
4. Adjust the sliders. Changes apply while the service is running.

## Limitations / safety
- This is an experimental overlay, not a system-bar replacement. Android may draw status/navigation bars above app overlays, and protected system UI/lock screen may prevent coverage.
- It does not hide status icons or change system bar insets; it paints black rectangles over the display area.
- Android may stop the service. Re-enable it from the app if needed.
- Use only if you understand the overlay permission. The app does not collect or transmit data.
- `enabled` auto-start preference is not yet exposed in the UI; boot receiver is included as a starting point.
