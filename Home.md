* [Requirements and Dependencies](https://github.com/MilkyFoxAds/UnityPlugin/wiki#requirements-and-dependencies)
* [Integration](https://github.com/MilkyFoxAds/UnityPlugin/wiki#integration)
    * [Android](https://github.com/MilkyFoxAds/UnityPlugin/wiki#android)
* [Interstitial](https://github.com/MilkyFoxAds/UnityPlugin/wiki#interstitial)
    * [Static Adapter](https://github.com/MilkyFoxAds/UnityPlugin/wiki#static-adapter)
    * [Manual](https://github.com/MilkyFoxAds/UnityPlugin/wiki#manual)
* [Rewarded Video](https://github.com/MilkyFoxAds/UnityPlugin/wiki#rewarded-video)


Requirements and Dependencies
=====
* Unity 5.0.0 and up;

Integration
=====
Get latest plugin and add it to your project.
***
https://github.com/MilkyFoxAds/UnityPlugin

Just click on MilkyFoxSdkUnity_version.unitypackage when your project is opened in Unity
***

You can enable detailed logs by setting **MilkyFox.SetDebugMode(true)**, or creating empty folder **MilkyFoxLog** in the root of the external storage of the device (android).

Android
-----------------------
All should work from the box.

Interstitial
=====

Static Adapter
-----------------------

We recommend to use Static Adapter. It is simple and convenient.

1.The MilkyFox SDK provides a custom static class, **MilkyFoxInterstitialStaticAdapter**, that handles fetching and displaying fullscreen interstitial ads.
To ensure a smooth experience, you **should pre-fetch** the content as soon **as possible**, then display it if the fetch was successful.

You should call **MilkyFoxInterstitialStaticAdapter.Initialize** to initialize interstitial ads.
```java
MilkyFoxInterstitialStaticAdapter.Initialize(YOUR_AD_UNIT);
```
2.Set listener for MilkyFoxInterstitialStaticAdapter:
```java
public class MilkyFoxInterstitialStaticAdapterMenu : MonoBehaviour, IMilkyFoxInterstitialListener{
    public string adUnit = "interstitial_3402:4203";

    // Use this for initialization
    void Start(){
        MilkyFoxInterstitialStaticAdapter.Initialize(adUnit);
        MilkyFoxInterstitialStaticAdapter.SetListener (this);
    }

    public void MilkyFoxInterstitialLoad(){
        Debug.Log ("Load");
    }

    public void MilkyFoxInterstitialFail(){
        Debug.Log ("Fail");
    }

    public void MilkyFoxInterstitialShow(){
        Debug.Log ("Show");
    }

    public void MilkyFoxInterstitialClick(){
        Debug.Log ("Click");
    }

    public void MilkyFoxInterstitialClose(){
        Debug.Log ("Close");
    }
}

```
* Use Show() for showing ad.
* You can check if interstitial ad is loaded by **MilkyFoxInterstitialStaticAdapter.IsLoaded()**.

See our **MilkyFoxInterstitialStaticAdapterTestScene**. 

Manual
-----------------------
1.The MilkyFox SDK provides a custom class, MilkyFoxInterstitial, that handles fetching and displaying fullscreen interstitial ads.
To ensure a smooth experience, you **should pre-fetch** the content as soon **as possible**, then display it if the fetch was successful.

Declare a MilkyFoxInterstitial instance variable:
```java
MilkyFoxInterstitial milkyFoxInterstitial;
```
2.In your Start method instantiate the MilkyFoxInterstitial:
```java
milkyFoxInterstitial = new new MilkyFoxInterstitial (YOUR_AD_UNIT);
```
3.Set listener for your MilkyFoxInterstitial:
```java
public class MilkyFoxInterstitialMenu : MonoBehaviour, IMilkyFoxInterstitialListener{
    public string adUnit = "interstitial_3402:4203";

    private MilkyFoxInterstitial milkyFoxInterstitial;

    void Start(){
        milkyFoxInterstitial = new MilkyFoxInterstitial (adUnit);
        milkyFoxInterstitial.SetListener (this);
    }

    public void MilkyFoxInterstitialLoad(){
        Debug.Log ("Load");
    }

    public void MilkyFoxInterstitialFail(){
        Debug.Log ("Fail");
    }

    public void MilkyFoxInterstitialShow(){
        Debug.Log ("Show");
    }

    public void MilkyFoxInterstitialClick(){
        Debug.Log ("Click");
    }

    public void MilkyFoxInterstitialClose(){
        Debug.Log ("Close");
    }
}
```
4.Now you can display your ad.
Use **Load()** to load add. And **Show()** for showing it.
You should follow the following steps:
* When you receive **MilkyFoxInterstitialLoad** in your listener, you can display your ad. Also you can check if your ad is loaded by IsLoaded().
* You can add logic to the other interstitial lifecycle methods to handle what should happen when your user interacts with the ad.
* Don't forget to call **OnDestroy()** on the interstitial, if it is no longer needed.

See our **MilkyFoxInterstitialTestScene**. 

Rewarded Video
=====
1.The MilkyFox SDK provides a custom static class, **MilkyFoxRewardedVideo**, that handles fetching and displaying rewarded videos.
To ensure a smooth experience, you **should pre-fetch** the content as soon **as possible**, then display it if the fetch was successful.

You should call **MilkyFoxRewardedVideo.Initialize** to initialize rewarded video.
```java
MilkyFoxRewardedVideo.Initialize(YOUR_AD_UNIT);
```
2.Set listener for MilkyFoxRewardedVideo:
```java
public class MilkyFoxRewardedVideoMenu : MonoBehaviour, IMilkyFoxRewardedVideoListener{
    public string adUnit = "video_3403:4203";

    private bool inited = false;

    ArrayList messages = new ArrayList();

    // Use this for initialization
    void Start(){
        MilkyFoxRewardedVideo.Initialize(adUnit);
        MilkyFoxRewardedVideo.SetListener (this);
    }

    public void MilkyFoxRewardedVideoLoad(){
        Debug.Log ("Load");
    }

    public void MilkyFoxRewardedVideoShow(){
        Debug.Log ("Show");
    }

    public void MilkyFoxRewardedVideoClose(){
        Debug.Log ("Close");
    }

    public void MilkyFoxRewardedVideoStart(){
        Debug.Log ("Start");
    }


    public void MilkyFoxRewardedVideoComplete(){
        Debug.Log ("Complete");
        //reward user here
    }
        
}

```
* Use Show() for showing ad.
* You can check if rewarded video is loaded by **MilkyFoxRewardedVideo.IsLoaded()**.

See our **MilkyFoxRewardedVideoTestScene**. 