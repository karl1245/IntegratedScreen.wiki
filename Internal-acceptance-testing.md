## Manual testing

Since our app is mostly visual we will try input testing to see if it is possible at all for anyone to break our application.

For UC1: User can see all the information which is currently implemented.

For UC2: User can see links on which to click on to change their desired settings.

For UC2.1.1: When we try to enter anything other than a proper API key, going back to the original page the weather feed doesn't appear. Which is correct. When changing the location and going back to the main page the location changes correctly. I am unable to enter a location which doesn't exist as it then gives an error location not found. I tried changing the location multiple times on the admin screen and the last location always displays on the main screen which is correct. Also changing to fahrenheit works fine.

For UC2.1.2: WIP

For UC2.1.3: Again the widget doesn't work without a proper API key. While changing the news source location I am able to add new sources however the old ones also stay present in the admin screen. On the main screen it only displays the news source added last. This is good because you can have multiple news sources saved and you can change between them by deleting the last one, so it reverts to the one added second to last. I am also able to delete all the news sources which then gives an error message and on the main screen it doesn't show any news anymore. 

For UC2.1.4: With entering an empty string to the input field and going back to the main screen no video appears which is correct as it is an incorrect link. When I add a youtube link, it displays the video properly on the main screen and works fine. When adding a vimeo link the video also runs fine on the main screen.


