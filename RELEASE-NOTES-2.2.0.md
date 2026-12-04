# SmartZT 2.2.0

SmartZT 2.2.0 brings CarPlay to iPhone, improves Android's motorcycle widgets and adds another way to connect to the DVR over Wi-Fi.

## iPhone and iPad: CarPlay

- **CarPlay on the dashboard:** use the Screen tab to project CarPlay to the motorcycle's TFT. CarPlay requires iOS 16 or later and the bike's saved Wi-Fi credentials.
- **CarPlay on phone:** open a touch-enabled view of the same CarPlay session on your iPhone. The close button ends the session.
- **Background operation:** this version changes how CarPlay handles individual stream closures and the transition between apps. Background operation is still being verified on devices; if a connection drops, share the CarPlay log from the Screen tab.
- Thank you to **crevi666** for testing CarPlay during its development.

## Android

- **Vehicle widgets:** lock and unlock the bike, or open the seat and fuel cap, directly from your home screen without first opening SmartZT. Widgets have updated designs and show feedback while commands run. If a required permission or connection detail is missing, SmartZT opens to help complete the action.
- **DVR connection:** choose Wi-Fi Direct or classic Wi-Fi in the mirroring connection settings when your bike supports it. Classic Wi-Fi can also be used to connect to the DVR for videos and photos. Wi-Fi Direct remains available for bikes whose QR code only supports it.
- **More reliable Wi-Fi Direct:** connection attempts now prefer the address in the bike's QR code and retry before falling back to discovery. A shareable connection log helps diagnose problems.
- **Android Auto:** use Android Auto on the TFT for compatible navigation and music apps, with a touch-enabled view on the phone. The Android Auto developer head unit server must be started in Android Auto settings.

## Both platforms

- Improved motorcycle catalog loading, including the `/1x` family, and avoided keeping incomplete catalog results.
- Improved compatibility with a vehicle identifier format encountered during Bluetooth pairing.
- Configuration export and import preserves the Android DVR connection preference.

## Install

- **Android:** download the APK attached to the release and install it over the current version. Your garage, settings and fuel log are kept.
- **iPhone and iPad:** download the IPA and follow the [sideloading instructions](https://github.com/drkbcn/SmartZT#installing-on-iphone-or-ipad-sideloading).
