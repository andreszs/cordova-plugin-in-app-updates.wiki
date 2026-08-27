# JavaScript Usage

Call the plugin after Cordova's `deviceready` event. The following example keeps availability checks, flexible updates, and immediate updates as explicit actions so the application can choose its own update policy.

```javascript
/* global cordova */

document.addEventListener('deviceready', function () {
    var inAppUpdate = cordova.plugins.InAppUpdate;

    function onError(error) {
        console.error('In-app update error:', error);
    }

    function checkForUpdate() {
        inAppUpdate.getUpdateAvailability(function (status) {
            console.log('Availability:', status);

            if (status === 'UPDATE_AVAILABLE') {
                // Enable your application's "Update" actions here.
            } else if (status === 'DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS') {
                // Resume with startFlexibleUpdate() or startImmediateUpdate(),
                // matching the flow your application previously started.
            }
        }, onError);
    }

    function startFlexibleUpdate() {
        // The legacy method name is retained for compatibility. These values
        // configure the native completion AlertDialog in plugin 2.3.0.
        inAppUpdate.setSnackbarOptions(function (result) {
            console.log('Completion dialog options:', result);

            inAppUpdate.updateFlexible(function (status) {
                console.log('Flexible update:', status);

                if (status === 'DOWNLOADED') {
                    // The plugin has displayed its non-cancelable native dialog.
                    // Its configured button calls completeUpdate().
                }
            }, onError);
        }, onError,
        'An update has just been downloaded.',
        'RESTART',
        '#76FF03');
    }

    function startImmediateUpdate() {
        inAppUpdate.updateImmediate(function (status) {
            console.log('Immediate update:', status);

            if (status === 'RESULT_CANCELED') {
                // Let the user continue or decide when to prompt again.
            }
        }, onError);
    }

    // Example UI bindings. Replace these IDs with controls in your app.
    document.getElementById('check-update').addEventListener('click', checkForUpdate);
    document.getElementById('flexible-update').addEventListener('click', startFlexibleUpdate);
    document.getElementById('immediate-update').addEventListener('click', startImmediateUpdate);
}, false);
```

## Method behavior

### `getUpdateAvailability()`

Use this before presenting an update action. Its main results are `UPDATE_AVAILABLE`, `UPDATE_NOT_AVAILABLE`, `DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS`, and `UNKNOWN`.

An in-progress result means Google Play already has a developer-triggered flow underway. Resume it with the update method that matches the intended flow.

### `updateFlexible()`

The success callback can run repeatedly as the flow changes state. The most useful progression is:

- `UPDATE_PROMPT` — the Google Play consent UI was presented.
- `RESULT_OK` — the user accepted it.
- `DOWNLOADING` — the update is downloading in the background; this may repeat.
- `DOWNLOADED` — the download is ready and the native completion dialog has been shown.

Cancellation, update-flow failure, an unavailable update, or a disallowed update type is reported through the corresponding success or error callback described in the README.

### `updateImmediate()`

This uses Google Play's foreground, full-screen flow. Its callback can also run more than once. The important results include acceptance or cancellation and download state, but the update is installed directly by Google Play rather than through the plugin's flexible-completion dialog.

### `setSnackbarOptions()`

The public name `setSnackbarOptions()` is preserved solely for compatibility with existing applications. Since plugin 2.3.0, its three values configure:

1. The message of a native `android.app.AlertDialog`.
2. Its positive-button label.
3. Its positive-button text color as `#RRGGBB`.

The dialog is non-cancelable, uses neither a Material Snackbar nor an AppCompat dialog, and its configured button calls `appUpdateManager.completeUpdate()`. Calling `setSnackbarOptions()` does not display the dialog; it stores the values used after a flexible update reaches `DOWNLOADED`.

See the [README methods section](https://github.com/andreszs/cordova-plugin-in-app-updates#methods) for exact signatures, defaults, and the complete callback reference.
