# Changelog

## 11.0.0 - Nov 29, 2026

* Update to Prado Android SDK 11.0.0 and Prado iOS SDK 11.0.0. The External Dependency Manager pins are now `[11.0.0,12.0.0)` (Android) and, on iOS, the Swift package `prado-sdk-swift-package` from 11.0.0 up to the next major, no longer a pod. iOS needs External Dependency Manager 1.2.187 or later with its Swift Package Manager setting on
* Requires iOS 14.0 or higher (PradoSDK 10.1.3 needed 12.0). Unity 6 targets iOS 15.0 by default; older Unity projects may need to raise Target minimum iOS Version
* Add `Prado.getPlayerVersion()` and `Prado.getPluginVersion()`
* The plugin no longer needs `com.unity.ugui`
* The 3.0.0 mediation adapters require plugin 11.x
* The last packages on CocoaPods, for projects that keep External Dependency Manager's Swift Package Manager setting off: [Prado Unity Plugin 11.0.0](https://github.com/Prado-SDK/prado-mobile-sdk/blob/ad802cea3b8077d3c7ec92fb98a4af37db8fecb4/Direct/Unity/PradoUnityPlugin.unitypackage), [Prado Admob Adapter 3.0.0](https://github.com/Prado-SDK/prado-mobile-sdk/blob/ad802cea3b8077d3c7ec92fb98a4af37db8fecb4/Mediation/AdMob%20Adapter/Unity/PradoAdmobAdapter.unitypackage), [Prado Applovin Max Adapter 3.0.0](https://github.com/Prado-SDK/prado-mobile-sdk/blob/ad802cea3b8077d3c7ec92fb98a4af37db8fecb4/Mediation/AppLovin%20Max%20Adapter/Unity/PradoApplovinAdapter.unitypackage), [Prado ironSource Adapter 3.0.0](https://github.com/Prado-SDK/prado-mobile-sdk/blob/ad802cea3b8077d3c7ec92fb98a4af37db8fecb4/Mediation/IronSource%20LevelPlay%20Adapter/Unity/PradoIronSourceAdapter.unitypackage). Later versions are Swift packages only

## 10.0.1 - Nov 30, 2025

* Keep plugin GameObject across scenes
  
## 10.0.0 - Jan 6, 2025

* Prado plugin initial release

