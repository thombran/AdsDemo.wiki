# Welcome to the AdsDemo wiki!
This wiki will cover what you need to know to get started with the Google Developers Mobile Ads SDK for Android!

## Overview
For this project, we focused on learning more about the Google Mobile Ads SDK (Android), which can be used to implement ads into one's mobile application, as well as enable monetization and keep track of usage statistics (among many other features). During this tutorial, instead of implementing an application with specific purpose, you will be creating an app with multiple activities which utilize the three main AdMob ad types:

* Banners
* Interstitial 
* Rewarded

Although there are more ad types such as Native and others which are currently being tested, they are beyond the scope of this tutorial. The goal of this tutorial is to make the reader more familiar with Mobile Ads SDK concepts and get the reader up-and-running with basic ads in their app(s). Additionally, this tutorial will cover the basics of creating an AdMob account as well as managing AdMob app IDs, which will be necessary for a production application. Below you can find screenshots which show the types of ads we will be implementing in this tutorial, as well as the general look of the demo app.

![Interstitial Main](https://i.imgur.com/p2h31Uq.jpg)  ![Reward Main](https://i.imgur.com/G7axAH2.jpg)

![Banner Ad](https://i.imgur.com/0VZ1xJV.jpg)) ![Interstitial Ad](https://i.imgur.com/KM2nMVP.jpg))

## Getting Started

### Android Studio Specifications
* Android Studio 4.1.3
* Build #AI-201.8743.12.41.7199119, built on March 10, 2021
* Runtime version: 1.8.0_242-release-1644-b01 amd64
* VM: OpenJDK 64-Bit Server VM by JetBrains s.r.o
* Windows 10 10.0
* GC: ParNew, ConcurrentMarkSweep
* Non-Bundled Plugins: org.jetbrains.kotlin

[Android Studio Download](https://developer.android.com/studio)

[Mobile Ads SDK Documentation](https://developers.google.com/admob/android/quick-start)

### Mobile Ads SDK Prerequisites
* Android Studio 3.2 or higher (link above)
* Minimum SDK version 16 or higher in application
* Compiled SDK version 28 or higher in application
* Google [AdMob](https://support.google.com/admob/answer/7356219?visit_id=637543754158179286-933324737&rd=1) account 

[How to setup an app in AdMob](https://support.google.com/admob/answer/9989980?visit_id=637543754158179286-933324737&rd=1)

Use of the Mobile Ads SDK and creation of an AdMob account will be shown in this tutorial, however it is still important to have the documentation at your disposal if needed. 

After installing Android Studio, go ahead and create a new project. Select an empty activity from the list of available activities. Next, name your new demo app whatever you like, make sure the language is set to Kotlin, and finally the Minimum SDK **must be set to at least API 16 (Jelly Bean).** Since you will now be opened on the screen containing your main activity, add this single line of code to your activity's onCreate method and import the following module at the top of your file: 

```kt
import com.google.android.gms.ads.MobileAds; // Place this import statement at the top

MobileAds.initialize(this) {} // Place this code snippet in the onCreate method in your main activity
```

Although the Mobile Ads SDK site details which dependencies are necessary to implement ads, the full dependency list for this demo app can be found below, as well as which specific lines are **necessary** to run the mobile ads. These will be placed in your app's build.gradle

```kt
dependencies {

    implementation "org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version"
    implementation 'androidx.core:core-ktx:1.3.2'
    implementation 'androidx.appcompat:appcompat:1.2.0'
    implementation 'com.google.android.material:material:1.3.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.0.4'
    implementation 'androidx.navigation:navigation-fragment-ktx:2.3.5'
    implementation 'androidx.navigation:navigation-ui-ktx:2.3.5'
    implementation 'com.google.android.gms:play-services-ads:20.0.0'
    implementation 'com.android.support:multidex:1.0.3'
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.2'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.3.0'

}
```
This line is specifically what you will need in your dependencies `implementation 'com.google.android.gms:play-services-ads:20.0.0'`

Also make sure in your Android Manifest file to add a meta-data block which will look like this

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-3940256099942544~3347511713"/>
```

The value given under `android:value` is just a sample ID given by Google, so you will want to replace this with your own AdMob app ID, which will be detailed later in this tutorial. 

## Step-by-step Guide

## Further Discussion & Conclusion