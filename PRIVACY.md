# Privacy policy: Companion for NetBox

Last updated: 1 January 2027

Companion for NetBox is an unofficial app by Peter Baumert. It is not
affiliated with or endorsed by NetBox Labs.

**The developer does not collect any data through this app.** There is no
developer server, no account with the developer, no advertising and no
analytics.

## What the app stores on your device

- The NetBox servers you add: address, label, API token and, if you accepted
  one, the server certificate's fingerprint.
- Small app settings, such as pinned shortcuts and recently viewed objects.
- If you turn on offline access for a server: copies of up to 50 objects you
  viewed, for at most 30 days.

This is kept in the system's secure storage (iOS Keychain, Android Keystore).
You can delete offline copies in the server's settings, and deleting a server
in the app deletes its token and offline copies. On iOS, Keychain entries can
remain after the app is uninstalled, so delete your servers in the app first.

## What the app sends, and where

The app talks to the NetBox servers you add. It sends them your API token,
your requests and searches, and anything you choose to save: cables you
document and photos you attach. What happens to data on a NetBox server is up
to whoever runs that server.

If an image attached in NetBox is hosted elsewhere, the app loads it from
that address without sending your API token.

## Camera and photos

The camera is used to scan QR codes and to take photos you attach to NetBox
records. QR codes are read on the device. The app only gets the photos you
pick, and uploads them only to your NetBox server.

On Android, QR codes are read with Google's ML Kit. Scanning runs on the
device, but ML Kit sends Google technical data for diagnostics and usage
analytics, such as device model, Android version, app version, a
per-installation identifier and performance figures; see
[Google's ML Kit disclosure](https://developers.google.com/ml-kit/android-data-disclosure).
On iOS, Apple's built-in Vision framework is used.

## App stores and test versions

If you get the app through the App Store or TestFlight, Apple may share crash
reports, usage statistics and feedback with the developer, depending on your
device settings. Apple's privacy policy applies to that.

## Links

The privacy policy, help and bug report links open GitHub in your browser.
Bug reports there are public, so please leave out tokens and internal data.

## Questions and changes

Ask questions at
<https://github.com/peterbaumert/netbox-companion-app/issues>. Changes to
this policy are published on this page.
