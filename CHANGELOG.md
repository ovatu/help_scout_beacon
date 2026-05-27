# Changelog

## [0.0.6]

- Add `signature` to `HSBeaconUser` to enable Help Scout Secure Mode.
  On iOS the signature is set on `HSBeaconUser`; on Android `Beacon.login(email, signature)` is
  called after `Beacon.identify(...)` when a signature is supplied. This allows previous
  conversations to be retrieved when a user reopens the Beacon.

## [0.0.5]

- Updating to the latest package
- Adding required pro-guard rules

## [0.0.4]

- Retracted version

## [0.0.3]

- Fixing Crashes in Android Plugin
- Updating Examples to Flutter 3.24.3

## [0.0.2]

- First successful use in a production app. Removing `-dev`.

## [0.0.1-dev.2]

- Adding Settings overrides
- Adding FocusMode


## [0.0.1-dev.1]

- Initial pre-release.
