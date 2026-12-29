# Factory Reset Lock (Android Studio project)

This is a small Java Android app that requests the Android device-policy restriction
`UserManager.DISALLOW_FACTORY_RESET`.

## Build
1. Open this folder in Android Studio.
2. Allow Gradle sync and install any requested Android SDK platform/build tools.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

## Important limitation
The app must be provisioned as the **Device Owner** to apply this restriction.
Ordinary installation or activating it as a regular Device Admin is not enough.
On a personally owned device, Device Owner provisioning generally requires a freshly
reset device during the initial setup flow. Do not reset a device unless its data is
backed up and you are authorized to manage it.

For lab testing only, after installing the app on a freshly reset test device and
before adding accounts, Android's ADB provisioning command is:

    adb shell dpm set-device-owner com.example.factoryresetlock/.MyDeviceAdminReceiver

This command will fail if the device is already set up, has accounts, or is managed
by another organization. Do not use it to bypass or take control away from an existing
organization's MDM enrollment. The app does not defeat recovery-mode resets or remote
wipe commands issued by an organization that manages the device.

To remove the restriction from inside the app, use **Remove restriction** while the
app remains Device Owner. Removing the app's Device Owner status is a separate
administrative operation.
