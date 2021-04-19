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

### Creating Our Demo App - Banner Ads
In the first part of this tutorial/demo app, we are going to focus on _banner ads_. Banner ads allow us, as the name implies, to implement persistent ads within fragments or activities in our application. Typically you will see these kinds of ads persisting at the top or bottom of the phone screen. They can be interacted with, and will usually lead the user to the advertisers website or application page on the app store. Additionally, Google offers subtypes of banners, including smart banners, which will also be demonstrated in this tutorial.

Instead of simply displaying the banner ad all the time, we can also dynamically implement them with view elements such as buttons (or whatever creative way you can imagine!), as will be the case in this tutorial. Since we already added the `MobileAds.initialize(this)` line of code, go ahead and add a button to your activity screen. You will also want to add an "AdView" view element to your layout, which can be found in the Palette under Google -> AdView. Make sure your AdView's visibility status is set to "Invisible" when the application is started.

![Adding an ad view to activity layout](https://i.imgur.com/oUALXpL.jpg) ![Palette view](https://i.imgur.com/zQNqICt.jpg)

Believe it or not, we are basically halfway done at this point! Next we are going to want to set up the logic in our Kotlin code to actually load and display the ad when we want. Note that if you simply wanted to display banner ads all the time, you could write all of this code within the `onCreate()` method. Head back to your main activity file and add a reference to your button. Next, add a click listener and grab references to the AdView you added in the layout. You will also want to now set the ad's visibility property to `VISIBLE`. To actually load the banner ad, create an adRequest with 
`adRequest = AdRequest.Builder().build()` and then using the reference to your AdView call `AdVew.loadAd(adRequest)`. Your code should look similar to the snippet below:

```kt
 MobileAds.initialize(this) // Start up mobile ad service for this activity

        val adButton = findViewById<Button>(R.id.adButton)

        // Every time the button is pressed, a new ad should be loaded in the standard banner format
        adButton.setOnClickListener {
            val exAdView = findViewById<AdView>(R.id.exAd)
            exAdView.visibility = VISIBLE
            val adRequest = AdRequest.Builder().build()
            exAdView.loadAd(adRequest)
```

One of the final steps you need to complete is to add an AdListener object to your AdView reference. This can be done with `AdView.adListener = object : AdListener() {}`. Inside the curly braces to the AdListener object creation, you will want to override the various built-in methods such as onAdLoaded() and onAdFailedToLoad(). Although for the purposes of this tutorial you do not need to implement these methods, in a production app you will want to implement logic accordingly. Here is what our demo app code looks like, for comparison:

```kt
MobileAds.initialize(this) // Start up mobile ad service for this activity

        val adButton = findViewById<Button>(R.id.adButton)

        // Every time the button is pressed, a new ad should be loaded in the standard banner format
        adButton.setOnClickListener {
            val exAdView = findViewById<AdView>(R.id.exAd)
            exAdView.visibility = VISIBLE
            val adRequest = AdRequest.Builder().build()
            exAdView.loadAd(adRequest)

            exAdView.adListener = object : AdListener() {
                override fun onAdLoaded() {
                    Toast.makeText(it.context, "The ad loaded successfully!", Toast.LENGTH_SHORT).show()
                }

                override fun onAdFailedToLoad(adError: LoadAdError) {
                    Toast.makeText(it.context, "The ad failed to load", Toast.LENGTH_SHORT).show()
                }

                override fun onAdOpened() {
                    // Code to be executed when an ad opens an overlay that
                    // covers the screen.
                }

                override fun onAdClicked() {
                    Toast.makeText(it.context, "You selected the ad!", Toast.LENGTH_SHORT).show()
                }

                override fun onAdClosed() {
                    Toast.makeText(it.context, "You closed the ad!", Toast.LENGTH_SHORT).show()
                }
            }
        }
```

Finally, you need to add Google's placeholder ad unit ID to your AdView element within your layout XML file, as well as specify the ad size as "BANNER". Open your main activity's layout in code format instead of the design layout, and find where your AdView resides. Add these few lines of code within the AdView XML section and you will be good to go!

```xml
<com.google.android.gms.ads.AdView
    xmlns:ads="http://schemas.android.com/apk/res-auto"
    ads:adSize="BANNER"
    ads:adUnitId="ca-app-pub-3940256099942544/6300978111"/>
```

As mentioned previously, for a production app you will want to replace the adUnitId with your own from the AdMob website, however we will cover this late on in the tutorial. 

At this point your app should be able to successfully load and display a banner ad when the user clicks the button, so go ahead and try building your app!

In order to add a smart banner ad, we can simply replicate the steps from above, except when you specify the adSize within the XMl file, you will want to set the attribute as follows:

```xml
<com.google.android.gms.ads.AdView
    xmlns:ads="http://schemas.android.com/apk/res-auto"
    ads:adSize="SMART_BANNER"/>
```

If you follow the same steps as above with this slight change, your app should now also be able to display a smart banner. You will notice that the benefit of this banner type is that it will dynamically adapt to various display sizes, and thus fill the entire space dictated in your layout. The features of smart banners also plays nicely with varying device orientations, assuming your application's orientation is not static. Before moving on to the next part of this tutorial, make sure you add an "arrow" ImageView in the bottom-right corner of your layout. Then, grab a reference to this image in your code and set an onClickListener, and create an intent to a new activity within this listener. 

```kt
val adSmart = findViewById<Button>(R.id.adSmartButton)
        // When this button is pressed, a new "Smart" banner should be loaded each time
        adSmart.setOnClickListener {
            val exAdView = findViewById<AdView>(R.id.exAdSmart)
            exAdView.visibility = VISIBLE
            val adRequest = AdRequest.Builder().build()
            exAdView.loadAd(adRequest)
        }

        // Move to next ad demo screen
        val nextScreen = findViewById<ImageView>(R.id.main2interstitial)
        nextScreen.setOnClickListener {
            val intent = Intent(this, InterstitialActivity::class.java)
            startActivity(intent)
        }
```

### Creating Our Demo App - Interstitial Ads

At the end of the previous section of this tutorial, you should have created another empty activity to transition to from the main activity. This new activity is where you will implement interstitial ads, which is somewhat familiar to banner ads, except we will not need to implement additional code in our activity's XML file. 

To begin, you will want to add a static/const value correlating to the ad unit ID at the top of this new activity. As mentioned before, for a production app this ID will need to be an ID generated by your AdMob account, however for testing interstitial ads you will want to use 
`"ca-app-pub-3940256099942544/1033173712"`. Additionally, at the top of your new activity you will want to add a line of code to hold a reference to the ads you load:

```kt
class InterstitialActivity : AppCompatActivity() {
    private var interstitialAd: InterstitialAd? = null
    private final var TAG = "InterstitialActivity"
```

As before, you will also need to call `MobileAds.initialize(this) {}` in your onCreate method in order to start loading ads for this activity. 
Before we can start showing interstitial ads in our activity, you will first want to implement two functions to handle to logic for loading and displaying the ads. First, implement a function `loadAd()` which creates an adRequest object and calls load() on your interstitial ad reference you created at the beginning of this section. An example of such an implementation is as follows:

```kt
     /**
     * Helper function to load the interstitial ad, which includes nested methods to handle errors
     */
    private fun loadAd() {
        var adRequest = AdRequest.Builder().build()

        InterstitialAd.load(
                this, AD_UNIT_ID, adRequest,
                object : InterstitialAdLoadCallback() {
                    override fun onAdFailedToLoad(p0: LoadAdError) {
                        super.onAdFailedToLoad(p0)
                        interstitialAd = null
                    }

                    override fun onAdLoaded(p0: InterstitialAd) {
                        super.onAdLoaded(p0)
                        interstitialAd = p0
                    }
                }
        )
    }
```
As you can see in the code above, one of the arguments for the load method is a InterstitialAdLoadCallback, which requires you to override two additional methods. This is where you will want to assign your interstitial ad reference a null value if the ad fails to load, and otherwise assign the reference to the loaded ad. Of course, you can also implement other logic needed for your app here, as applicable. 

Next, implement a helper function to actually display your loaded interstitial ads. In this new function, you will want to do a check to see if your interstitial ad reference is null. If it is not, you can assign its `fullScreenContentCallback` property to a new FullScreenContentCallback object and override the appropriate functions, including `onAdFailedToShowFullScreenContent()`, `onAdDismissedFullScreenContent()`, and `onAdShowedFullscreenContent()`. Make sure you set your interstitial ad reference to null in that last method to avoid a loop of loading ads. Additonaally, call loadAd() when the fullscreen ad is dismissed so that another ad can be prepared for the user. An example of such an implementation can again be found as follows:

```kt
     /**
     * Function which actually displays the interstitial ad on the screen. Also includes nested
     * functions to handle various errors (implementation details were left empty purposely)
     */
    private fun showInterstitial() {
        if (interstitialAd != null) {
            interstitialAd?.fullScreenContentCallback = object : FullScreenContentCallback() {

                override fun onAdFailedToShowFullScreenContent(p0: AdError) {
                    super.onAdFailedToShowFullScreenContent(p0)
                }

                override fun onAdDismissedFullScreenContent() {
                    super.onAdDismissedFullScreenContent()
                    loadAd()
                }

                override fun onAdShowedFullScreenContent() {
                    super.onAdShowedFullScreenContent()
                    interstitialAd = null
                }
            }
            interstitialAd?.show(this)
        }
    }
```

The last thing you need to do is implement some basic functionality into your activity to utilize these new ad methods. For the sake of getting used to the concept of ads of this type, lets add a single button to our layout, which subsequently will increase the count of a text view situated above the button in the layout:

![Increment button with text view](https://i.imgur.com/p2h31Uq.jpg)

Finally, add a listener to your button, and add logic so that once the user has tapped the button 10 or 20 times, an interstitial ad will be displayed. 

```kt
        MobileAds.initialize(this) {} // Start up mobile ad service for this activity
        loadAd() // Make sure ad is loaded before the user begins interaction

        val incButton = findViewById<Button>(R.id.incButton)
        val incText = findViewById<TextView>(R.id.incrementText)
        val subtext = findViewById<TextView>(R.id.titleSubtext)
        incText.text = "0"

        // Every time the button is tapped, the count in the center of the screen is incremented
        incButton.setOnClickListener {
            var newNum = incText.text.toString().toInt()
            newNum++
            incText.text = newNum.toString()

            // If the user has tapped in increment of 10 times, then load a new interstitial ad
            if (newNum % 10 == 0) {
                showInterstitial()
                subtext.visibility = VISIBLE
            }
        }
```

As you can see in the code above, you will also want to call `loadAd()` in your `onCreate()` method in order to make sure there is an ad prepared for your first call of `showInterstitial()`. At this point your activity should be fully functioning, so take a minute to tap the button and make sure ads are loading properly. Once again, before moving on to the last part of this tutorial, make sure you add some code to create an intent and start another activity, which will host code for creating a rewarded ad. 

```kt
// Move to the next ad demo when user taps the arrow in bottom-left
        val nextScreen = findViewById<ImageView>(R.id.interstitial2rewarded)
        nextScreen.setOnClickListener {
            val intent = Intent(this, RewardedActivity::class.java)
            startActivity(intent)
        }
```

As you can see, there are many ways to implement interstitial ads, and they are great because they allow for seamless transitions into advertisements at natural points within your application. As with banner ads, it is also possible for the user to tap/interact with the ad, or close it right away.

### Creating Our Demo App - Rewarded Ads

The last type of ad that will be covered in this tutorial is rewarded ads. Rewarded ads give users the power to decide when _they_ want to watch ads, instead of the other way around. This allows for a better user experience, and in turn the developer can _reward_, as the name implies, the user with in-app incentives for watching the ad. 

The implementation of rewarded ads is very similar to interstitial ads, including the use of load and show functions, however the biggest difference is you will also need to implement an `OnUserEarnedRewardListener()`. This listener is what will actually give the user their reward upon completely watching an advertisement. In this section of the tutorial/demo app, you will once again implement a small "game" where the user taps a button to increase their score, which is displayed above the button. In addition, add a second button at the bottom of the screen, which will show the user an ad and reward them accordingly, when requested by the user. 

![Example reward activity layout](https://i.imgur.com/G7axAH2.jpg)

Don't forget to add the `MobileAds.initialize(this)` line of code in the `onCreate()` method of your activity. Additionally, you will need to set up a (empty for now) reference to a RewardAd at the top of your activity.

```kt
class RewardedActivity : AppCompatActivity() {

    private var rewardedAd: RewardedAd? = null // RewardAd reference
    private final var TAG = "RewardedActivity" // Used for logging
    private var rewardText: TextView? = null // The text which shows the user score

    @SuppressLint("SetTextI18n")
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_rewarded)

        MobileAds.initialize(this) // Start up mobile ad service for this activity
```

Now that you have your layout and initial code setup, let's move on to implementing the functions to load and show a rewarded ad. Your `loadAd()` function for this activity is going to look very similar to the one created for interstitial ads, except the load method called on the RewardedAd object has slightly different parameters. Also note that you can hold your ad unit ID as a const in your code, but in the snippet below the ID was passed directly to the method:

```kt
     /**
     * Helper function to load rewarded ads, which includes basic error handling.
     * If ad is successfully loaded from Google servers, rewardedAd variable is set accordingly
     */
    private fun loadRewardAd() {
        val adRequest = AdRequest.Builder().build()

        RewardedAd.load(this, "ca-app-pub-3940256099942544/5224354917", adRequest, object :
                RewardedAdLoadCallback() {
            override fun onAdFailedToLoad(p0: LoadAdError) {
                Log.d(TAG, "Ad failed to load with error: $p0")
                rewardedAd = null
            }

            override fun onAdLoaded(p0: RewardedAd) {
                Log.d(TAG, "Ad loaded successfully")
                rewardedAd = p0
            }
        })
    }
```

In your `showAd()` function, you will once again want to check that your activity's RewardAd value is not null. From here, you can call `show()` on your RewardAd object, and create the `OnUserEarnedRewardListener()` which will actually reward the user after they watch the ad. In this tutorial, we will reward the user with an additional 100 "count" to the amount of times they have tapped the button. If the user does not finish watching the ad, they will not get the reward. 

```kt
     /**
     * Function to actually display the rewarded ad when appropriate. Rewards user with a small
     * amount of extra click to their total amount displayed on the screen
     */
    @SuppressLint("SetTextI18n")
    private fun showRewardAd() {
        if (rewardedAd != null) {
            rewardedAd?.show(this, OnUserEarnedRewardListener() {
                Log.d(TAG, "User reward earned")
                rewardText?.tag = rewardText?.tag.toString().toInt() + 100 // This is the reward
                rewardText?.text = "Current count: ${rewardText?.tag}"
                Toast.makeText(this, "Your reward has been given",
                    Toast.LENGTH_SHORT).show()
            })
        }
    }
```

Finally, add a `FullScreenContentCallback` object to your RewardAd's `fullScreenContentCallback` property. Also add the logic for tapping the increment button, and call the `showAd()` method when the user taps the button at the bottom of the screen. Your code should look similar to below:

```kt
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_rewarded)

        MobileAds.initialize(this) // Start up mobile ad service for this activity
        loadRewardAd() // Load a reward ad before user beings interaction

        // Setup the callback for loading a rewarded ad
        rewardedAd?.fullScreenContentCallback = object : FullScreenContentCallback() {

            override fun onAdDismissedFullScreenContent() {
                Log.d(TAG, "Ad was dismissed")
            }

            override fun onAdFailedToShowFullScreenContent(p0: AdError) {
                Log.d(TAG, "Ad failed to load with error: $p0")
            }

            override fun onAdShowedFullScreenContent() {
                Log.d(TAG, "Ad loaded successfully")
            }
        }

        // When increment button is pressed, simply increase count by 1
        val rewardIncButton = findViewById<Button>(R.id.rewardIncButton)
        rewardText = findViewById(R.id.rewardText)
        rewardText?.tag = 0
        rewardIncButton.setOnClickListener {
            rewardText?.tag = rewardText?.tag.toString().toInt() + 1
            rewardText?.text = "Current count: ${rewardText?.tag}"
        }

        // When reward button is pressed, display rewarded ad to user
        val rewardButton = findViewById<Button>(R.id.rewardButton)
        rewardButton.setOnClickListener {
            showRewardAd()
        }
    }
```

If you start up your app again, you should now be able to display a rewarded ad whenever you want! It is also possible to implement rewarded ads as interstitial ads (currently in open beta) which periodically show up without being explicitly opt-in for the user. As you can see, rewarded ads are a great way to make sure your users' experience is uninterrupted, and also allow them to receive incentives for watching advertisements. 

At this point you should be able to transition between the three activities in your app and load each of the three ad types detailed in this tutorial. If you have any issues with building your demo app, feel free to reference the code in this repo, or pull down the entire project.

### Creating Ad Unit IDs

Before finishing this tutorial with the final discussion, let's explore how to create ad unit IDs for your application through AdMob's website. Head on over to AdMob and login with your Google account. Next, from the left-hand-side of the page select Apps -> Your App Name. Click on "Ad Units" in the subsequent list underneath your app name, and then click the blue "Add ad unit" button in the center of the page.

![AdMob app sidebar menu](https://i.imgur.com/RUMqIdl.jpg) ![Add ad unit button main page](https://i.imgur.com/W0nBRrI.jpg)

You will now be presented with an overview of the ad unit types you can create an ID for in your application. The process for all of these will be the same, so go ahead and click on interstitial (or any other type you want to create real ads for). Next, you will be presented to add a name for your newly created ad unit. This screen will also allow you to setup advanced settings such as "frequency capping", or the type of ads allowed on your new ad unit. If you click "Create ad unit", you will be shown your new ad unit ID as well as your app ID. This is the ID you will want to use for you adUnit variables within your production code instead of the ones provided by Google.

![Types of ads screen](https://i.imgur.com/zWXMQ3R.jpg)

![Create ad unit screen](https://i.imgur.com/J5niRvF.jpg)

Read on below if you would like more information regarding resources on the other ad types and more!

## Further Discussion & Conclusion

In this tutorial, we covered the basics of the Google Mobile Ads SDK including how to setup an AdMob account and getting started with an Android Kotlin project to code the demo app. The tutorial demonstrated how to implement (and examples of how to use) various ad types, including Banner, Interstitial, and Rewarded. 

In addition to the aforementioned ad types, developers can also implement [native ads,](https://developers.google.com/admob/android/native/start) [rewarded interstitial](https://developers.google.com/admob/android/rewarded-interstitial), or [app open ads.](https://developers.google.com/admob/android/app-open-ads)

Google also offers a plethora of additional resources, including documentation on [ad load erros](https://developers.google.com/admob/android/app-open-ads). Another powerful feature of the Mobile Ads SDK Google offers is something called mediation. [Mediation](https://developers.google.com/admob/android/mediate) allows for developers to send ad requests to multiple ad providers, including third-party ones. Speaking of which, here is a list of some of top alternatives to Google's Mobile Ad platform for Android:

* [Facebook Audience Network](https://www.facebook.com/audiencenetwork/getting-started)
* [Unity Ads SDK](https://create.unity3d.com/monetization-sdk-demo?utm_source=google&utm_medium=cpc&utm_campaign=Search%3EGMM%3ENA%3EGames%3EMonetization_CC3022&gclid=Cj0KCQjw1PSDBhDbARIsAPeTqrcpas50hzFm1dBkzBOXj9PSG4XRj2mzhjCX75dtb0b2hUmHCaNtx-saAlBKEALw_wcB#)
* [Mobfox SDK](https://mobfox.atlassian.net/wiki/spaces/PUMD/pages/354156703/Integrate+via+SDK)
* [MoPub SDK](https://developers.mopub.com/publishers/)
* [Additional alternatives](https://www.g2.com/products/google-admob/competitors/alternatives)

Also, don't forget that AdMob offers a lot of [powerful tools](https://support.google.com/admob/answer/7356426?hl=en&ref_topic=7383088#zippy=) to help you maximize monetization with your advertisements, and help you keep track of user metrics.

Although the code for the demonstration app is here in the repository, a direct link to the code can be found here: [Code](https://github.com/thombran/AdsDemo)