#Contents
1. [Introduction](#introduction)
2. [Definitions](#definitions)
2. [Functional Requirements](#functional-requirements)
3. [Non-Functional Requirements](#non-functional-requirements)
4. [Questions](#questions)
5. [Screen Mocks](#screen-mocks)
  1. [Login Screen](#login-screen)
  2. [Home Screen](#home-screen)
  3. [Create New Violation](#create-new-violation)
6. [References](#references)

#Introduction
Accessibility Control Platform (ACP) will be a social platform of which users will share accessibility problems in their neighborhood. These shares will be measured and graded by the community.

After grading, the community will be able to access various reports of different viewpoints on these shares. If any authorized organization which is responsible for the region of the shared accessibility problem is registered then they will be informed of the violation.

#Definitions
* **ACP:** Accessibility Control Platform is the social platform including the application and the users. 
* **User:** Any user that logged in the application.
* **Authorized User:** A special user which flagged itself as authorized user for an specific area (geocode). Any violation around that specific area (a predefined distance from specified geocode) will be informed the the user via email.
* **Violation:** A share of accessibility problem made by the users of the platform.
* **Violation Types:** Known types of violations are;
  * pavement ramp, 
  * architectural obstacles, 
  * parking lot,
  * bus stop, 
  * street furniture, 
  * access to buildings, 
  * indoor factors,
  * other.
* **Controls:** These are the assigned to each violation types and determine the measurables for that particular violation. 

#Functional Requirements
1. Any user that shall use the system should register using a unique email, username and strong password. Email shall be used in login operations along with the password. 
  1. ‘Forgot my password’ functionality shall be provided. User shall enter email address and if any user record matches that information then a new password will be send to the found user’s email address.


2. Any user may identify itself as an authorized user (municipality or any responsible government organization) by selecting an option while registering.
  1. Any authorized user should select a geocode of responsibility. Any violation that has occurred in a predefined distance from that geocode shall be informed to that user via email.


3. Any share of accessibility violation shall include _a photo of the issue, description, geolocation, timestamp info and username of the user_. If the user has any means to measure the area of problem, he/she can provide the _type of violation_ and measurement results.
  1. Types of Violation shall be: _Pavement ramp, architectural obstacles, parking lot, bus stop, street furniture, access to buildings, indoor factors_.
  2. For every types of violations, there shall be a number of **controls**, such as slope , width, surface coating , absence of level ground at the end of ramps, short ramps etc. The reference for these violations and controls is the "Mimari Erişilebilirlik Klavuzu, prepared by Özlem Belir".
  3. For any violation that are not categorized yet should be entered as “Other”.
  4. Severity of violation shall be represented as LOW, MEDIUM, HIGH and EXTREME. These levels shall be clearly identified for every types of violation so that application/community shall decide the level of violation by simply evaluating the measurements. For example; for pavement ramp violations, one of the expected measurement entry is the slope of the ramp (if any ramp exists). 1/12 (>8%) is the maximum allowed value. If the slope is more than 12% then it is considered dangerous. Therefor we can assume 9% is the LOW, 10% is the MEDIUM, %11 is the HIGH and 12% is the EXTREME degree of violation for this type of accessibility problems.
    1. If a violation type is “Other”, that is uncategorized, hence the community will decide the degree.


5. The community shall vote for the severity of the violation shared by any user. Every user has the right to cast a vote for the severity of a violation. A user can cast a vote for any violation only once. A user can cast vote for any number of violations. This severity value shall be displayed separately. So there will be two severity value for every violation. One is calculated by the application using the measurements supplied by the users, second one is the average of the votes of the users.


6. A status shall be assigned to every violation. Initial value shall be “OPEN”. When the violation resolved then status shall be updated to “FIXED”.
  1. To be able to set the status of any violation to "FIXED", one must supply a new photo of the violation place showing the new status of the area. 


7. The community of the application shall comment on the violations entered by any user including the original poster of the violation. 


8. Home page of the application will display a dashboard showing ‘5 most dangerous violations’, ‘Last 5 violations’, ‘Last 5 resolved violations’, ’5 most dangerous regions for handicap’, ’5 most proper regions for handicap’.


9. Application shall support reporting. Any user can use these reports. There will be static and dynamic reports:
  1. Static reports are:
    1. List of violations grouped by status.
    2. List of violations grouped by region.
    3. List of violations grouped by degree.
  2. Dynamic report page will include user inputs for status, region and degree. User can enter data in multiple inputs but not multiple entries into the same field. After executing of the report on server, corresponding records shall be displayed on the page.
  3. Mobile application shall have an option to view nearby violations.

10. Every view of any violation shall be counted by system to evaluate the reputation of the violation.

11. User activities and abusive actions (marking a violation as FIXED although it is not) shall be watch by the system to identify trust level of the users. Users shall be able to report any abuses.

12. System administrator shall be able to update any violation, ban users but cannot delete any violation.

#Non-Functional Requirements
1. Platform shall have a web application for PC users and Android application for mobile users. (Android version 4.1 or above)
2. Web application will be deployed on Tomcat.
3. Development language for both mobile and web app will be Java.
4. Application should be usable on Internet Explorer, Chrome, Firefox, Opera, Safari, Edge.

#Questions
1. Will the application support multilingual features?
2. Will the application / server decide the degree of violation or the community?

#Screen Mocks
##Login Screen
![Login Screen Mock](https://github.com/iTech75/swe573/blob/master/Documentation/images/login_mock.png)

##Home Screen
![Home Screen Image](https://github.com/iTech75/swe573/blob/master/Documentation/images/home_mock.png)

##Create New Violation
![Create New Violation Mock](https://github.com/iTech75/swe573/blob/master/Documentation/images/CreateNewViolation_mock.png)

#References
[1] Mimari Erişilebilirlik Klavuzu, Özlem Belir