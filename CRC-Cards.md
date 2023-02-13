## Player
|Responsibilies|Collaborators|
|-|-|
|Stores information about each player including contact info and username|PlayerDatabaseController
|Stores a list of each scannable that player has scanned|ProfileActivity
|Displays player information in ProfileActivity|Scannable
|Gets information about this player from the database through PlayerDatabaseController||

## ContactionInformation
|Responsibilies|Collaborators|
|-|-|
|Stores contact information such as name, phone number, email for the user||
|Allows users to access information||

## CameraActivity
|Responsibilies|Collaborators|
|-|-|
|Allows user to take photos|Phone Camera|

## SignupActivity
|Responsibilies|Collaborators|
|-|-|
|Allows user to input information in a form for creating an account|SignupAuthenticator
|User inputs real name, username, password, and other contact info||
|Information given to SignupAuthenticator when user finishes inputting information||

## SignupAuthenticator
|Responsibilies|Collaborators|
|-|-|
|Validates user input (alphanumeric only)|SignupActivity
|Connects to accounts database through AccountDatabaseController|AccountDatabaseController
|Checks for valid email|PlayerDatabaseController
|Checks that username isn’t already taken||
|Creates new account in accounts database||
|Creates new profile in profile database through PlayerDatabaseController||

## LoginAuthenticator
|Responsibilies|Collaborators|
|-|-|
|Connects to accounts database through AccountDatabaseController|LoginActivity
|Validates user input (alphanumeric only)|AccountDatabaseController
|Checks for correct username and password|PlayerDatabaseController
|Logs user in if correct username and password||
|Locally stores user information for faster login if needed||
|Gets player account from database through PlayerDatabaseController||

## LoginActivity
|Responsibilies|Collaborators|
|-|-|
|Allows user to input information in a form for logging into account|LoginAuthenticator
|User inputs username and password||
|Information given to LoginAuthenticator when user finishes inputting information||
|Checkbox for save login info for faster logins||
|Gets login info from LoginAuthenticator if user chose to save login info||

## Scannable
|Responsibilies|Collaborators|
|-|-|
|Stores information about the scanned codes|AddScanableActivity
|Stores its visual representation|Geolocation
|Stores its picture (if user chose to include)|VisualRepresentation
|Stores its geolocation data (if user chose to include)||
|Stores its score||
|Stores its name||
|Allows other classes to access its information||

## ProfileActivity
|Responsibilies|Collaborators|
|-|-|
|Displays profile information|Player
|Scrollable display of recent scannables||

## AccountDatabaseController
|Responsibilies|Collaborators|
|-|-|
|Connects to the actual cloud database for storing user account login information (username/passwords)|Firestore Database
|Controls querying information from the database||
|Controls adding new information to the database||

## PlayerDatabaseController
|Responsibilies|Collaborators|
|-|-|
|Connects to the actual cloud database for storing user profiles (usernames, contact info, and list of their scannables with its information|Firestore Database|
|Controls querying information from database||
|Controls adding new information to the database||

## HomeScreenActivity
|Responsibilies|Collaborators|
|-|-|
|Welcomes user to app||
|Potentially displays visual representations?||

## MapActivity
|Responsibilies|Collaborators|
|-|-|
|Displays nearby scannables||

## MapController
|Responsibilies|Collaborators|
|-|-|
|Calculates nearby scannables|MapActivity|

## SearchActivity
|Responsibilies|Collaborators|
|-|-|
|Can view other user profiles|PlayerDatabaseController|
|User can search by username for other profiles||

## AddScannableActivity
|Responsibilies|Collaborators|
|-|-|
|Starts adding scannable sequence|CameraActivity
|Allows users to take picture through CameraActivity or select existing picture through PhotoGalleryActivity|PhotoGalleryActivity
|Asks users whether to save image and save geolocation|ScannableInfo|
|Saves new scannable to player profile|Player
|Gets info about scannable through ScannableInfo|PlayerDatabaseController|
||PhotoImage|

## PhotoGalleryActivity
|Responsibilies|Collaborators|
|-|-|
|Allows user to add scannables from their photo gallery|Phones images

## StatisticsActivity (could be merged with profile activity later)
|Responsibilies|Collaborators|
|-|-|
|Displays personal statistics on how many you have scanned, highest score etc|Player

## LeaderboardActivity
|Responsibilies|Collaborators|
|-|-|
|Displays highscores of other users, such as total number scanned|PlayerDatabaseController
|Displays highest score in one scan
|Displays highest point total
|Gets info from database through PlayerDatabaseController

## Geolocation
|Responsibilies|Collaborators|
|-|-|
|Have coordinates of respective object||
|Gets current geolocation||

## ScannableInfo
|Responsibilies|Collaborators|
|-|-|
|Calculate point score|Geolocation|
|Create new Geolocation with information about its location|VisualRepresentation|
|Create new VisualRepresentation||


## VisualRepresentation
|Responsibilies|Collaborators|
|-|-|
|Be viewable by player and other users||
|Must be created for each scannable a player has||

## PhotoImage
|Responsibilies|Collaborators|
|-|-|
|Be viewable by player and other users||
|Is not necessary to be included||

## ViewScannableActivity
|Responsibilies|Collaborators|
|-|-|
|Show individual scannables on profile page|Comment|
|Can be commented on||
|Can remove scannable||
|Displays other users who have also scanned that scannable||

## Comment
|Responsibilies|Collaborators|
|-|-|
|User will leave comments on other users scannables||
|Could add functionality to be deletable/editable||

## 
|Responsibilies|Collaborators|
|-|-|
