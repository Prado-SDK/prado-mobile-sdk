# Unity ironSource Adapter

On iOS the Prado ironSource Adapter needs LevelPlay Unity Plugin 9.7.0 or later, see [iOS: Swift Package Manager](#ios-swift-package-manager).<BR>

Check out the [ironSource Integration Documentation](https://developers.is.com/ironsource-mobile/unity/unity-plugin/) for app level integration.

## Integration Steps:

Download and import [PradoIronSourceAdapter.unitypackage](/Mediation/IronSource%20LevelPlay%20Adapter/Unity/PradoIronSourceAdapter.unitypackage) into your Project's Asset Folder.
	
## iOS: Swift Package Manager

On iOS the Prado SDK and the Prado ironSource Adapter are Swift packages, so the LevelPlay SDK has to come as one too:
- LevelPlay Unity Plugin 9.7.0 or later, which declares the LevelPlay SDK as a Swift package.
- External Dependency Manager for Unity (EDM4U) 1.2.189 or later, with its Swift Package Manager setting on (the default). See [Getting Started](/Direct/Unity#getting-started) of the Prado Unity Plugin.

With an older LevelPlay Unity Plugin, which declares the LevelPlay SDK as a CocoaPod, update it. If you can't, turn EDM4U's Swift Package Manager setting off and stay on the last Prado packages on CocoaPods: the [Prado Unity Plugin 11.0.0](https://github.com/Prado-SDK/prado-mobile-sdk/blob/ad802cea3b8077d3c7ec92fb98a4af37db8fecb4/Direct/Unity/PradoUnityPlugin.unitypackage) and the [Prado ironSource Adapter 3.0.0](https://github.com/Prado-SDK/prado-mobile-sdk/blob/ad802cea3b8077d3c7ec92fb98a4af37db8fecb4/Mediation/IronSource%20LevelPlay%20Adapter/Unity/PradoIronSourceAdapter.unitypackage).

## iOS integration

Please make sure to include the Prado ad network ID in your app property list file (Info.plist):

```java
v79kvwwj4g.skadnetwork	
```
For more information, see [Configuring a Source App for SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app).
