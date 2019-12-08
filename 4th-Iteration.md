## Sections
 * [Non functional requirements verification](Non-functional-requirements-verification)
 * [Peer review](Peer-review)
 * [Peer review response](Peer-review-response)
 * [Internal acceptance testing](Internal-acceptance-testing)
 * All functionality described in [Functional Requirements](Functional-Requirements) works properly
 * [CI implementation](CI-implementation) works properly
 * [Automated tests](Automated-tests) work properly
 * We do not have separate extra meetings with the client, the client has our wiki so if he wants to check on us he can, if we have questions we can always ask them on skype.
## Running the code yourself
 * Download node.js: https://nodejs.org/en/download/
 * Run: `npm install -g @angular/cli`
 * To start the app go the the project root directory folder and run : `npm install` and `npm start`
 * Or download our desktop app under release notes
## Required api keys
 *  News api key: 7f0c0450722341ee81261d242f7fc348
 *  Weather api key: 1caa9311609c76a5b73acf464655a43c
## Release notes
 * Added new background
 * Visual tweaks (area behind data screens blurred etc)
 * Transport screen now works properly
 * Airplane arrivals/departures view now added
 * Instructions for admins to used data feeds added
 * Added more automated tests
 * Optimized for 1920x1080 screen resolution
 * Code cleanup, to ready for final build
## Response to Mentor
He wrote : 

Application

-	What Edit > Undo, Redo, Cut, Copy, past, delete – will do ?

-	View > Reload – just show me only white screen

-	Map and YouTube is not on entire dedicated frames

-	Window > Zoom – Do nothing

Response:

* Removed all those view/edit/zoom features as they are not meant to be on the final product, no right click or reload either

* Map and Youtube/Vimeo are now on separate screens

