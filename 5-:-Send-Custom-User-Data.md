You can send additional information about the location or the user to Target as name-value pairs. This information can be used to build custom audiences (eg: users with greater than 25000 miles) and in reporting. 

There are two types of parameters that you can send with a Target call - mbox parameters and profile parameters. 

Profile parameters are stored in the visitor profile store and are persistent across sessions. Mbox parameters don't persist. While there are reserved some keys, both profile and mbox parameters can be custom key-value pairs. 


### Create a dictionary 

First, create a dictionary with the values that you send to pass to Target. For the sake of convenience, add this inside the welcomeMessageCampaign method so you don't have to worry about scope. 

Here is a sample dictionary. You can copy paste this inside (void)welcomeMessageCampaign. The values for keys like userLevel and userMiles are hard-coded in this example. In general, you will be passing in the corresponding variables. 

    NSDictionary *targetParams = [[NSDictionary alloc] initWithObjectsAndKeys:
                                  @"platinum",@"userLevel",
                                  @26500,@"userMiles",
                                  @"1067007",@"entity.id",
                                  @"dealsapp.qa", @"host",
                                  @"fashion",@"entity.categoryId",
                                  @"millenial", @"profile.persona",
                                  @"cohort_5", @"profile.cohort",
                                  nil];

* Keys with the prefix profile (eg: profile.persona) are stored on the user's profile. These profile attributes can be used across different activities and channels. 
* Keys that don't have any prefix (eg: userMiles) are mbox parameters. These parameters are available only during the session. 
* Keys with the prefix entity (eg: entity.category.id) are used for product recommendations. 

### Send the data to Target

In the ADBTargetLocationRequest call, you currently have **parameters:nil** as the last argument. Pass in the dictionary that you just created. 

Your call should look like this now
    ADBTargetLocationRequest* locationRequest = [ADBMobile targetCreateRequestWithName:@"K5-welcome-message"
                                                                        defaultContent:@"Good afternoon"
                                                                        parameters:targetParams];
Your welcomeMessageCampaign method should look like this 

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L7-params.png)


### Verify the data

1) Go to AppDelegate.m

2) In application didFinishLaunchingWithOptions, uncomment or add `[ADBMobile setDebugLogging:YES];`
This will print detailed debug logs. 

3) Build the app

4) Verify that the parameters are passed in the target call. Search for your target location name in your debug console. You will see a call to YOUR-CLIENT-CODE.tt.omtrdc.net with all the parameters that you just passed. 

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L7-debug.png)

You can build audiences and restrict or target the display of content using these params in the Target Standard UI.