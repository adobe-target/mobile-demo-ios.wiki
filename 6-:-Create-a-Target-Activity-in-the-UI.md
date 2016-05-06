### Create an A/B test

This section illustrates how you can create an A/B test to show Experience A (Free Shipping) to 50% of the users and Experience B (10% Off) to the other 50%. Our goal is to see how these two experiences impact the registration. 

***
![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/icon-info.png) The screenshots in this section are from the Adobe Mobile Services UI. The same activity can also be created in the Target UI using the '[Form based experience composer](https://marketing.adobe.com/resources/help/en_US/target/target/t_form_experience_composer.html)'
***

Go back to the Mobile Marketing UI in the browser. 

1) Hit Create new

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-create-new.png)

2) Give a name for your activity. . 

In the 'Name' box type Welcome Message Test.

3) Set Active to 'On'

4) Choose today's date as 'Start date' and pick a date in the future as 'End date'

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-activity-settings.png)

5) Don't change the Audience. Leave it as it is. 

6) In the content location box, type the name of your Target location that you created in the previous step. Eg: home-welcome-message. The content location name is case sensitive. This should exactly match what you typed in xcode. 

`Don't worry if your location name isn't showing up in the dropdown. Type in the exact name.`

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-content-location.png)


7) Click the Test experience box that says 'control'. 

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-control.png)

Type in '10 OFF' in the name field and type 'Get 10% off with code 10OFF' in the content field and click 'Save'

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-10-off.png)

Click 'Add Experience'. Type in 'Free shipping' in the name field and type 'Get Free Shipping with code SHIPFREE' in the content field and click 'Save'. 

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-free-shipping.png)

Now you have added two experiences and you are allocating 50% traffic to each experience.

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-experiences.png)

8) Type your success location (eg: user-registered) in the success location box. This field is case sensitive as well and should exactly match what you tagged in xcode. 

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-success-metric.png)

9) Save the activity, make sure you see the conformation message.   

10) Your activity should look like this now. 

![](https://raw.githubusercontent.com/adobe-target/mobile-demo/master/wiki-images/L327-L4-activity-final.png)

You have now successfully created an A/B test!
