This section includes sample code that can be used as a template for your app.

The samples in this section contain code for iOS. The same patterns apply to Android. Android-specific syntax can be found in the https://marketing.adobe.com/resources/help/en_US/mobile/android/target_main.html[Android SDK 4.x for Marketing Cloud] Solutions guide.

***

![info](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/icon-info.png) **Target Methods**

You can find a list of all the available https://marketing.adobe.com/resources/help/en_US/mobile/ios/c_target_methods.html[Target methods] in the SDK 

***

In order to create a Target location in your app and make a request, there are two primary methods - `targetCreateRequestWithName` and `targetLoadRequest`

Here is a sample call to create a request. 

```objective-c
// make your request
ADBTargetLocationRequest *myRequest = [ADBMobile targetCreateRequestWithName:@"heroBanner"
                                                 defaultContent:@"default.png"
                                                 parameters:nil];
```

Parameter | Description
--------- | ---------------------
`ADBTargetLocationRequest *myRequest` | Replace myRequest with the name of your targetLocation in the app.
`targetCreateRequestWithName:@"heroBanner"` | Replace heroBanner with the name of your targetLocation in Target. This is the same as the mbox name. This hero banner appears in the Target interface.
`defaultContent:@"default.png”`	| Replace default.png with the value the app uses if Target doesn’t respond.
`parameters:nil` | Specify profile or mbox parameters. See more information in the 'Passing custom data' section.





### Create a Target Location

1) Open Xcode and navigate to **ViewController.m**

![call](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L3-navigation-call.png)

b. Change the target location name.

Here 'M5-welcome-message' is the name of the location. Change the location name to something unique (eg:home-welcome-message). This will show up in the content location dropdown in the UI.

![create](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L3-create-location-after.png)


### Create a Success Metric

Now, we have to register a success metric when the user taps the register button. 

1) Navigate to RegistrationViewController.h

![call](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L3-navigation-call.png)

b. Here 'M5-user-registered' is the name of the success metric. You can change the success metric name to something unique and meaningful (eg: user-registered). This will show up in the success metric dropdown in the UI.

![confirm](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L3-mbox-confirm-after.png)

### Build the app

Press the play button. 

Now, you have successfully created a target location and tagged a success metric. Let's go to the UI and create an A/B test. 
