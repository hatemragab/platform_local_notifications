# Notification demo

Requires Flutter 3.50 or newer and Dart 3.14 through Dart 3.x. The UI uses
`material_ui`, and widget tests also verify a `cupertino_ui` consumer.
The example uses the local `platform_local_notifications` package. Keep the
workspace layout with `v_platform` beside it so the development override resolves.

Demonstrates initialization, permission requests, standard/custom/chat
notifications, cancellation, launch details, and action stream events.
Android chat actions fall back to standard notifications on other platforms.

```sh
flutter pub get
flutter test
flutter run -d web-server --web-hostname 127.0.0.1 --web-port 8765
```

The Android runner uses compile SDK 37, AGP 9.1.1, built-in Kotlin, and Java 17.
The Apple runners use Swift Package Manager and UIScene.

Press **Request Permissions** before showing notifications. On web, use a
supported desktop browser over HTTPS or localhost; page notifications do
not work on mobile browsers requiring service workers. Windows and Linux
have no runtime permission prompt. Native delivery must be checked manually
on each target OS; widget tests and builds do not establish delivery proof.

The demo owns its stream subscription. Its screen does not dispose the
application-wide notification singleton. See the [package README](../README.md)
for setup, lifecycle, platform limitations, and API examples.

For a real web notification click check, allow the localhost origin in Chrome
and allow both Chrome notification entries in macOS System Settings. Show a
notification, note its payload in **Last Action**, click the actual OS
notification, and verify **Notification clicked** contains that same payload.
A passing API call alone does not prove OS notification delivery. Focus and
screen-sharing notification settings may suppress banners.
