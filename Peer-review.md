We reviewed [Web application for MITS mentorship programme](https://docs.google.com/document/d/1FSRuP3-ibeAp5asr-1WIV5oGxRrXdMBUaEayIJpjahY/edit?usp=sharing) 


We were reviewed by new sale tool presenting Price Offers


Peer review

Code review:
The project was initiated by using a well-known generator tool, so the folder structure is clear and self-describing. The file organization follows Angular's best practices, as well as all the code I could look through. The project is perfectly divided into potentially reusable components, so they are not overloaded with logic. It's really nice that all the methods are well documented, so it would be easy to dive into the implementation straight away for a stranger like me. Generally, there's nothing I could find in the code to complain about as the team has clearly got good skills in JavaScript and Angular.

Installation test:
In addition to "npm install -g @angular/cli" I also needed to run "npm install" in order for all the packages to install correctly and for "npm start" to run the app.
When running the .exe I faced no issues except I didn't see where it installed the application on the hard disk (if anywhere at all), so if I wanted to remove it later I would know where to find it.  After inspection, I then found it under Appdata, but non-technical people may not understand that. I would suggest adding an installation path configuration in the setup.

Acceptance test:
For iteration 3 it was specified in the project plan that weather/news/youtube feeds would be implemented. Weather works, although the formatting on my (1920x1080) monitor looks a bit scuffed as the elements overlap, this could be specific to me. News feed works fine. Youtube videos work as far as I tried.
Good job!