# cordova-plugin-in-app-updates wiki

`cordova-plugin-in-app-updates` lets a Cordova Android application check for and start flexible or immediate updates delivered by Google Play.

This wiki complements the project README with practical guidance for the demo app, Google Play testing workflows, JavaScript integration, and troubleshooting. The [README](https://github.com/andreszs/cordova-plugin-in-app-updates#readme) remains the authoritative reference for installation, supported versions, and the complete API.

> [!NOTE]
> This documentation is based on the [original demo article](https://www.andreszsogon.com/cordova-in-app-update-plugin-demo-app/), reorganized and updated for plugin version **2.3.0**. Where the article and the current implementation differ, the 2.3.0 README and source code take precedence.

## General requirements

- Apache Cordova 10 or later and `cordova-android` 11 or later for plugin 2.3.0.
- An Android device or emulator that includes Google Play Store and Google Play Services.
- A Google account signed in to the Play Store and entitled to the app.
- An app installed through Google Play or an Internal App Sharing link.
- A compatible update: the same application ID and signing identity, with a higher version code.

Version 2.3.0 uses a native `android.app.AlertDialog` to complete flexible updates. The plugin does not declare explicit Material Components or AppCompat dependencies.

## Wiki contents

- [Demo App](Demo-App) — reproduce the verified 1.4.1 → 1.4.2 flexible-update sequence and view the current screenshots.
- [Testing In-App Updates](Testing-In-App-Updates) — test with Internal App Sharing, Internal Testing, an intentionally incompatible signature, or an immediate update.
- [JavaScript Usage](JavaScript-Usage) — focused examples for the four public methods.
- [Troubleshooting](Troubleshooting) — diagnose update availability, distribution, signing, caching, and pending downloads.

## Project links

- [Main repository](https://github.com/andreszs/cordova-plugin-in-app-updates)
- [README and API reference](https://github.com/andreszs/cordova-plugin-in-app-updates#readme)
- [npm package](https://www.npmjs.com/package/cordova-plugin-in-app-updates)
- [Demo app on Google Play](https://play.google.com/store/apps/details?id=com.andreszs.inappupdate.demo)
- [Demo source code](https://github.com/andreszs/cordova-plugin-demos/tree/main/com.andreszs.inappupdate.demo)
- [Original article](https://www.andreszsogon.com/cordova-in-app-update-plugin-demo-app/)
