# Troubleshooting

Start with the [Google Play prerequisites](Testing-In-App-Updates#what-google-play-requires). Most apparent plugin failures are eligibility or distribution-state problems upstream of the JavaScript API.

## `UPDATE_NOT_AVAILABLE`

Check the Google account, distribution channel, package name, signing identity, and version codes together. Also confirm that the higher build is accessible to this account and device.

For Internal App Sharing, install the lower build from its sharing link, then open the higher build's link without installing it manually. For a testing track, verify that the account opted in and that the higher release is active on a track the account can access.

## App was not installed through Google Play

A generic sideload does not establish the Google Play ownership and delivery state required by in-app updates. Install the base build from its Google Play listing, testing track, or Internal App Sharing URL.

Installing from Google Play once and later sideloading a build is useful only in specialized negative tests; it is not the recommended full-flow setup.

## Different signing identity

Android will not replace an installed package with one signed by an incompatible certificate. Use builds signed compatibly by Google Play, or upload both base and update artifacts through Internal App Sharing so they receive the same Internal App Sharing signature.

An intentionally mismatched signature can exercise parts of the prompt and callback flow, but final installation must fail. Do not use that result as proof that updates work end to end.

## Incorrect `versionCode`

Google Play only offers an update whose `versionCode` is greater than the installed build's code. The visible version name does not control eligibility.

Inspect the actual packaged artifacts—not only a source configuration—and confirm:

```text
installed versionCode < offered update versionCode
```

## Google Play cache or propagation delay

New uploads and testing releases are not always visible immediately. Reopen the higher-version sharing or opt-in link, confirm the active account, restart the Play Store and app, and retry after allowing time for propagation.

Clearing the Play Store cache may help with stale local state, but avoid presenting a fixed delay as guaranteed: propagation time varies, and cache clearing cannot repair a package, signature, track, or entitlement mismatch.

## Automatic updates installed the target build

If automatic updates replace the base build, there is no longer a higher version to detect. Disable automatic updates for the test app before installing the lower build, or prepare a fresh pair of version codes.

Confirm the installed `versionCode` immediately before the test rather than relying on when the build was installed.

## Play Store or Play Services is absent

Use a physical device with Google Play certification or an emulator system image explicitly labeled with Google Play. An AOSP-only emulator does not include the required delivery services.

Make sure Play Store and Google Play Services are present, enabled, updated, and able to use the network. If the plugin cannot bind to the Play service, the error callback can include a service-binding failure instead of an availability status.

## Flexible update is downloaded but still pending

A flexible download is not installed until `appUpdateManager.completeUpdate()` is called. Plugin 2.3.0 shows a non-cancelable native `AlertDialog` when it observes `DOWNLOADED`; pressing its configured button completes the update.

Check for update state at appropriate app entry points. If a flow is in progress, call `updateFlexible()` again: the plugin detects an already downloaded update and shows the completion dialog again. Complete pending downloads so they do not continue consuming device storage.

If your app resumes while the same flexible flow is active, the plugin also checks for a downloaded update and can restore the dialog.

## Flexible versus immediate updates

| Flexible | Immediate |
| --- | --- |
| Downloads in the background while the app remains usable. | Uses a foreground, full-screen Google Play flow. |
| Reports repeated state callbacks such as `DOWNLOADING` and `DOWNLOADED`. | Blocks normal app interaction during download and installation. |
| Requires the completion dialog button to call `completeUpdate()`. | Google Play installs and restarts the app as part of the flow. |
| Can remain downloaded and pending until the user confirms restart. | Should be resumed if it remains `DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS`. |

Choose flexible updates for normal, non-urgent releases and immediate updates when the app should not continue on the installed version. Always handle cancellation and failure rather than assuming the prompt will be accepted.
