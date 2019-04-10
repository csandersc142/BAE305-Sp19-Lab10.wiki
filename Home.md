# Lab 10 - Android Programming

# By: Chris Sanders and Brad Ballard

# Summary
The purpose of this lab was to learn how to make an app for an android device. We used the MIT AI2 App Inventor website to do this. The purpose or design of our app was entirely up to us. We decided to make a button app that would “make your phone explode” whenever it was touched or moved. The app used a random number generator to cycle through 3 different sounds whenever the phone went off. We also got it to vibrate and got the screen to change into a drawn out picture of an explosion.

# Materials


Laptop


MIT AI2 App Inventor Website


Microsoft Sound


Microsoft Paint

# Assembly
For this lab we had to make an account on the MIT AI2 App Inventor website and make sure we had an android device we could do all the testing of our app on. We started by brainstorming an app idea and we didn’t really think of anything really useful so we decided to make a fun app that would use noise, an image and vibrations that would be activated whenever the phone was shaken or a button on the screen pressed.

![](https://github.com/csandersc142/BAE305-Sp19-Lab10/blob/master/layout.png)



![](https://github.com/csandersc142/BAE305-Sp19-Lab10/blob/master/explosion.png)


The Image used and all the recordings were made by us through Microsoft applications. We then downloaded the files onto the MIT website and imported them into our app. The Screenshot below shows all our programing that we used in our app.


![](https://github.com/csandersc142/BAE305-Sp19-Lab10/blob/master/blocks.png)


To start off, the random number generator initializes a variable.  This is then used in the loop for playing sounds and the variable is set randomly between 1 and 3.  One of the three sounds we recorded is then played.  Before, this the picture was also displayed on the screen.  Lastly, we set up a part of the code that has the phone vibrate for 3 seconds.  We also put in a reset button that corrected the background image to its original state after it is pressed.



# Test Equipment
1x Android Phone

# Test Procedure
As we worked through the programming step, we had to use several components in the website to make our app perform the way we wanted it to. First, we had to get the button to work.  We used the pieces of the program provided by the website to piece it together and then test it on the phone. Once that was working, we used various sensors that are in the phone to detect when the phone was being shaken or moved around. The app would likewise respond to this as it did the button and make the explosion image pop up and one of three sounds would be played. The hardest step was getting our random number generator figured out in order to play various sounds when the app was activated. Overall this website was really easy to use and it made programing easier to understand.


# Test Results


![](https://github.com/csandersc142/BAE305-Sp19-Lab10/blob/master/Screenshot_2019-04-10-01-50-24.png)


During testing, the most major flaw that we came across was that we attempted to use sensors that were too easily activated in order to trigger the “explosion.”  These sensors were the proximity sensor, which sensed any change at all, and the gyro, which also sensed any change.  Since values are likely changing constantly, these sensors were not useful in this application.


Once these parts of the code were deactivated, everything functioned properly.  One interesting thing we figured out was that sounds play over the top of each other if the phone is constantly shaken, which was very cool to see, so we could actually shake the phone quickly and be even more annoying.


# Discussion

Again, the largest change we made during the lab was that we took out the parts of the code that were activating the “explosion” events that used sensors that were incompatible with our purpose.  If someone was simply wanting to activate something basically all the time or use a range of values from the proximity and gyro sensors, they would be very useful, but not very much in an application like ours where we just want to detect change.


Creating this successful app gave us the confidence to use our skills and attempt to create more useful ones, such as if we wanted to control our Cooler Coozie project with a cell phone.  However, as a result of this lab we at the very least created a very fun and annoying app that we could have a laugh with.




