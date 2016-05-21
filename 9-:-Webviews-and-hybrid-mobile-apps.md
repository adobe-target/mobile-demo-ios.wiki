It is very common for apps to embed web content or sections of a website using a web view (WKWebView or UIWebView). Apps that follow this methodology are referred to as hybrid apps. 

Although there is no common terminology, apps of this kind can be classified into two categories. 

1. **Webviews** - The app is mostly native but some screens are built using webviews. Eg: An airline's app that uses webviews for the booking section but all the other screens are native. 
  
2. **Hybrid** - Apps in this category are completely built using HTML/CSS/JS and utilize one of the hybrid frameworks like Apache Cordova or distributions of Cordova like PhoneGap. These apps utilize JavaScript APIs provided by the framework to access device capabilities through plug-ins built in native code.  

***

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/icon-info.png) This document uses PhoneGap as the reference platform for hybrid apps but everything mentioned here applies to apps built using Apache Cordova or platforms like IBM Mobilefirst that utilize Cordova. 

****


## Cordova/PhoneGap Plugins for iOS and Android

You can download the Phonegap plugins for iOS and Android inside the 'Manage Apps' screen in the mobile marketing UI or from the [Adobe Mobile Services Github page](https://github.com/Adobe-Marketing-Cloud/mobile-services/tree/master/sdks/Cordova). 

You can find more information on implemenation and the available Target methods here

[PhoneGap iOS Plugin](https://marketing.adobe.com/resources/help/en_US/mobile/ios/phonegap.html)


[PhoneGap Android Plugin](https://marketing.adobe.com/resources/help/en_US/mobile/android/phonegap.html)

## Treating your webview as a website


Using the Adobe PhoneGap plugin for hybrid apps provides a number of benefits including auto collection of life cycle metrics, session management, helper functions etc. On the other hand, if your app just has a few webviews it might be better to include the Target javascript library (mbox.js or at.js) and treat those screens as websites. 

## Handoff from Native to Webview

If you treat your webviews as a website and include the Target javascript library, it is important to implement the handoff properly so that Target will be aware that the calls coming from the native screen and the webview are from the same user in the same session. 

This is important to keep the user in the same test experience and also to avoid double counting the same user. 









 