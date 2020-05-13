# Welcome to the SG 18-19 Avionics wiki!

### yes, it can run minecraft.

This wiki details the all the decisions made, parts used, iterations tested, and mental breakdowns endured during the development of the Avionics package **Steve**. 

<img src="https://github.com/ISSUIUC/SpaceGrant2018-2019-Avionics/blob/master/docs/steve_pretty.jpg" width="400">

Steve is an avionics package designed to collect data during the flight of a supersonic rocket. The competition rules mandate the utilization of commercially available altimeters for the task of triggering  ejection charges. Our task was to design a ***non-commercial*** sensor suite that meets the following criteria:

* Measures rotation about rocket axis (aka Roll)
* Measures ambient pressure in the av-bay
* Measures velocity and altitude
* Time stamp all data relative to launch
* Log data at a rate of 10+ Hz

Extra points were awarded if the system had the following functionality:

* A "thorough" video camera system that captures
  1. flames and ground receding during boost
  2. deployment/inflation of drogue parachute
  3. impact with ground
* A radio telemetry system that reports the following before the rocket lands:
  1. max acceleration
  2. duration of boost
  3. max velocity
  4. duration of coast
  5. max altitude
  6. indication of which drogue charge (primary or back-up) actually deployed the drogue
  7. descent velocity under drogue (calculated during just early part of descent).
* Additional telemetry within 5 minutes of landing indicating:
  1. altitude of main deployment
  2. descent velocity under main + drogue
  3. landing gps location

***

The avionics package was divided into three systems as follows:
1. Non-Commercial Sensor Suite (Raspberry Pi)
2. Primary Altimeter (Stratologger CF)
3. Secondary Altimeter (Telemetrum V2)

This wiki focuses on the development of the Non-Commercial system as the altimeters are acquired off-the-shelf and are closed source components. Documentation and instruction manuals for both commercial altimeters can easily be found online.

***

Developing such a system would not have been possible without perhaps one of the greatest teams in ISS history. In recognition of such an amazing team, here are all the team members that devoted their time, efforts, and sometimes sanity along with the sub-systems they developed:

* Maya Chattoraj - Telemetry and Ground Station Software, Barometric Altimeter Software
* David Robbins - GPS Software, Camera System Design
* Erika Jarosch - Hardware Design and Assembly, Launch Operations
* Kenneth Tochihara - Pitot-Static Probe Design and Software, Launch Operations
* Ayush Nair - IMU Software and Sensor Fusion
* Ryan Okamoto - IMU Software and Sensor Fusion
* Ayberk Yaraneri - Sensor Enthusiast, Wingding Linguist

<img src="https://github.com/ISSUIUC/SpaceGrant2018-2019-Avionics/blob/master/docs/team.jpg" width="500">
