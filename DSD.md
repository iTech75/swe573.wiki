#DSD (Design Specification Document)

#Contents
1. [Introduction](#introduction)
2. [Definitions](#definitions)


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
* **Controls:** These are the assigned to each violation types and determine the measurables for that particular violation. There are two different kinds of controls.
  * **Measurable** ones shall have an expected value, danger level and a measured value,
  * **Binary** ones shall check the existence of any important feature.

#Violation Types

Any share of accessibility violation shall include 

|Field name  |Description                               |
|------------|------------------------------------------|
|Photo       |mandatory except for non-visual violations|
|Description |a detailed explanation will help the community to participate|
|Geolocation |exact location of the violation|
|Timestamp   |time of violation creation|
|Username    |user that created the violation|
|Type        |type of the violation, these are pre defined values[Check violation types](violation-types)|

  1. Types of Violation shall be: _Pavement ramp, architectural obstacles, parking lot, bus stop, street furniture, access to buildings, indoor factors_.
  2. For every types of violations, there shall be a number of **controls**, such as slope , width, surface coating , absence of level ground at the end of ramps, short ramps etc.
  3. For any violation that are not categorized yet should be entered as “Other”.
  3. There shall be measurable and binary controls. Every measurable control shall have an expected value and danger value. Every violation shall be assigned a severity value according to these values.
  4. Severity of violation shall be represented as LOW, MEDIUM and HIGH. These levels shall be clearly identified for every types of violation so that application/community shall decide the level of violation by simply evaluating the measurements. For example; for pavement ramp violations, one of the expected measurement entry is the slope of the ramp (if any ramp exists). 1/12 (>8%) is the maximum allowed value. If the slope is more than 12% then it is considered dangerous. Therefor we can assume 9% is the LOW, 11% is the MEDIUM and 12% is the HIGH degree of violation for this type of accessibility problems.
    1. If a violation type is “Other”, that is uncategorized, then the community will decide the degree.
