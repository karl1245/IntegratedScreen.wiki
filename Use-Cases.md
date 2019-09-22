# UC1 - Integrated Screen View
## Preconditions
- User is on the Integrated Screen View tab
## Primary Actor
User
## Main Scenario
 1. User can see the following information on the screen: Weather in various locations, departures and arrivals in Tallinn Airport, Tallinn public transport, Web cameras from various locations, News feeds, Current time and a Youtube video.

# UC2 - Change Information View
## Preconditions
- Admin is on the Change Information View tab
## Primary Actor
Admin
## Main Scenario
 1. Admin can see the search fields from where to change the Weather feed, Web camera feed and News Feed and a text field where to change the current Youtube video

# UC2.1.1 - Changing weather feed
## Preconditions
- Admin is on the Change Information View Tab
- Admin is able to see the search bar titled change weather
## Primary Actor
Admin
## Main Scenario
 1. Admin activates the search bar by clicking on it.
 2. Admin enters the name of the desired location
 3. Admin is able to see a list of locations matching the users search
 4. Admin is able to select the desired location which is alphabetically sorted by the names of the countries if there are multiple locations with the same name.
 5. Admin enters the Information Screen tab
 6. Admin is able to see that the weather feed is now according to their change
## Alternative Scenario
 1. Admin activates the search bar by clicking on it.
 2. Admin enters the name of the desired location
 3. Admin is able to see the message "no locations found"
 4. Weather remains unchanged

# UC2.1.2 - Changing web cam feed
## Preconditions
- Admin is on the Change Information View Tab
- Admin is able to see the search bar titled change web cam feed
## Primary Actor
Admin
## Main Scenario
 1. Admin activates the search bar by clicking on it.
 2. Admin enters the name of the desired location
 3. Admin is able to see a list of locations matching the users search
 4. Admin is able to select the desired location which is alphabetically sorted by the names of the countries if there are multiple locations with the same name.
 5. Admin enters the Information Screen tab
 6. Admin is able to see that the web cam feed is now according to their change
## Alternative Scenario
 1. Admin activates the search bar by clicking on it.
 2. Admin enters the name of the desired location
 3. Admin is able to see the message "no web cam feeds found"
 4. Web cam feed remains unchanged

# UC2.1.3 - Changing news feed
## Preconditions
- Admin is on the Change Information View Tab
- Admin is able to see the search bar titled change news feed
## Primary Actor
Admin
## Main Scenario
 1. Admin activates the search bar by clicking on it
 2. Admin enters the name of the desired location
 3. Admin is able to see a list of locations matching the users search
 4. Admin is able to select the desired location which is alphabetically sorted by the names of the countries if there are multiple locations with the same name
 5. Admin enters the Information Screen tab
 6. Admin is able to see that the news feed is now according to their change
## Alternative Scenario
 1. Admin activates the search bar by clicking on it
 2. Admin enters the name of the desired location
 3. Admin is able to see the message "no news feeds found"
 4. News feed remains unchanged

# UC2.1.4 - Changing Youtube video feed
## Preconditions
- Admin is on the Change Information View Tab
- Admin is able to see the text field titled enter video link
## Primary Actor
Admin
## Main Scenario
 1. Admin activates the text field by clicking on it
 2. Admin enters the link of the desired video
 3. Admin is able to see a message confirming that the video was found
 5. Admin enters the Information Screen tab
 6. Admin is able to see that the video is now according to their change
## Alternative Scenario
 1. Admin activates the text field by clicking on it
 2. Admin enters the link of the desired video
 3. Admin is able to see a message saying that video was not found
 4. Youtube video feed remains unchanged

