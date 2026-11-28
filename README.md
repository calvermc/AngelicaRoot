# AngelicaRoot

Safe Android app scaffold for Xiaomi Redmi 9C (`angelica`), written in Kotlin.

## Current features
- Dark UI.
- Device profile display for the supplied Redmi 9C configuration.
- Read-only root indicators: checks common `su` file locations.
- `BOOT_COMPLETED` receiver records the last successful boot event.
- Manual refresh of root indicators.

## Important limitations
- This app does **not** install root, unlock the bootloader, patch boot images, or run exploits.
- Finding an `su` file is only an indicator; it does not prove working root access.
- Not finding one does not prove the device is unrooted.
- A normal Android app cannot silently regain temporary root after reboot. The boot receiver only records the boot event.
- No exploit has been verified for the supplied MT6765 / Android 10 / kernel 4.9.190 configuration.

## Build
1. Open this folder in Android Studio.
2. Use JDK 17.
3. Allow Gradle sync to download Android Gradle Plugin 8.7.3 and Kotlin plugin 2.0.21.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).

Minimum SDK: 29 (Android 10). Compile SDK: 35.
