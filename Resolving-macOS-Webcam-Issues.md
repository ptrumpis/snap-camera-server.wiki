## Snap Camera running but webcam not working?
So you managed to get Snap Camera working, but now your webcam is not showing as a source or is showing a blank/yellow screen?

The following steps will help you get the problem under control. After each step you can test whether your webcam is working as expected. This will help you in the future to know exactly what the problem was.

Steps 1 and 2 require a restart in recovery mode. These two steps can also be combined by running the terminal commands one after the other.

## 1. Restore legacy video device support
1. Restart your Mac into Recovery Mode.
   - [Use macOS Recovery on a Mac with Apple silicon](https://support.apple.com/guide/mac-help/mchl82829c17/mac)
   - [Use macOS Recovery on an Intel-based Mac](https://support.apple.com/guide/mac-help/use-macos-recovery-on-an-intel-based-mac-mchl338cf9a8/mac)
2. Click the Options button, then click Continue.
3. From the Utilities menu, choose Terminal.
4. Enter this command:
   ```sh
   system-override legacy-camera-plugins-without-sw-camera-indication=on
   ```
   If you receive the error message: `command not found` you will have to [Turn off FileVault on Mac](https://support.apple.com/guide/mac-help/mchlp2560/14.0/mac/14.0) first.
5. Press Enter/Return.
   - Depending on your system configuration, you might be prompted to complete additional steps.
6. Quit Terminal.
7. Reboot your Mac
   - (From the Apple menu, choose Restart)

## 2. Enabling DAL plugins
1. Restart your Mac into Recovery Mode.
2. Click the Options button, then click Continue.
3. From the Utilities menu, choose Terminal.
4. Enter this command:
   ```sh
   csrutil enable --without fs
    ```
5. Press Enter/Return.
6. Quit Terminal.
7. Reboot your Mac
   - (From the Apple menu, choose Restart)

## 3. Check App Permissions Settings
1. Click the Apple menu and select `System Settings > Privacy & Security`.
2. Click `Camera` in the right menu and you will find the applications that have access to the camera.
3. Toggle on the applications you're using to have access to your camera.

## 4. Check Screen Time Settings
1. Click the Apple menu and select `System Settings`
2. Click `Screen Time > Content & Privacy`.
3. Click `App Restrictions` and ensure the `Allow Camera` option is toggled on.
4. Return to the Screen Time menu and click App Limits. If you need to use your camera with an app in the list, make sure the app is off or not selected.

## 5. Restart Camera-Related Processes
1. Open a new Terminal (`Finder > Applications > Utilities > Terminal`).
2. Enter the first command:
   ```sh
   sudo killall VDCAssistant AppleCameraAssistant appleh13camerad
   ```
3. Press Enter/Return.
4. Enter the second command:
   ```sh
   sudo launchctl kickstart -k system/com.apple.appleh13camerad
   ```
5. Press Enter/Return.

***

Still no luck with your webcam? Make sure to read the helpful link below.

### Helpful Links
- [If you can't use your camera or video output device after updating to macOS Sonoma 14.1](https://support.apple.com/en-us/108387)
- [Mac Camera Not Working after Sequoia Update? 11 Quick Fixes](https://www.drbuho.com/how-to/fix-mac-camera-not-working)
- [How to Fix Camera Not Working in macOS Sonoma](https://www.macobserver.com/tips/how-to/webcam-not-working-macos/)
- [macOS Virtual Camera Compatibility](https://www.obsbot.com/explore/obsbot-webcam/macos-virtual-camera)
- [Enabling DAL plugins on macOS](https://www.nilsstreedain.com/blog/2021/09/21/enabling-dal-plugins-on-macos/)
