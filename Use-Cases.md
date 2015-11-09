#Use Cases

##Login
|Use Case Name|Login|
|-------------|-----|
|Actors       |Mobile User, Web User (Authorized User, Admin)|
|Related Requirements|1|
|Description|Email shall be used in login operations along with the strong password.|


###Forgot My Password
|Use Case Name|Forgot My Password|
|-------------|-----|
|Actors       |Web User (Authorized User)|
|Related Requirements|1.i|
|Description|User shall enter email address and if any user record matches that information then a new password will be send to the found user’s email address|


###Register
|Use Case Name|Register|
|-------------|-----|
|Actors       |Web User (Authorized User)|
|Related Requirements|1.i, 2, 2.i|
|Description|Any user that shall use the system should register using a unique email, username and strong password. Any user may identify itself as an authorized user (municipality or any responsible government organization) by selecting an option while registering. Any authorized user should select a geocode of responsibility. Any violation that has occurred in a predefined distance from that geocode shall be informed to that user via email. Otherwise geocode is not mandatory.|


###User Settings
|Use Case Name|User Settings|
|-------------|-----|
|Actors       |Web User (Authorized User)|
|Related Requirements|1, 1.i, 2, 2.i|
|Description|Application shall provide an user interface to edit user settings which were supplied by the user during registration operation.|

##New Violation
|Use Case Name|New Violation|
|-------------|-----|
|Actors       |Web User (Authorized User, Admin)|
|Related Requirements|3, 3.i, 3.ii, 3.iii|
|Description|Any share of accessibility violation shall include a photo of the issue, description, geolocation, timestamp info and username of the user. If the user has any means to measure the area of problem, he/she can provide the type of violation and measurement results. In such a case, application shall provide a structured user interface to enter type of the violation and all controls related to the type. <br> <br> Types of Violation shall be: <ul><li>Pavement ramp, <li>architectural obstacles, <li>parking lot, <li>bus stop, <li>street furniture, <li>access to buildings, <li>indoor factors.</ul>For every types of violations, there shall be a number of controls, such as slope , width, surface coating , absence of level ground at the end of ramps, short ramps etc. The reference for these violations and controls is the "Mimari Erişilebilirlik Klavuzu, prepared by Özlem Belir". For any violation that are not categorized yet should be entered as “Other”.|

###Inform Authorized User
|Use Case Name|Inform Authorized User|
|-------------|-----|
|Actors       |Authorized User|
|Related Requirements|3|
|Description|Any violation that has occurred in a predefined distance from authorized user's geocode shall be informed to that user via email.|