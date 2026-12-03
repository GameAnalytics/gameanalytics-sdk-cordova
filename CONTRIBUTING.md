# Contributing

This repository is the GameAnalytics plugin for Apache Cordova, published to npm as `cordova-plugin-gameanalytics`. Only the `gameanalytics/` folder ships. The repository root is a Cordova sample app that installs the plugin from that folder, and `test/` holds the tests.

## Where development happens

Development happens in this repository. Open a pull request against `main`. The SDK team reviews it, CI runs the tests, and an accepted change ships in the next npm release. A rejected pull request gets the reason.

## Reporting a bug

Open an issue with the bug report form. It asks for:

- the plugin version
- the platforms and OS versions
- the Cordova, cordova-android and cordova-ios versions
- what happened, the steps to reproduce it, and what you expected instead
- the log with info logging turned on and the game keys removed

## Proposing a change

The sections below this one are the developer guide: setup, the sample, the files to update and the version locations. Read them first. In short:

- A function is one action string in three places: the `exec(..., 'name', ...)` call in `gameanalytics/www/GameAnalytics.js`, an `action.equals("name")` branch in `gameanalytics/src/android/GameAnalyticsCordova.java`, and a `name:` method declared in `gameanalytics/src/ios/GameAnalyticsCordova.h` and implemented in `GameAnalyticsCordova.m`.
- The 30 public functions are listed in `test/data/surface.json`, and the enums in `test/data/enums.expected.json`. Update those first when the surface or an enum changes, since the tests take their expected values from them.
- The core SDKs are pinned in `gameanalytics/src/android/build.gradle` (Android) and `gameanalytics/plugin.xml` (iOS).
- `npm test` runs the JavaScript tests and the static checks. `npm run test:android` and `npm run test:ios` run the bridge tests. `.github/workflows/test.yml` runs all of it on every pull request, and a pull request has to pass it.

### Rules

A pull request that breaks one of these is sent back, whatever else it does well.

- A public function exists in every layer, on every platform. Where a platform can never support it, it is a documented no-op, never missing.
- Add only functions and options that exist in the [GameAnalytics API](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/open-source-sdks/cpp) and in both the Android and the iOS core SDK. Keep the arguments' meaning and order. Each key, or combination of keys, in an options object maps to exactly one native call.
- Enums match the core SDKs member for member, with the same values, in every layer.
- When you move one platform to a newer core SDK, check the other platform for a newer release too. Look releases up, never work from memory.
- Bump the version in every location listed under Versions below, and search for the old string.
- Configuration functions take effect when called before `initialize`.
- Every function calls `onComplete` exactly once, on both platforms, on every path. Bad input never crashes the game: a missing argument arrives as `null` on Android and `NSNull` on iOS, and both fall back to the same default.
- Tests come from the GameAnalytics API and `test/data/`, not from the implementation. Never weaken or skip a test to get a green run.
- Nothing extra ships: everything in `gameanalytics/` is published to npm, so tests, fixtures and build output stay out of it. `npm run test:static` fails on stray files there.
- No secrets. Never commit game keys or secret keys.
- Docs, sample and tests change in the same pull request as the API: `README.md`, `www/js/index.js` and `test/`.
- Write code, comments and pull request text with no internal names, internal links, people's details or credentials.
- The core SDKs are off limits, see below.

Rules specific to this repository:

- Every iOS method sends exactly one `sendPluginResult`, and every Android branch calls the callback once and returns `true`. An unknown action returns `false` on Android.
- An optional key that selects a different native call (`score`, `value`, `duration`) is chosen by whether the key is present, on both platforms alike.
- `customFields` and `setGlobalCustomEventFields` take a JSON string, never an object.
- Never run Gradle or a build inside `gameanalytics/`.
- `.gitignore` ignores everything at the root except a list. A new top-level file or folder needs its own `!/name` line.
- Check that a newer `GA-SDK-IOS` version exists on CocoaPods trunk before moving the pod in `plugin.xml`.
- When the minimum cordova-android or cordova-ios version changes, change the `<engines>` in `plugin.xml` and the Requirements in `README.md` together.

### The pull request

One change per pull request, with the code, tests, docs, sample and changelog entry on the same branch. The template asks for:

- what changed and why
- a checklist of what you verified
- the commands you ran and their results, with a link to the CI run
- anything you could not verify, and why

## The core SDKs are off limits

This plugin is a bridge over two core SDKs: the [Android SDK](https://github.com/GameAnalytics/GA-SDK-ANDROID) and the [iOS SDK](https://github.com/GameAnalytics/GA-SDK-IOS). Nothing here uses a private API of theirs.

If a change needs something a core SDK does not expose, such as a function, an enum value or a bug fix, open an issue in that core SDK's repository saying what you need, which platforms need it and why the public interface cannot do it today. Do not work around it here.

## Developing the plugin

### Prerequisites

* Node.js and Cordova: `npm i -g cordova`
* Android: Android Studio or the Android SDK, with cordova-android 11 or higher
* iOS: Xcode and [CocoaPods](https://cocoapods.org), with cordova-ios 8 or higher

### Setup

```
cordova platform add android
cordova platform add ios
cordova plugin add gameanalytics
```

After changing files in `gameanalytics/`, reinstall the plugin before testing in the app:

```
cordova plugin remove cordova-plugin-gameanalytics
cordova plugin add gameanalytics
```

`cordova-plugin-gameanalytics` is the plugin id from `gameanalytics/plugin.xml`. The folder name `gameanalytics` is only the install source.

### Running the sample

The sample in `www/js/index.js` calls every function the plugin exposes. Put your own `your_game_key` and `your_secret_key` in the `initialize` call, then run:

```
cordova run android
cordova run ios
```

Every line the sample prints starts with `GATEST:`. It goes to the console and to an on-screen log, so you can filter on it:

* Android: `adb logcat | grep GATEST:`, or use `chrome://inspect`
* iOS: Safari, Develop menu, then your device or simulator

Look for `GATEST: complete <step>` lines, which show that `onComplete` fired for each call, and `GATEST: state ...` lines, which show the values read back from the SDK. The run ends with `GATEST: finished`. The sample enables the SDK info and verbose logs, so the native log shows whether events were accepted.

### Build check

`cordova build`

### Files to update when the SDK interface changes

* `gameanalytics/src/android/GameAnalyticsCordova.java`
* `gameanalytics/src/ios/GameAnalyticsCordova.h`
* `gameanalytics/src/ios/GameAnalyticsCordova.m`
* `gameanalytics/www/GameAnalytics.js`
* `www/js/index.js`, so the sample keeps covering every function
* `README.md`

### Versions

The plugin version is set in four places. Keep them identical:

* `gameanalytics/plugin.xml` (`version` on the `<plugin>` element)
* `gameanalytics/package.json` (`version`)
* `gameanalytics/src/android/GameAnalyticsCordova.java` (`VERSION`)
* `gameanalytics/src/ios/GameAnalyticsCordova.m` (`#define VERSION`)

Native SDK versions:

* Android: `gameanalytics/src/android/build.gradle`, the `gameanalytics-android` dependency (currently 7.2.1).
* iOS: `gameanalytics/plugin.xml`, the `GA-SDK-IOS` pod (currently `~> 5.0.2`).

GA-SDK-IOS 5.0.2 is the last release published to CocoaPods trunk. Later releases are Swift Package Manager only, which is why the pod is pinned to `~> 5.0.2`.

The minimum platform versions (cordova-android 11, cordova-ios 8) are in the `<engines>` block of `gameanalytics/plugin.xml`. Add a changelog entry to `README.md` below the `<!--(CHANGELOG_TOP)-->` marker for every release.
