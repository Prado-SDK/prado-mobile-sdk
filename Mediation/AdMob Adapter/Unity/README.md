# Prado AdMob Adapter Unity Package

On iOS the Prado Admob Adapter needs Google Mobile Ads Unity Plugin 11.7.0 or later, see [iOS: Swift Package Manager](#ios-swift-package-manager).<BR>
Check out the [AdMob Unity Plugin Documentation](https://developers.google.com/admob/unity/start) for app level integration.

## Integration Steps:

Download and import [PradoAdmobAdapter.unitypackage](/Mediation/AdMob%20Adapter/Unity/PradoAdmobAdapter.unitypackage) into your project's Asset Folder.

## iOS: Swift Package Manager

On iOS the Prado SDK and the Prado Admob Adapter are Swift packages, so the Google Mobile Ads SDK has to come as one too:
- Google Mobile Ads Unity Plugin 11.7.0 or later, which declares the Google Mobile Ads SDK as a Swift package.
- External Dependency Manager for Unity (EDM4U) 1.2.189 or later, with its Swift Package Manager setting on (the default). See [Getting Started](/Direct/Unity#getting-started) of the Prado Unity Plugin.

With an older Google Mobile Ads Unity Plugin, which declares the Google Mobile Ads SDK as a CocoaPod, update it. If you can't, turn EDM4U's Swift Package Manager setting off and stay on the last Prado packages on CocoaPods: the [Prado Unity Plugin 11.0.0](https://github.com/Prado-SDK/prado-mobile-sdk/blob/ad802cea3b8077d3c7ec92fb98a4af37db8fecb4/Direct/Unity/PradoUnityPlugin.unitypackage) and the [Prado Admob Adapter 3.0.0](https://github.com/Prado-SDK/prado-mobile-sdk/blob/ad802cea3b8077d3c7ec92fb98a4af37db8fecb4/Mediation/AdMob%20Adapter/Unity/PradoAdmobAdapter.unitypackage).

## iOS integration

#### Setting up custom events
Follow instructions on how to [Set Up Custom Events](https://developers.google.com/admob/ios/custom-events/setup#create) on the AdMob dashboard and set up Prado's adapter class:
* Set the following full path in the `Class Name` field: </br>
`PradoAdmobAdapter`
* Set the following json string in the `Parameter (optional)` field: </br>
`{"AppID":"publisherId", "Token":"publisherToken"}` <B>*</B>

<B>*</B> Replace `publisherId` and `publisherToken` with the credentials received during [Prado's Publisher onboarding](http://accounts.prado.co/publishers/register?utm_source=prado_github) process.

#### Setting up the SKAdNetwork ID

Please make sure to include the Prado ad network ID in your app property list file (Info.plist):

```java
v79kvwwj4g.skadnetwork	
```
For more information, see [Configuring a Source App for SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app).

## Android integration

#### Setting up custom events
Follow instructions on how to [Set Up Custom Events](https://developers.google.com/admob/android/custom-events/setup#create) on the AdMob dashboard and set up Prado's adapter class:
- Set the following full path in the `Class Name` field: </br>
`co.prado.mediation.admob.adapters.PradoAdMobAdapter`

- Set the following json string in the `Parameter (optional)` field: </br>
`{"AppID":"publisherId", "Token":"publisherToken"}`

- Replace `publisherId` and `publisherToken` with the credentials received during [Prado's Publisher onboarding](http://accounts.prado.co/publishers/register?utm_source=prado_github) process.

