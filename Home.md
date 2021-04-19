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

### AdMob Account Creation

Before getting started with our Mobile Ads SDK demo (or personal project), you will want to go to [the AdMob website and create an account.](https://apps.admob.com/signup?utm_medium=et&utm_source=internal&utm_campaign=2019-admob-gbl-helpcentre-sign-up-for-admob) The website will prompt you to sign-in with a Google account, and fill in basic details such as time zone and billing currency. 

![Login page](https://i.imgur.com/tjsNn13.jpg)

Continue past the tips screen and you will be greeted by the homepage featuring a rocket ship. If you go ahead and click the "Get Started" button, the website will lead you to the page where we will add our application details.

![AdMob Landing Page](https://i.imgur.com/cSEYXO1.jpg)

For our purposes, we will be selecting Android as our platform, but do note the same services are offered for iOS, albeit with slight differences in some areas. Next, we will also need to specify if our app has been published on the app store yet, and then hit "Continue".

![New application landing page](https://i.imgur.com/lAcP1Bj.jpg)
This next screen requires you to input your app name, which is required (and will be automatically filled if you selected that your app has already been published in the previous step). Google also offers a powerful suite of user metrics tools, which you can either opt in or out of here.

![User metrics page](https://i.imgur.com/aKhEK1K.jpg)

After you finish here, you will be met with the overview screen for your new application, from which you can view metrics, add ad units, or access a whole host of other settings. Later when you want to publish your app, you will need to add your real AdMob app ID to your Android Manifest in order to show real ads and monetize your application. Click on the "Apps" option in the left sidebar, and from that menu select "View all apps". On the next screen you will be able to see a list of all the apps connected to your AdMob account, as well as their respective app IDs. This is the ID you will need to paste into your Android Manifest file.

![AdMob Home Screen](https://i.imgur.com/D28uQji.jpg) ![View all apps image](https://i.imgur.com/8M8EkOB.jpg)
![App ID Location](https://i.imgur.com/6IfLemK.jpg)

We will refer back to your Google AdMob account later in this tutorial once we have completed coding the demo application, as ad unit IDs will be needed for actual ads to be displayed. 

_\*Special note here that it is important you do not use your actual unit IDs until your app is published to the app store, otherwise your account may be suspended!\*_


## Further Discussion & Conclusion