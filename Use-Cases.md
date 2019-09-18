# UC1 - Integrated Screen View
## Preconditions
- User is on the Integrated Screen View tab
## Primary Actor
User
## Main Scenario
 1. User can see the following information on the screen: Weather in various locations, departures and arrivals in Tallinn Airport, Tallinn public transport, Web cameras from various locations, News feeds

# UC2 - Change Information View
## Preconditions
- User is on the Change Information View tab
## Primary Actor
Admin
## Main Scenario
 1. User can see the search fields from where to change the Weather feed, Web camera feed and News Feed

# UC2.1.1 - Changing weather info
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