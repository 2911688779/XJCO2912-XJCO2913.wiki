User manual:

Main functions:

First page:

Top carousel chart (showing the top five activities with the highest number of participants)

Follow users: You can follow users on the activity page and see their moments after following them

You cannot participate in activities that exceed the registration time by clicking on the join button on the right side of the screen

Page 2: Social

You can post friends, see their avatars, refresh them, leave comments, and include pictures and words in your posts

Page 3:

The activity registered on the first page will be displayed by clicking on the location to start positioning, start/finish, and end a movement. At the end of a movement, GPS data of the trajectory can be saved to the local location

If there are many people participating in the registered activity, the trajectory/avatar will be displayed on the map at the same time

Page 4:

Look at the people you follow

Recharging or canceling VIP/VIP can also be self renewed

You can see the activities you have participated in or initiated

The user ID is unique, but you can modify the username, avatar, and login password yourself

Can log out and log in

Initiating activities is also on this page

Choose a name/address/start and end time/publish the activity's trajectory/provide an introduction to the activity and the image displayed on the 
homepage/choose the type of activity: cycling walking self driving

A convenient website for obtaining trajectory coordinate strings: https://geojson.io/#map=16.3/30.705325/104.048957

The coordinate string of the activity route filled in, use this tool to find the line, copy it in, and format it according to the original data in the box

The name of the activity is unique. The data displayed in the activity was written by me to see the format, so please do not submit it directly
Possible issues and solutions:

Activity photos and avatars should not exceed 2M, otherwise errors may occur

Activity cannot be published: duplicate name

Changing the browser requires logging in again, otherwise the moment will report an error

Why can't I locate using the app?

There is a probability that it could be a problem with Android itself. We have embedded H5 in the app, which can be found online to solve related problems. We can only use Android to assist H5 in locating SDK. However, when we first developed a web application, we finally found out that we needed a mobile app. The web side called the APIs of Gaode and Baidu, but the effect was not good, so we used a good mapbox. Now, if we switch to a uniapp (embedded H5 in the app), the mapbox did not assist in locating SDK, so we cannot solve it

Question: Why did Android phones fail to save GPX?

This issue and why the embedded H5 in Android apps cannot be located is actually a problem with the Android itself, and there is no problem with the iOS system