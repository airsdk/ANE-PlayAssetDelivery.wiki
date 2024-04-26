
There are two main ways to add the extension to your application, using [`apm`]() or manually downloading the extensions and editing your application descriptor. 


## Using APM

> If you haven't installed `apm` you can follow the installation guide on [airsdk.dev](https://airsdk.dev/docs/basics/install-apm)

To install the extension using `apm` simply run the following command in your project directory:

```
apm install com.harman.PlayAssetDelivery
```

This will download and install the extension and required dependencies into the `ane` directory:

```
ane
|_ com.distriqt.playservices.Base.ane 
|_ com.google.android.play.ane 
|_ com.harman.PlayAssetDelivery.ane 
|_ com.jetbrains.kotlin.ane
```

You will then need to add this `ane` directory to your project build. 

Then run the following command to update your application descriptor with the required extensions and manifest additions:

```
apm generate app-descriptor src/MyApp-app.xml
```

You should now be able to use the extension in your application.


## Manual


### Download Extensions

Download the `com.harman.PlayAssetDelivery` extension:

- [`com.harman.PlayAssetDelivery`](https://github.com/airsdk/ANE-PlayAssetDelivery/raw/main/build/com.harman.PlayAssetDelivery.ane)

Additionally you will need to download the following extensions and add them to your build:

- [`com.distriqt.playservices.Base`](https://github.com/distriqt/ANE-GooglePlayServices/raw/master/lib/com.distriqt.playservices.Base.ane)
- [`com.google.android.play`](https://github.com/distriqt/ANE-GooglePlayServices/raw/master/lib/com.google.android.play.ane)
- [`com.jetbrains.kotlin`](https://github.com/distriqt/ANE-AndroidSupport/raw/master/lib/com.jetbrains.kotlin.ane)



### Application Descriptor

Add the following list to your `extensions` node:

```xml
<extensions>
    <extensionID>com.distriqt.playservices.Base</extensionID>
    <extensionID>com.google.android.play</extensionID>
    <extensionID>com.harman.PlayAssetDelivery</extensionID>
    <extensionID>com.jetbrains.kotlin</extensionID>
</extensions>
```

To manually enable the use of Play Asset Delivery, some elements need to be added to your application descriptor `manifestAdditions` section:

```xml
  <uses-sdk android:minSdkVersion="21" android:targetSdkVersion="33"/>
  <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
  <uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC"/>
  <uses-permission android:name="android.permission.INTERNET"/>
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
  <uses-permission android:name="android.permission.WAKE_LOCK"/>
  <uses-permission android:name="com.google.android.finsky.permission.BIND_GET_INSTALL_REFERRER_SERVICE"/>
  <uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
  <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE"/>
  <application>
    <activity android:name="com.google.android.play.core.common.PlayCoreDialogWrapperActivity" android:exported="false" android:stateNotNeeded="true" android:theme="@style/Theme.PlayCore.Transparent"/>
    <service android:name="com.google.android.play.core.assetpacks.AssetPackExtractionService" android:enabled="false" android:exported="true">
      <meta-data android:name="com.google.android.play.core.assetpacks.versionCode" android:value="20201"/>
    </service>
    <service android:name="com.google.android.play.core.assetpacks.ExtractionForegroundService" android:enabled="false" android:exported="false" android:foregroundServiceType="dataSync"/>
    
    <receiver android:name="com.google.android.gms.measurement.AppMeasurementReceiver" android:enabled="true" android:exported="false"/>
    <service android:name="com.google.android.gms.measurement.AppMeasurementService" android:enabled="true" android:exported="false"/>
    <service android:name="com.google.android.gms.measurement.AppMeasurementJobService" android:enabled="true" android:exported="false" android:permission="android.permission.BIND_JOB_SERVICE"/>
    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version"/>
    <activity android:name="com.google.android.gms.common.api.GoogleApiActivity" android:exported="false" android:theme="@android:style/Theme.Translucent.NoTitleBar"/>
    <service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">
      <meta-data android:name="com.google.firebase.components:com.google.firebase.analytics.connector.internal.AnalyticsConnectorRegistrar" android:value="com.google.firebase.components.ComponentRegistrar"/>
    </service>
  </application>
```
