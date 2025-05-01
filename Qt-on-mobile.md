## Dependencies
- Qt6
- status-go
- custom builds scripts (to be merged upstream into a unified build system)

## What works
- everything except below :)

## What doesn't work
- native notifications -> needs native code, potentially could be a common module 
- keycard support (needs pcsc lib/daemon) -> use NFC (QtNfc module https://doc.qt.io/qt-6/qtnfc-index.html) -> potentially could be a common module 
- camera on iOS (for scanning QR codes) -> missing some permissions?
- file permissions missing
- dApps (missing webengine on mobile) -> code changes needed to port to (native) webview 
- biometrics ??? (check) -> could be a common module, needs native code

## TODO
- needs a new design (responsive that adapts to desktop/tablet/phone)
- tweak input fields' ImHints (for virtual keyboard; https://doc.qt.io/qt-6/qml-qtquick-textinput.html#inputMethodHints-prop)
- provide a customized config set (light protocol, community creation, fullscreen vs. windowed, etc)
- clarify/figure out the common build system

## CI
- generic Qt6 pipelines
- specific android/iOS pipelines
  - build (cross-compile)
  - package
  - sign