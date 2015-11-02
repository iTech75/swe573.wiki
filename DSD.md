#DSD (Design Specification Document)

#Contents
1. [Introduction](#introduction)
2. [Definitions](#definitions)
3. [Assumptions](#assumptions)
3. [Violation](#violation)
4. [Violation Controls](#violation-controls)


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

#Assumptions
* In the metadata definition of "Bus Stop violations" the distance values of road to bus stop and bus stop to wall type calculations may have a  conditional value like (Min 2.7 m road to back of bus stop , Min 2 m back of bus stop to wall) or (Min 3 m road to back of bus stop, Min 3-5 m from back of the bus stop to wall). Because Min 3-5 m (minimum between 3 and 5 meters long!) is not meaningful, for the sake of design concerns, 3-5 m has been converted to min 3 m. 

#Violation

Any share of accessibility violation shall include;

|Field name  |Description                               |
|------------|------------------------------------------|
|Photo       |mandatory except for non-visual violations|
|Description |a detailed explanation will help the community to participate|
|Geolocation |exact location of the violation|
|Timestamp   |time of violation creation|
|Username    |user that created the violation|
|Type        |type of the violation, these are pre defined values [Check violation types]|

For any violation that are not categorized yet should be entered as “Other”.

For every types of violations, there shall be a number of **controls**, such as slope , width, surface coating , absence of level ground at the end of ramps, short ramps etc.

There shall be measurable and binary controls. Every measurable control shall have an expected value and danger value. Every violation shall be assigned a severity value according to these values.

#Violation Controls
Instead of creating separate pages and tables for every different type of violations, a violation control mechanism will be introduced. In this system every type of violation will have a template of controls. These control can be measurable or binary. If it is measurable then user should provide a value and system will check that value with the expected value of that control.

On the other hand, for binary controls, the existence of the control is important, user will only select if that control exists or not (for example, is there a surface coating on the pavement ramp).

Here are the example templates:
 
## Ramp Violations
|control        |Type          |Comparison |Expected Value|Selection|
|---------------|--------------|-----------|--------------|---------|
|Slope          |Measurable    |Max        |1/12          |null     |
|Ramp width     |Measurable    |Min        |915 mm        |null     |
|Surface coating  problem|Binary|True/False|False         |null     |

## Architectural Obstacles
|control        |Type          |Comparison |Expected Value|Selection|
|---------------|--------------|-----------|--------------|---------|
|Ground level difference|Binary|True/False |False         |Reason:Broken ground coating;fractures;grids;ramp-less pave-stone;gutter in the concrete;ground swell/settle due to freeze;railway;tree roots;extra low footstep;trunk edge-grid;misalignment of flume, street and the ramps;other|null    |
|Grid gap       |Measurable    |Max        |13 m          |null     |
|Grid gap-Wrong orientation|Binary|False   |True/False    |null     |
|Surface coating problem|Binary|True/False |False         |null     |
|Raise on The Wall-size|Measurable|Between |685 mm/2030 mm|null     |
|Raise on The Wall-raise|Measurable|Max    |100 mm        |null     |
|Unmounted free-standing object|Binary|True/False|False   |null     |
|Unmounted free-standing object-Console|Measurable|Max|305 mm|null     |
|Unmounted free-standing object-Height|Measurable|Between|685 mm/2030 mm|null|
|Obstacle on pavement|Binary|True/False|False|sun blind;bench;babalar?;coffee tables and chairs;fountains;fire hydrant;grids;guy wire;landscaping;post boxes;park meters;phone boxes;signboards, instruction boards and traffic signs;frost deposit;street vendors;traffic lights;sculptures;phones;stations;waste containers;tree, bush, shrub etc.branches;other|

##Parking Lot
|control        |Type          |Comparison |Expected Value|Selection|
|---------------|--------------|-----------|--------------|---------|
|Distance to entrance|Measurable|Max       |50 m          |null     |
|Distance between lots|Measurable|Min      |1.2 m         |null     |
|Security zone at the back|Measurable|Min  |1.2 m         |null     |
|Business center (existing)-For employees|Measurable|UserEntry|Known disabled personel/%100|null|
|Business center (existing)-For customers|Measurable|UserEntry|Capacity/%2(1)|null|
|Business center (new)-For employees|Measurable|UserEntry|Capacity/%5(?)|null|
|Business center (new)-For customers|Measurable|UserEntry|Capacity/%5(?)|null|
|Shopping, entertainment and sport center-For employees|Measurable|UserEntry|Known disabled personel/%100|null|
|Shopping, entertainment and sport center-For employees|Measurable|UserEntry|Capacity/%6|null|
|Rail Station, Metro parking-For employees|Measurable|UserEntry|Known disabled personel/%100|null|
|Rail Station, Metro parking-For customers|Measurable|UserEntry|Capacity/%5|null|
|Temples-For employees|Measurable|UserEntry|Known disabled personel/%100|null|
|Temples-For customers|Measurable|Min|2|null|

##Bus Stops
###Inner city, Building Wall on the back
|control        |Type          |Comparison |Expected Value|Selection|
|---------------|--------------|-----------|--------------|---------|
|Bus Stop-RoadToBackofBusStop|Measurable|Min|3(2.7)m      |null     |
|Bus Stop-BackofBusStopToWall|Measurable|Min|3(2)m        |null     |
|Bus Stop-Wrong sign placement|Binary|True/False|False    |null     |
|Bus Stop-LeftpanelToSignDistance|Measurable|Exact|2 m    |null     |
|Bus Stop-NoHalfPanelOnTheRight|Binary|True/False|False   |null     |

###Inner city, Green field on the back
|control        |Type          |Comparison |Expected Value|Selection|
|---------------|--------------|-----------|--------------|---------|
|Bus Stop-RoadToFrontofBusStop|Measurable|Min|2(3)m       |null     |
|Bus Stop-FrontofBusStopToGreenField|Measurable|Min|1.3(1.3)m|null  |
|Bus Stop-Wrong sign placement|Binary|True/False|False    |null     |
|Bus Stop-LeftpanelToSignDistance|Measurable|Exact|2 m    |null     |
|Bus Stop-NoHalfPanelOnTheRight|Binary|True/False|False   |null     |

###Out of town
|control        |Type          |Comparison |Expected Value|Selection|
|---------------|--------------|-----------|--------------|---------|
|No indoor seat |Binary        |True/False |False         |null     |
|No outdoor seat|Binary        |True/False |False         |null     |
|No Ramp        |Binary        |True/False |False         |null     |
|No textured-surface on the ramp|Binary|True/False|False  |null     |
|Ramp width     |Measurable    |Min        |2 m           |null     |
|Width of walk area in front of the bus stop|Measurable|Min|1.5 m|null|
|Distance from start of the bus stop to ramp|Measurable|Min|7 m|null|
