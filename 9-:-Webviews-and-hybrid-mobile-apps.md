It is very common for apps to embed web content or sections of a website using a web view (WKWebView or UIWebView). Apps that follow this methodology are referred to as hybrid apps. 

Although there is no common terminology, apps of this kind can be classified into two categories. 

1. **Webviews** - The app is mostly native but some screens are built using webviews. Eg: An airline's app that uses webviews for the booking section but all the other screens are native. 
  
2. **Hybrid** - Apps in this category are completely built using HTML/CSS/JS and utilize one of the hybrid frameworks like Apache Cordova or distributions of Cordova like Phonegap. These apps utilize JavaScript APIs provided by the framework to access device capabilities through plug-ins built in native code.  

***

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/icon-info.png) This document uses Phonegap as the reference platform for hybrid apps but everything mentioned here applies to apps built using Apache Cordova or platforms like IBM Mobilefirst that utilize Cordova.

****

Using the Adobe Phonegap plugin for hybrid apps provides a number of benefits including auto collection of life cycle metrics, session management, helper functions etc. On the other hand, if your app just has a few webviews it might be better to include the Target javascript library (mbox.js or at.js) and treat those screens as websites. See the 'Native to Webview handoff' to learn how to maintain consistency when the user moves back and forth between nativeview and a web view. 





 

