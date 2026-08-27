# Testing In-App Updates

Google Play decides whether an in-app update is available. A successful plugin call alone cannot make a sideloaded or incompatible build eligible.

## What Google Play requires

Before testing, verify all of the following:

- The device or emulator has Google Play Store and Google Play Services, and a Google account is signed in.
- The account owns or is entitled to the app. Installing it from Google Play at least once establishes ownership.
- The installed base build came from Google Play or an Internal App Sharing URL.
- The base and update use the same application ID (package name).
- Their signatures are compatible. For Internal App Sharing, upload both artifacts through Internal App Sharing so Google Play re-signs both with the same Internal App Sharing key.
- The update has a strictly higher `versionCode` than the installed build.
- The account can access the relevant sharing link or testing track.

Google's current [in-app update testing guide](https://developer.android.com/guide/playcore/in-app-updates/test) documents the package, signature, ownership, and version-code requirements.

> [!WARNING]
> Disable automatic updates for the test app, or control them carefully, before preparing the base build. Otherwise Google Play may replace it before the in-app flow is tested.

## Recommended: Internal App Sharing

Internal App Sharing is the quickest repeatable method because uploads are available through temporary Google Play links without waiting for a testing-track release. See Google's [Internal App Sharing instructions](https://support.google.com/googleplay/android-developer/answer/9844679?hl=en).

1. Enable Internal App Sharing in the Play Store on the test device: open **Play Store → Settings → About**, tap **Play Store version** seven times, then enable **Internal app sharing** when the developer option appears.
2. Upload a base APK or app bundle whose `versionCode` is lower than the intended update.
3. Upload the update APK or app bundle with the same application ID and a higher `versionCode`.
4. On the test device, open the base version's Internal App Sharing link and install it from the Google Play page.
5. Open the higher version's Internal App Sharing link, but **do not install it manually** from the page that appears.
6. Launch the installed demo, call `getUpdateAvailability()`, and confirm `UPDATE_AVAILABLE`.
7. Call `updateFlexible()`.
8. Accept the Google Play update prompt.
9. Keep the app open or use it while the download proceeds; wait for the plugin callback to report `DOWNLOADED`.
10. Verify that plugin 2.3.0 displays the native, non-cancelable completion `AlertDialog`.
11. Press the configured dialog button and confirm that the plugin calls `appUpdateManager.completeUpdate()`.
12. Confirm Google Play installation, app restart, and the new `versionCode` or user-facing version.

> [!CAUTION]
> Internal App Sharing links expire and may grant access to test builds. Keep them in your private test records; do not add them to the wiki, source repository, issues, or other public documentation.

If `UPDATE_AVAILABLE` does not appear immediately, reopen the higher-version link, confirm the same Google account is active, close and reopen the Play Store and app, and allow time for Google Play state to propagate. Clearing the Play Store cache can help in some environments, but it is not a guaranteed or normally required step.

## Internal Testing track

Use this method when you want to reproduce normal testing-track delivery rather than link-based Internal App Sharing.

1. Add the Google account to the Internal Testing tester list and have it join through the opt-in link.
2. Publish a lower-`versionCode` build to Internal Testing and wait until it is available.
3. Install that base build from its Google Play testing listing.
4. Publish a compatible higher-`versionCode` build to the same accessible track.
5. Prevent automatic updating, wait for release propagation, then launch the installed base and call `getUpdateAvailability()`.
6. Test the flexible or immediate flow normally.

Internal Testing can become available within minutes, but eligibility and Play Store caches can still introduce delay. Confirm that the tester account, country/device availability, package name, signing setup, and active track all match.

## Intentionally incompatible signature

This is a negative test for exercising prompts and callbacks when you do not intend to complete installation.

1. Make sure the test account has acquired the app through Google Play at least once.
2. Install a locally built APK with the same application ID and a lower `versionCode`, but signed with a key that is incompatible with the update served by Google Play.
3. Check for the update and exercise either update flow.
4. Expect replacement of the installed app to fail when Android verifies the mismatched certificates.

> [!WARNING]
> A signature-mismatch setup is not a valid end-to-end success test. It can be useful for repeatedly traversing the Google Play UI and callback flow, but it cannot verify installation, restart, or data migration. Availability can also vary with Google Play state; use Internal App Sharing or Internal Testing for reliable full-flow testing.

## Immediate update

Start from any eligible base/update pair above, confirm `UPDATE_AVAILABLE`, and call `updateImmediate()` instead of `updateFlexible()`.

Google Play presents a full-screen foreground flow. After acceptance, the user cannot continue interacting with the app while the update is downloaded and installed; Google Play restarts the updated app when installation succeeds. There is no plugin completion `AlertDialog` in the immediate flow.

If the user cancels, handle `RESULT_CANCELED` and decide when to offer the update again. If an immediate flow is already underway, `getUpdateAvailability()` may report `DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS`; resume it with `updateImmediate()`.
