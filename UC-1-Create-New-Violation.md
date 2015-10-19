<table>
<tr>
<td>Use Case Name</td><td>Create New Violation</td>
</tr>
<tr>
<td>Related requirement(s)</td><td>3</td>
</tr>
<tr>
<td>UML</td><td><img src="https://github.com/iTech75/swe573/blob/master/Documentation/images/UC3.png"></td>
</tr>
<tr>
<td>Description</td>
<td>
Any share of accessibility problem shall include;
<ul>
 <li> a photo of the issue or a link to a video or a link to an audio or nothing at all,
 <li> a description of the violation (mandatory), 
 <li> geolocation (mobile users) or address (desktop users), 
 <li> timestamp info (assigned by the application, cannot be changed) 
 <li> username of the user (assigned by the application, cannot be changed). 
</ul>

If the user has any means to measure the area of problem, he/she can provide;
<ul>
 <li> the type of violation,
 <li> measurement results.
</ul>

Types of Violation shall be;
<ul>
 <li> Pavement ramp, 
 <li> architectural obstacles, 
 <li> parking lot, 
 <li> bus stop, 
 <li> street furniture, 
 <li> access to buildings, 
 <li> indoor factors.
</ul>

<p>For every types of violations, there shall be sub types, such as slope violation, width violation, surface coating violation, absence of level ground at the end of ramps, short ramps etc.

<p>For any violation that are not categorized yet should be entered as “Other”.

<p><b>Severity</b> of violation shall be represented as LOW, MEDIUM and HIGH. These levels shall be clearly identified for every types of violation so that application/community shall decide the level of violation by simply evaluating the measurements. 

<p>For example; for pavement ramp violations, one of the expected measurement entry is the slope of the ramp (if any ramp exists). 1/12 (>8%) is the maximum allowed value. If the slope is more than 12% then it is considered dangerous. Therefor we can assume 9% is the LOW, 11% is the MEDIUM and 12% is the HIGH degree of violation for this type of accessibility problems.

<p>If a violation type is “Other”, that is uncategorized, then the community will decide the degree.
</td>
</tr>
<tr>
<td>Related Designs</td>
<td>
  <img src="https://github.com/iTech75/swe573/blob/master/Documentation/images/AD3.png">
  <img src="https://github.com/iTech75/swe573/blob/master/Documentation/images/sd3.png">
</td>
</tr>
</table>