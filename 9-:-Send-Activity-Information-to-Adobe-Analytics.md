This lesson will teach you how you can obtain the activity information in your response and send it to Adobe Analytics for post-hoc analysis. 

This demo account's report suite isn't enabled to receive Target information. While you can send the information, unfortunately you won't be able to see the results in the analytics ui in this lab.

### Obtain the Activity information 

1) If you include this string in your experience content, Target will return the campaign information that you can send to Analytics.  

`${campaign.id}:${campaign.recipe.id}:${campaign.recipe.trafficType}` 

2) Go to the UI and click on the 'Free Shipping' experience. Replace the text that is present there with this json blob. In this example, a node with the variable ‘tntVal’ is added to obtain the Activity information. Similarly add this blob for the other experience '10OFF' with an appropriate title and message. 

    {
      "tntVal": ${campaign.id}:${campaign.recipe.id}:${campaign.recipe.trafficType}",
      "title":"Welcome Message",
      "message":"Get Free Shipping Today!"
    }
 
Here is a screenshot from the UI
![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L8-get-activity-info.png)


3) This string will deliver a number (eg: 115110:0:0) in the response from Target. This indicates the Activity ID, experience ID, and traffic Type (used for 1:1). 

Here is a sample response from Target

    {
      "tntVal": 115110:0:0",
      "title":"Welcome Message",
      "message":"Get Free Shipping Today!"
    }

### Parse the JSON Object

Parse the response that came back from Target in the callback. You can use NSJSONSerialization to parse this response and store it in a dict or an array. 

Here is the reference for NSJSONSerialization
https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSJSONSerialization_Class/#//apple_ref/occ/clm/NSJSONSerialization/JSONObjectWithData:options:error:

Here is a simple example
http://blog.merrycode.com/simplest-way-to-do-json-parsing-in-objective-c-using-nsjsonserialization/

### Send the data to Analytics

Add the parsed activity information (i.e tntVal in the above response) to your context data object in an analytics call. This Analytics call containing the context data can be fired immediately or it can wait until the next Analytics call is fired. 

For example, this call can be fired in the callback of the targetLoadRequest call

    [ADBMobile trackAction:@"Welcome Screen" 
          data:@{@"&&tnt" : tntVal from response}];

`&&tnt` is a reserved event key in the mobile SDK. The post-classification of the tntVal variable in Analytics works in the same way in the mobile SDK as it does in on the web (JavaScript). Once the information is processed in Analytics, you should be seeing friendly activity (campaign) and experience (recipe) names in the Analytics interface.
