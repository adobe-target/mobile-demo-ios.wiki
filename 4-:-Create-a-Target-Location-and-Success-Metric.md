This section includes sample code that can be used as a template for your app.

The samples in this section contain code for iOS. The same patterns apply to Android. Android-specific syntax can be found in the https://marketing.adobe.com/resources/help/en_US/mobile/android/target_main.html[Android SDK 4.x for Marketing Cloud] Solutions guide.

***

![info](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/icon-info.png) **Target Methods**

You can find a list of all the available https://marketing.adobe.com/resources/help/en_US/mobile/ios/c_target_methods.html[Target methods] in the SDK 

***

In order to create a Target location in your app and make a request, there are two primary methods - `targetCreateRequestWithName` and `targetLoadRequest`

### Creating a Target location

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

Here is a sample call to load the request. 

```objective-c
// load your request
[ADBMobile targetLoadRequest:myRequest callback:^(NSString *content) {
                                     // do something with content
                                     heroImage.image = [UIImage imageNamed:content];
}];
```

Parameter | Description
--------- | ---------------------
`targetLoadRequest:myRequest` |	Replace myRequest with the name of your targetLocation in the app.
NSString *content | Replace content with the actual content coming back from Adobe. The string can be XML,JSON or a plain string. Use this section of the code to define variables, set image paths, view controller flows, transaction points, or anything else you want to do. Target will return the content entered in the UI in the exact same format. 
`heroImage.image = [UIImage imageNamed:content];` | For example: Take content and set the path for a hero image. 

### Create a Success Metric

The method `targetCreateOrderConfirmRequestWithName` can be used to track a conversion/success metric in your app. 

```objective-c
ADBTargetLocationRequest *req = [ADBMobile targetCreateOrderConfirmRequestWithName: "orderConfirm"
                                           orderId: orderId
                                           orderTotal: @"39.95"
                                           productPurchasedId: _galleryItem.title
                                           parameters: nil];
[ADBMobile targetLoadRequest: req callback: nil];
```

Parameter | Description
--------- | ---------------------
`orderId` | Replace with a dynamic variable representing a unique order ID.
`@"39.95"`| Replace with a dynamic variable representing a unique order total.
`_galleryItem.title` | Replace with a dynamic variable representing a comma-delimited list of products purchased.
`parameters: nil` | Optional dictionary of additional parameters. 

***

### Example Target Location call in the sample app. 

1) Open Xcode and navigate to **ViewController.m**

![call](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L3-navigation-call.png)

b. Change the target location name.

Here 'M5-welcome-message' is the name of the location. Change the location name to something unique (eg:home-welcome-message). This will show up in the content location dropdown in the UI.

![create](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L3-create-location-after.png)


### Example Success metric tracking call in the sample app. 

Now, we have to register a success metric when the user taps the register button. 

1) Navigate to RegistrationViewController.h

![call](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L3-navigation-call.png)

b. Here 'M5-user-registered' is the name of the success metric. You can change the success metric name to something unique and meaningful (eg: user-registered). This will show up in the success metric dropdown in the UI.

![confirm](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L3-mbox-confirm-after.png)

### Build the app

Press the play button. 

Now, you have successfully created a target location and tagged a success metric. Let's go to the UI and create an A/B test. 