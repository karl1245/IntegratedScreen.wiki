The CI is set up as an automatically updating application.

It is implemented by using Electron's autoupdater and Github releases. The process is as follows:

1. Change the version in the packages.json file
2. Enter commands ng build and npm start publish
3. The publisher will automatically create a release draft in Github releases and will append the source files and the .exe for the application. The release will have to be published for the application to see the updates.
4. When the application has already been installed somewhere, it will check for updates on each startup and will download the update. The application will be updated on restart.