#Use Cases

##Login
|Use Case Name|Login|
|-------------|-----|
|Actors       |Mobile User, Web User (Authorized User)|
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