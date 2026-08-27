# Demo App

The demo app provides a small, observable surface for calling the plugin methods and reading every callback status. Use it to validate Google Play delivery before integrating the same flow into a production Cordova application.

## Requirements

To detect and install a real update, use:

- An Android device or emulator image with the **Google Play Store**.
- Active **Google Play Services**.
- A Google account signed in to the Play Store.
- The demo installed from Google Play or from an **Internal App Sharing** link—not merely sideloaded.

The installed build and update must also have compatible package IDs, signing identities, and version codes. See [Testing In-App Updates](Testing-In-App-Updates) for the complete setup.

## Demo links

- [Google Play listing](https://play.google.com/store/apps/details?id=com.andreszs.inappupdate.demo)
- [Demo source code](https://github.com/andreszs/cordova-plugin-demos/tree/main/com.andreszs.inappupdate.demo)
- [Original demo article](https://www.andreszsogon.com/cordova-in-app-update-plugin-demo-app/)

## Verified flexible-update sequence

The current screenshots record a complete test using demo app **1.4.1** as the installed base, demo app **1.4.2** as the available update, and plugin **2.3.0** in both builds.

1. Launch demo 1.4.1 and confirm that it reports plugin 2.3.0.
2. Optionally enter the completion message, button label, and `#RRGGBB` button color, then call `setSnackbarOptions()`. The `SUCCESS` callback confirms that the values were accepted.
3. Call `getUpdateAvailability()` and confirm `UPDATE_AVAILABLE`.
4. Call `updateFlexible()`. The plugin reports `UPDATE_PROMPT` and Google Play displays its flexible-update prompt.
5. Select **Update**. The plugin reports `RESULT_OK`, followed by one or more `DOWNLOADING` callbacks while the app remains usable.
6. When the callback reaches `DOWNLOADED`, plugin 2.3.0 displays a native, non-cancelable `android.app.AlertDialog` using the configured values.
7. Press the configured button. It calls `appUpdateManager.completeUpdate()`, allowing Google Play to install the update and restart the app.
8. After relaunch, confirm demo app 1.4.2 and plugin 2.3.0.

> [!IMPORTANT]
> The completion prompt shown below is the current native `AlertDialog`. It is not the Material Snackbar shown in older article screenshots.

## Screenshot gallery

All images are loaded from the main repository so that they also render from this separate wiki repository.

| Demo ready | Completion options |
| --- | --- |
| <img src="https://raw.githubusercontent.com/andreszs/cordova-plugin-in-app-updates/main/assets/screenshots/cordova.in_app_updates_7_main_2.3.0.png" width="280" alt="Demo app ready with its update methods" /> | <img src="https://raw.githubusercontent.com/andreszs/cordova-plugin-in-app-updates/main/assets/screenshots/cordova.in_app_updates_8_completion_options_2.3.0.png" width="280" alt="Completion dialog message, button, and color options in demo 1.4.1 with plugin 2.3.0" /> |
| **Options accepted** | **Update available** |
| <img src="https://raw.githubusercontent.com/andreszs/cordova-plugin-in-app-updates/main/assets/screenshots/cordova.in_app_updates_9_options_success_2.3.0.png" width="280" alt="SUCCESS callback from setSnackbarOptions" /> | <img src="https://raw.githubusercontent.com/andreszs/cordova-plugin-in-app-updates/main/assets/screenshots/cordova.in_app_updates_10_update_available_2.3.0.png" width="280" alt="UPDATE_AVAILABLE callback from getUpdateAvailability" /> |
| **Google Play flexible prompt** | **Flexible update accepted** |
| <img src="https://raw.githubusercontent.com/andreszs/cordova-plugin-in-app-updates/main/assets/screenshots/cordova.in_app_updates_11_flexible_prompt_2.3.0.png" width="280" alt="Google Play flexible update prompt" /> | <img src="https://raw.githubusercontent.com/andreszs/cordova-plugin-in-app-updates/main/assets/screenshots/cordova.in_app_updates_12_flexible_started_2.3.0.png" width="280" alt="RESULT_OK callback after accepting the flexible update" /> |
| **Native completion dialog** | **Updated app** |
| <img src="https://raw.githubusercontent.com/andreszs/cordova-plugin-in-app-updates/main/assets/screenshots/cordova.in_app_updates_13_native_completion_dialog_2.3.0.png" width="280" alt="Native non-cancelable completion AlertDialog in plugin 2.3.0" /> | <img src="https://raw.githubusercontent.com/andreszs/cordova-plugin-in-app-updates/main/assets/screenshots/cordova.in_app_updates_14_updated_1.4.2_plugin_2.3.0.png" width="280" alt="Demo app updated to 1.4.2 with plugin 2.3.0" /> |

The UI deliberately exposes the plugin calls separately. A production app can choose when to check and whether to offer a flexible or immediate update based on its own update policy.
