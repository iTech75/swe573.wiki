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
|Related Requirements|3, 3.iv, 3.iv.a|
|Description|Any share of accessibility violation shall include a photo of the issue, description, geolocation, timestamp info and username of the user. If the user has any means to measure the area of problem, he/she can provide the type of violation and measurement results. In such a case, application shall provide a structured user interface to enter type of the violation and all controls related to the type. <br><br>Severity of violation shall be represented as LOW, MEDIUM, HIGH and EXTREME. These levels shall be clearly identified for every types of violation so that application/community shall decide the level of violation by simply evaluating the measurements. For example; for pavement ramp violations, one of the expected measurement entry is the slope of the ramp (if any ramp exists). 1/12 (>8%) is the maximum allowed value. If the slope is more than 12% then it is considered dangerous. Therefor we can assume 9% is the LOW, 10% is the MEDIUM, %11 is the HIGH and 12% is the EXTREME degree of violation for this type of accessibility problems. <br><br> If a violation type is “Other”, that is uncategorized, hence the community will decide the degree.|

###Structured violation detail display/update
|Use Case Name|Structured violation detail display/update|
|-------------|-----|
|Actors       |-|
|Related Requirements|3.i, 3.ii, 3.iii|
|Description|Types of Violation shall be: <ul><li>Pavement ramp, <li>architectural obstacles, <li>parking lot, <li>bus stop, <li>street furniture, <li>access to buildings, <li>indoor factors.</ul>For every types of violations, there shall be a number of controls, such as slope , width, surface coating , absence of level ground at the end of ramps, short ramps etc. The reference for these violations and controls is the "Mimari Erişilebilirlik Klavuzu, prepared by Özlem Belir". <br><br>For any violation that are not categorized yet should be entered as “Other”.|

###Inform Authorized User
|Use Case Name|Inform Authorized User|
|-------------|-----|
|Actors       |Authorized User|
|Related Requirements|3|
|Description|Any violation that has occurred in a predefined distance from authorized user's geocode shall be informed to that user via email.|

##View Violation
|Use Case Name|View Violation|
|-------------|-----|
|Actors       |Web User (Authorized User, Admin)|
|Related Requirements|-|
|Description|Violations shall be viewed by any user on the web platform.|


###Vote Severity
|Use Case Name|Vote Severity|
|-------------|-----|
|Actors       |Web User (Authorized User, Admin)|
|Related Requirements|4|
|Description|The community shall vote for the severity of the violation shared by any user. Every user has the right to cast a vote for the severity of a violation. A user can cast a vote for any violation only once. A user can cast vote for any number of violations. This severity value shall be displayed separately. So there will be two severity value for every violation. One is calculated by the application using the measurements supplied by the users, second one is the average of the votes of the users.|

###Fix violation
|Use Case Name|Fix violation|
|-------------|-----|
|Actors       |Web User (Authorized User, Admin)|
|Related Requirements|5, 5.i|
|Description|A status shall be assigned to every violation. Initial value shall be “OPEN”. When the violation resolved then status shall be updated to “FIXED”. To be able to set the status of any violation to "FIXED", one must supply a new photo of the violation place showing the new status of the area|

###Comment
|Use Case Name|Comment|
|-------------|-----|
|Actors       |Web User (Authorized User, Admin)|
|Related Requirements|6|
|Description|The community of the application shall comment on the violations entered by any user including the original poster of the violation.|


###Report abuse
|Use Case Name|Report abuse|
|-------------|-----|
|Actors       |Web User (Authorized User, Admin)|
|Related Requirements|10, 11|
|Description|User activities and abusive actions (marking a violation as FIXED although it is not) shall be watch by the system to identify trust level of the users. Users shall be able to report any abuses. Admin can ban a reported user.|


###Update violation
|Use Case Name|Report abuse|
|-------------|-----|
|Actors       |Admin|
|Related Requirements|11|
|Description|System administrator shall be able to update any violation, but cannot delete any violation.|
