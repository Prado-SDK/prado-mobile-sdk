# Changelog

## 11.0.0 - Nov 29, 2026

* Update to Prado Android SDK 11.0.0 and Prado iOS SDK 11.0.0. The External Dependency Manager pins are now `[11.0.0,12.0.0)` (Android) and, on iOS, the Swift package `prado-sdk-swift-package` from 11.0.0 up to the next major, no longer a pod. iOS needs External Dependency Manager 1.2.187 or later with its Swift Package Manager setting on
* Requires iOS 14.0 or higher (PradoSDK 10.1.3 needed 12.0). Unity 6 targets iOS 15.0 by default; older Unity projects may need to raise Target minimum iOS Version
* Add `Prado.getPlayerVersion()` and `Prado.getPluginVersion()`
* The plugin no longer needs `com.unity.ugui`
* The 3.0.0 mediation adapters require plugin 11.x
* The iOS SDK is distributed through Swift Package Manager

## 10.0.1 - Nov 30, 2025

* Keep plugin GameObject across scenes
  
## 10.0.0 - Jan 6, 2025

* Prado plugin initial release

